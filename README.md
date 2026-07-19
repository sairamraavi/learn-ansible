# Learn Ansible 🚀

Welcome to **learn-ansible**, a beginner-to-advanced repository designed to help DevOps engineers, system administrators, and developers master **Ansible infrastructure automation** through real-world, hands-on examples.

## 📌 Repository Overview
This repository contains a curated collection of Ansible playbooks, roles, inventories, and configuration templates. It serves as a practical sandbox to understand how to automate application deployment, manage server configurations, and orchestrate complex IT environments seamlessly.

## 🛠️ What You Will Learn
* **Ansible Architecture:** Understanding control nodes, managed nodes, and inventory files.
* **Ad-Hoc Commands:** Executing quick, parallel commands across servers.
* **Playbook Development:** Writing clean, idempotent YAML configurations.
* **Variables & Facts:** Managing dynamic data and gathering system properties.
* **Ansible Roles:** Modularizing and reusing automation scripts for production scalability.
* **Vault & Security:** Protecting sensitive passwords, tokens, and SSH keys.

## 🚀 Getting Started
1. Clone the repository: `git clone https://github.com`
2. Install Ansible locally on macOS:
   1. Install Homebrew if needed: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
   2. Install Ansible directly: `brew install ansible`
   3. Verify installation: `ansible --version`
   4. Homebrew will install and configure Ansible automatically.
3. Explore the `/playbooks` directory to run your first automated task.

## 💻 Common Ansible Commands

Run these commands from this `learn-ansible` directory. The `-i inventory.ini` option tells Ansible which managed nodes to target.

### Check Ansible installation

```bash
ansible --version
```

### View hosts in the inventory

```bash
ansible-inventory -i inventory.ini --list
```

### Test connectivity to every managed node

```bash
ansible all -i inventory.ini -m ping
```

`all` targets every host in the inventory, and `-m ping` runs Ansible's ping module. A successful response is `pong`.

### Test connectivity to only the web-server group

```bash
ansible web -i inventory.ini -m ping
```

### Run an ad-hoc command

For example, check the operating-system details on all managed nodes:

```bash
ansible all -i inventory.ini -m command -a "uname -a"
```

### Run the Nginx installation playbook

```bash
ansible-playbook -i inventory.ini installnginx.yml
```

### Validate playbook YAML before making changes

```bash
ansible-playbook -i inventory.ini installnginx.yml --syntax-check
```

### Preview changes without applying them

```bash
ansible-playbook -i inventory.ini installnginx.yml --check
```

`--check` is dry-run mode. It shows what Ansible expects to change, but module support can vary.
