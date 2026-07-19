# Ansible Notes

## What is Ansible?

**Ansible** is an open-source automation and configuration-management tool. It lets us describe the required state of servers in simple YAML files and apply that configuration to one or many machines.

For example, instead of logging in to every web server to install Nginx and start its service, Ansible can do it consistently for all servers in one command.

Ansible is commonly used for:

- Installing and configuring software
- Managing users, files, services, packages, and operating-system settings
- Deploying applications
- Running repeatable operational tasks, such as backups or log cleanup
- Coordinating changes across multiple systems (orchestration)
- Provisioning cloud resources such as virtual machines, networks, and storage

## What is Infrastructure as Code (IaC)?

**Infrastructure as Code (IaC)** means defining and managing infrastructure in files rather than performing manual, click-by-click configuration.

Those files can be stored in Git, reviewed by teammates, versioned, and reused. With Ansible, YAML playbooks are the code that describes how servers should be configured.

Example: this task describes the desired state: Nginx must be installed.

```yaml
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
```

If Nginx is already installed, Ansible normally makes no change. This property is called **idempotency**: running the same automation repeatedly should safely lead to the same desired result.

> Note: Tools such as Terraform are often used to create infrastructure (VMs, networks, cloud resources), while Ansible is frequently used to configure software and settings on that infrastructure. Both are IaC tools and can be used together.

## Why use Ansible instead of only Bash scripting?

Bash scripts are useful for quick, local, imperative tasks: they tell the shell exactly which commands to run. Ansible is designed for repeatable management across many systems.

| Bash scripting | Ansible |
| --- | --- |
| Usually runs commands step by step | Describes the desired state of a system |
| You must write checks to avoid repeated changes | Many modules are idempotent by default |
| Error handling and reporting are custom work | Provides structured output, status, and error reporting |
| Managing many hosts needs loops, SSH logic, and organization | Inventory and host groups manage many hosts cleanly |
| Scripts can become OS-specific | Modules provide a consistent interface for common actions |

For example, a Bash script might use `apt install -y nginx`. Ansible uses an `apt` module and records whether Nginx was actually changed. Bash still has a place: Ansible can run Bash commands when no suitable module exists, but using a dedicated module is preferred.

## Agentless automation and orchestration

### Agentless

Ansible is **agentless**. Usually, no Ansible software needs to be installed and continuously running on the target server. The control node connects to Linux managed nodes using SSH (and commonly uses WinRM/PowerShell remoting for Windows) and runs the required work remotely.

The managed node generally needs:

- Network access from the control node
- SSH and a user account for Linux targets
- Python for most Linux Ansible modules

### Automation vs. orchestration

- **Automation** performs an individual task, such as installing Nginx on a server.
- **Orchestration** coordinates several dependent tasks or systems in the right order, such as creating a cloud VM, configuring the web server, deploying an application, then adding it to a load balancer.

## Core Ansible terms

### Ansible node

An **Ansible node** is any machine participating in Ansible automation. Nodes are normally classified as either a control node or a managed node.

### Control node

The **control node** is the machine where Ansible is installed and from which commands and playbooks are run. It reads the inventory, connects to managed nodes, and applies the requested configuration.

Example: a DevOps engineer runs `ansible-playbook -i inventory.ini webserver.yml` from their laptop, a CI/CD runner, or an administration VM. That machine is the control node.

### Managed node

A **managed node** is a target system that Ansible configures. It can be a Linux server, Windows server, network device, cloud instance, or another supported target.

Example: `web-01` and `web-02` are Ubuntu servers that should run Nginx. They are managed nodes. The control node connects to them over SSH; Ansible itself does not need to run as a permanent agent on them.

### Inventory

An **inventory** is a file (or dynamic source) listing managed nodes and organizing them into groups. Groups make it easy to run the same playbook against related machines.

Example `inventory.ini`:

```ini
[webservers]
web-01 ansible_host=192.168.1.10
web-02 ansible_host=192.168.1.11

[databases]
db-01 ansible_host=192.168.1.20

[all:vars]
ansible_user=ubuntu
```

In this example, `webservers` and `databases` are groups. A play can target only `webservers` without changing the database server.

### Module

A **module** is a reusable unit of code that Ansible executes to perform a specific action. Modules hide platform-specific commands and help make automation idempotent.

Common modules include:

- `ansible.builtin.apt` — manage packages on Debian/Ubuntu
- `ansible.builtin.yum` or `ansible.builtin.dnf` — manage packages on Red Hat-based systems
- `ansible.builtin.service` — start, stop, or enable services
- `ansible.builtin.copy` — copy files to managed nodes
- `ansible.builtin.user` — create or manage users

Example module use:

```yaml
ansible.builtin.service:
  name: nginx
  state: started
  enabled: true
```

### Playbook

A **playbook** is a YAML file that describes automation. It contains one or more **plays**. Each play selects target hosts and defines the tasks that should run on them.

Example `webserver.yml`:

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Start Nginx and enable it at boot
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run it from the control node:

```bash
ansible-playbook -i inventory.ini webserver.yml
```

### Task

A **task** is one named action in a play. A task normally calls one module with the parameters needed to reach the required state.

From the playbook above, this is one task:

```yaml
- name: Start Nginx and enable it at boot
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

It uses the `service` module to ensure that Nginx is running now and will also start after the next server reboot.

### Role

An Ansible **role** is a reusable, organized collection of Ansible automation for one purpose. Roles package related tasks, variables, templates, files, and handlers into a standard directory structure.

Roles help keep large playbooks clean. Instead of placing all web-server configuration in one long playbook, we can create a `webserver` role once and use it for development, test, and production environments.

Typical role structure:

```text
roles/
└── webserver/
    ├── tasks/
    │   └── main.yml        # Main tasks for this role
    ├── handlers/
    │   └── main.yml        # Actions triggered by changes, such as restarting Nginx
    ├── templates/          # Dynamic configuration-file templates
    ├── files/              # Static files to copy to managed nodes
    ├── defaults/
    │   └── main.yml        # Default variables; easy to override
    └── vars/
        └── main.yml        # Role-specific variables
```

Example `roles/webserver/tasks/main.yml`:

```yaml
---
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true

- name: Start Nginx and enable it at boot
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

Use the role from a small playbook:

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: true
  roles:
    - webserver
```

In this example, the playbook says **where** to apply configuration (`webservers`), and the role contains **how** to configure a web server. Roles can also be shared through Ansible Galaxy or private Git repositories.

## How the pieces work together

```text
Control node
  ├── inventory.ini  -> identifies web-01 and web-02 as webservers
  └── webserver.yml  -> contains tasks using Ansible modules
          |
          | SSH
          v
Managed nodes: web-01, web-02
  └── Nginx installed, started, and enabled
```

In short: the control node runs a playbook; the playbook targets host groups from the inventory; each task uses a module to configure managed nodes.
