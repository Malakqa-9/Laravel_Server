# Ansible Infrastructure Automation

This project automates the deployment, configuration, security, and maintenance of the infrastructure hosting a Laravel application using Ansible.

## Architecture

The infrastructure is composed of three Ubuntu Server virtual machines:
- BACKUP_SERVER: Ansible control node and backup management.
- WEB_SERVER: Hosts the Laravel application using Nginx and PHP-FPM.
- DB_SERVER: Hosts the MySQL database.

## Prerequisites

Before running the playbooks, make sure you have:
- Ubuntu Server on the managed machines.
- Python 3 installed on the managed machines.
- Ansible installed on the control node.
- SSH connectivity between the control node and managed machines.
- A user account with the required sudo privileges.

## Inventory Configuration

Create your local inventory file from the example:
```bash
cp inventory/hosts.example.ini inventory/hosts.ini
```
```

Edit inventory/hosts.ini with your server IP addresses and SSH username.
The real inventory file is excluded from Git to protect infrastructure information.

## Playbooks

The project includes the following playbooks:
- security.yml: Configures common and security settings on all managed hosts.
- webstack.yml: Deploys and configures the Laravel application on the web server.
- backup.yml: Runs the Laravel backup role locally from the control node.
- logrotate.yml: Configures log rotation on the web server.

## Roles

The automation is organized into reusable Ansible roles:
- common: Updates the APT cache and installs essential packages.
- security: Configures UFW firewall rules and Fail2ban.
- webstack: Installs and configures Nginx, PHP-FPM, and Laravel deployment.
- backup: Executes the application and database backup script.
- logrotate: Configures Laravel log rotation.

## Execution

Run the commands from the ansible directory:
```bash
ansible-playbook playbooks/security.yml
ansible-playbook playbooks/webstack.yml
ansible-playbook playbooks/backup.yml
ansible-playbook playbooks/logrotate.yml
```

## Validation

Check the inventory and validate playbook syntax before execution:
```bash
ansible-inventory --graph
ansible-playbook --syntax-check playbooks/security.yml
```
```

## Security Notes

Never commit real passwords, private SSH keys, tokens, or sensitive inventory files to Git.
