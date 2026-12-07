In Ansible, ==**`site.yml` is the standard naming convention for your master playbook**==. It acts as the main entry point that orchestrates the configuration of your entire infrastructure ("site") by importing smaller, role-specific playbooks or mapping host groups to roles. 

### Dictionaries (key-value pairs)
---
- name: Configure web server
  hosts: all
  become: true

  vars:
    http_port: 80
    max_clients: 200
In this example, `vars` is a dictionary that sets the values for `http_port` and `max_clients` variables. These variables can be used throughout the playbook.

### Lists (Sequences)
Lists define a collection of items identified by leading hyphens (-). Ansible uses lists to specify multiple items under a key, such as tasks, hosts, or values for Ansible modules.
…Output omitted…  
  tasks:
    - name: Install apache
      ansible.builtin.package:
        name: httpd
        state: present
    - name: Write the apache config template file
      ansible.builtin.template:
        src: httpd.conf.j2
        dest: /etc/httpd.conf
       mode: 0644
   Each task is an item under the `tasks` section. Note that each task starts with a hyphen (-) to indicate an item in the list. For example, `- name: Install apache`.
### Scalars

Scalars are basic, single-value data types. In Ansible, scalars are primarily used to specify variable values, module parameters, and more. In this learning path, we will cover two fundamental YAML scalars, strings and integer

### Using YAML comments in Ansible

YAML comments begin with a # charac

# What is an Ansible Role—and how is it used?

An Ansible® Role is a self-contained, portable unit of Ansible automation that serves as the preferred method for grouping related tasks and associated variables, files, handlers, and other assets in a known file structure. While automation tasks can be written exclusively in an Ansible Playbook, Ansible Roles allow you to create bundles of automation content that can be run in 1 or more plays, reused across playbooks, and shared with other users in collections.

roles/
    common/               # this hierarchy represents a "role"
        tasks/            #
            main.yml      #  <-- tasks file can include smaller files if warranted
        handlers/         #
            main.yml      #  <-- handlers file
        templates/        #  <-- files for use with the template resource
            ntp.conf.j2   #  <------- templates end in .j2
        files/            #
            bar.txt       #  <-- files for use with the copy resource
            foo.sh        #  <-- script files for use with the script resource
        vars/             #
            main.yml      #  <-- variables associated with this role
        defaults/         #
            main.yml      #  <-- default lower priority variables for this role
        meta/             #
            main.yml      #  <-- role dependencies
        library/          # roles can also include custom modules
        module_utils/     # roles can also include custom module_utils
        lookup_plugins/   # or other types of plugins, like lookup in this case

    webtier/              # same kind of structure as "common" was above, done for the webtier role
    monitoring/           # ""
    fooapp/               # ""
By default, Ansible will look in most role directories for a `main.yml` file for relevant content (also `main.yaml` and `main`):

- `tasks/main.yml` - A list of tasks that the role provides to the play for execution.
    
- `handlers/main.yml` - handlers that are imported into the parent play for use by the role or other roles and tasks in the play.
    
- `defaults/main.yml` - very low precedence values for variables provided by the role (see [Using variables](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html#playbooks-variables) for more information). A role’s own defaults will take priority over other role’s defaults, but any/all other variable sources will override this.
    
- `vars/main.yml` - high precedence variables provided by the role to the play (see [Using variables](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html#playbooks-variables) for more information).
    
- `files/stuff.txt` - one or more files that are available for the role and its children.
    
- `templates/something.j2` - templates to use in the role or child roles.
    
- `meta/main.yml` - metadata for the role, including role dependencies and optional Galaxy metadata such as supported platforms. This is required for uploading into galaxy as a standalone role, but not for using the role in your play.
    

Note

![[Pasted image 20261205083300.png]]

**Ansible Galaxy roles** are ==reusable, self-contained automation packages hosted on [Ansible Galaxy](https://galaxy.ansible.com/) that bundle tasks, variables, templates, files, and handlers== so you don't have to write common setup code from scratch.

How Role Structure Works

A standard role organizes automation into predictable folders: [[1](https://kokil.com.np/blog/ansible-roles-and-galaxy)]

- `tasks/` — Main list of tasks executed by the role.

- `defaults/` — Low-priority variables meant to be overridden easily.

- `vars/` — Higher-priority variables specific to the role.

- `handlers/` — Tasks triggered by `notify` (such as restarting a service).

- `templates/` — Jinja2 (`.j2`) configuration templates.

- `files/` — Static files copied directly to target hosts.

- `meta/` — Metadata, platform support, and role dependencie

in Ansible, the **`register` keyword captures the output of a task and stores it in a variable** for use in subsequent tasks within the same playbook run