# Windows Event Log IDs Every SOC Analyst Should Know

You open your SIEM and there are 50,000 events from the last hour. Half of them are Event ID 4624. A bunch of 4688s. Some 7036s. And you're sitting there thinking—which of these actually matter?

Here's the thing—there are hundreds of Windows Event IDs, but you really only need to know about 30-40 of them to catch most attacks. The rest is noise.

This is your cheat sheet. Bookmark it.

(And when you're ready to chase these IDs through an actual incident instead of a reference list, [Adventures](https://epicdetect.io/adventures/season-zero-ep1?src=blog-windows-event-log-ids-soc-analysts) is a free story-driven investigation where exactly these logon and process events are the evidence.)

## Why Do Windows Event Logs Matter for SOC Work?

Windows Event Logs are the foundation of endpoint detection. Every logon, every process, every service installation, every privilege change—Windows logs it (if you've got the right audit policies turned on).

For SOC analysts, these logs are how you answer the big questions:

- **Who logged in?** And from where?
- **What ran on this machine?** And who ran it?
- **Did someone create a new account?** Or add themselves to the admin group?
- **Did an attacker try to cover their tracks?** (Spoiler: Event ID 1102 will tell you.)

Let's break them down by category.

## The Authentication IDs (Who's Logging In?)

These are the events you'll see the most. They tell you who's authenticating, how, and whether they succeeded.

- **4624 — Successful logon.** The most common event you'll see. The key here is the **Logon Type**. Type 2 is someone sitting at the keyboard. Type 3 is a network logon (SMB, file shares). Type 10 is RDP. If you see Type 10 logons from weird IPs at 3 AM—that's your alert. Every logon type is in [our Event ID 4624 guide](https://epicdetect.io/blogs/windows-event-id-4624-logon-types).

- **4625 — Failed logon.** One or two? Normal. Fifty from the same IP in 10 minutes? That's a brute force attack. Watch for high volumes against a single account (brute force), a few attempts each against many accounts from one source (password spraying), or many different username and password pairs tried once each (credential stuffing).

- **4648 — Logon with explicit credentials (runas).** This fires when someone specifies different credentials to log in—like using `runas` or PsExec with a stolen password. Attackers love this for lateral movement.

- **4672 — Special privileges assigned.** This fires when a new logon is granted sensitive privileges, which includes admin logons and every SYSTEM logon, so filter out SYSTEM, LOCAL SERVICE and NETWORK SERVICE first. If you see an account getting `SeDebugPrivilege` or `SeBackupPrivilege` and it's not a known admin—investigate immediately.

- **4634 / 4647 — Logoff.** Not exciting on their own, but useful for figuring out how long a session lasted when you correlate with 4624.

## The Kerberos IDs (Domain Authentication)

If you're monitoring a domain environment, these are critical. They only show up on Domain Controllers.

- **4768 — Kerberos TGT requested.** This is the initial "hey, let me into the domain" ticket. Watch for unusual encryption types: if your environment uses AES but you see RC4 TGT requests, that can point to overpass-the-hash or an old client. (A forged Golden Ticket skips this request entirely, so don't expect a 4768 for it.)

- **4769 — Kerberos service ticket (TGS) requested.** A flood of TGS requests from a single account, especially with RC4 encryption, is one of the strongest indicators of **Kerberoasting**—where attackers request service tickets to crack offline.

- **4771 — Kerberos pre-auth failed.** The domain equivalent of a failed logon. High volumes = brute force against domain accounts.

## The Account Management IDs (Who's Making Changes?)

These tell you when accounts are created, modified, or added to groups. Attackers need access to persist—and these events show you when they're setting it up.

- **4720 — User account created.** If your help desk didn't create it, who did? Unauthorized account creation is a classic persistence technique. The create-then-add-to-admins pattern is in [our 4720 and 4732 guide](https://epicdetect.io/blogs/windows-event-id-4720-4732-account-created).

- **4722 — User account enabled.** Attackers sometimes re-enable disabled accounts instead of creating new ones. Less obvious, same result.

- **4724 — Password reset attempt.** Could be IT support doing their job. Could be an attacker taking over an account. Context matters.

- **4728 — Member added to a global security group.** If someone just got added to Domain Admins and nobody put in a ticket for it—you've got a problem.

- **4732 — Member added to a security-enabled local group.** Same energy, but for local groups. Watch for additions to the local Administrators group.

- **4756 — Member added to a universal security group.** Enterprise Admins, Schema Admins—the keys to the kingdom. Any unexpected addition here is critical.

## The Process and Service IDs (What's Running?)

These events tell you what's executing on the system. If an attacker is running tools, dropping malware, or installing backdoors—this is where you catch them.

- **4688 — New process created.** This is huge—but only if you've enabled **command-line auditing**. Without it, you just see that `cmd.exe` ran. With it, you see the full command: `cmd.exe /c powershell -enc SQBFAFgA...`. That encoded PowerShell? That's your detection. How to turn command lines on, and what every field means, is in [our Event ID 4688 guide](https://epicdetect.io/blogs/windows-event-id-4688-process-creation). Once you've spotted it, [these PowerShell commands](https://epicdetect.io/blogs/powershell-commands-soc-analysts) let you dig deeper right from the endpoint.

- **4697 — Service installed.** New service showing up on a server? Check the binary path. If it's pointing to something in `C:\Temp` or a random `.exe` you don't recognize—that's likely malicious. Attackers use services to run payloads as SYSTEM. 4697 only appears if "Audit Security System Extension" is enabled; see [7045 vs 4697](https://epicdetect.io/blogs/windows-event-id-7045-vs-4697-service-installed).

- **4698 — Scheduled task created.** Scheduled tasks are one of the most common persistence mechanisms. Who created it? What does it run? When does it trigger?

- **4699 — Scheduled task deleted.** Attackers often delete their scheduled tasks after execution to clean up. A task that was created and deleted within minutes? Suspicious.

## The Defense Evasion IDs (Are They Covering Their Tracks?)

These are the high-priority, low-volume events. When you see them, pay attention.

- **1102 — Audit log was cleared.** You should rarely see this in production, and every one deserves a look: confirm a planned change or an admin who can explain it, or treat it as an attacker erasing their footprints. More in [our Event ID 1102 guide](https://epicdetect.io/blogs/windows-event-id-1102-audit-log-cleared).

- **4719 — Audit policy was changed.** If someone disables auditing, you stop getting events. That's the whole point—attackers turn off logging so they can operate in the dark. Any unexpected audit policy change is high priority.

## The System Log IDs (What's Happening Under the Hood?)

The System log catches things the Security log doesn't—service installations, shutdowns, and crashes.

- **7045 — New service installed (System log).** Similar to 4697 but from the System log. This is actually the primary indicator for service installation. Always check the binary path and service name.

- **7036 — Service state changed.** A service started or stopped. Not exciting by itself, but if your antivirus service keeps stopping? That's an attacker disabling your defenses.

- **7040 — Service start type changed.** An attacker might change a service from Manual to Automatic for persistence, or disable a security service entirely.

- **104 — Event log cleared (System log).** Logged in the System log when a log other than Security is cleared, such as System or Application. Any log clearing is suspect.

## The Sysmon IDs (If You Have It, You're Ahead)

Sysmon is a free Microsoft tool that gives you way more visibility than native Windows logging. If your environment has it deployed, these are the events that matter most.

- **Sysmon 1 — Process creation.** The single most valuable Sysmon event ([deep dive](https://epicdetect.io/blogs/sysmon-event-id-1-process-creation)). Full command line, parent process, file hashes, and user context. This is how you catch `mimikatz.exe`, encoded PowerShell, LOLBins, and basically everything else.

- **Sysmon 3 — Network connection.** Logs outbound and inbound connections with the process that initiated them ([deep dive](https://epicdetect.io/blogs/sysmon-event-id-3-network-connection)). Your `svchost.exe` making connections to a random IP in Eastern Europe? C2 beacon.

- **Sysmon 8 — CreateRemoteThread.** When one process creates a thread in another process, that's process injection. This is how attackers inject code into legitimate processes to hide their activity.

- **Sysmon 10 — Process access.** When a process opens a handle to another process ([deep dive](https://epicdetect.io/blogs/sysmon-event-id-10-process-access)). If something is accessing `lsass.exe`, that's likely credential dumping—Mimikatz, ProcDump, or something similar.

- **Sysmon 11 — File created.** Tracks file drops ([deep dive](https://epicdetect.io/blogs/sysmon-event-id-11-file-create)). Malware landing in `C:\Users\Public`, temp directories, or startup folders? This catches it.

- **Sysmon 12/13 — Registry object created or value set.** Watches for changes to registry keys. Run keys, services, scheduled tasks—persistence mechanisms that live in the registry.

- **Sysmon 22 — DNS query.** Logs every DNS query with the process that made it. Essential for detecting C2 over DNS, domain generation algorithms (DGAs), and DNS tunneling.

- **Sysmon 25 — Process tampering.** Detects advanced evasion: process hollowing, process herpaderping, and process ghosting. If you see this, someone is doing something sophisticated.

## The PowerShell IDs (Script Visibility)

PowerShell is an attacker's best friend—it's already on every Windows machine, it's powerful, and it can run entirely in memory. These events give you visibility into what's being executed.

- **4104 — Script block logging.** The most important PowerShell event. It captures the **full text** of every script that runs—and here's the key—it logs it **after deobfuscation**. So even if the attacker base64-encodes their payload, you see the decoded version.

- **4103 — Module logging.** Logs which PowerShell cmdlets are being called and with what parameters. If someone runs `Invoke-Mimikatz`, you'll see it here.

- **400 / 403 — PowerShell engine start/stop.** If you see PowerShell v2 starting in an environment that should only be running v5+, that's a **downgrade attack**—attackers force the old version because it doesn't support script block logging.