# Ansible LAMP Stack Provisioner

Automated provisioning of a LAMP (Linux, Apache, MySQL, PHP) web server environment using Ansible. Runs against any Debian/Ubuntu host and configures a production-ready web stack with a single command.

## What it does

- **common** role — baseline system setup: package updates, timezone config, deploy user
- **webserver** role — installs Apache, deploys a virtual host config via Jinja2 template, serves a sample app
- **database** role — installs MySQL, creates a database and restricted user, passwords managed with Ansible Vault

## Requirements

- Ansible 2.12+
- Target host: Ubuntu 22.04 (or Debian 12)
- SSH access to the target host

## Quick start

```bash
# 1. Clone the repo
git clone https://github.com/Andrutjalas1/ansible-lamp-provisioner.git
cd ansible-lamp-provisioner

# 2. Edit inventory with your host(s)
nano inventory/hosts.ini

# 3. Run the playbook
ansible-playbook -i inventory/hosts.ini site.yml --ask-vault-pass
```

## Project structure

```
ansible-lamp-provisioner/
├── site.yml                  # Main playbook — entry point
├── ansible.cfg               # Ansible configuration
├── inventory/
│   └── hosts.ini             # Target hosts and groups
└── roles/
    ├── common/               # Baseline system config
    ├── webserver/            # Apache + virtual host setup
    └── database/             # MySQL + DB/user creation
```

## Security

Database credentials are encrypted with Ansible Vault. Never committed in plaintext. To create your own vault file:

```bash
ansible-vault create group_vars/all/vault.yml
```

## Skills demonstrated

Ansible roles · Jinja2 templates · Ansible Vault · idempotent playbooks · inventory management · handlers
