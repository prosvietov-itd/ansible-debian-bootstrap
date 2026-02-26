# Server bootstrap with Ansible

This repository contains an Ansible playbook that bootstraps a fresh Linux server with swap, basic security hardening, Docker, and Nginx.

The playbook is intended for Debian/Ubuntu-based systems (for security, Docker, and Nginx roles) and assumes you have SSH access to the target host and sudo privileges.

## Features

- **Swap configuration**
  - Creates and formats a swap file at a configurable path (default `/swapfile`)
  - Sets secure permissions
  - Enables swap and adds it to `fstab`
- **Security baseline** (Debian family only)
  - Updates APT package cache
  - Installs useful tools: `htop`, `curl`, `git`, and others
  - Installs and enables `ufw` with rules for SSH (22), HTTP (80), and HTTPS (443)
  - Installs and enables `fail2ban`
- **Docker setup** (Debian family only)
  - Adds the official Docker GPG key and repository
  - Installs Docker Engine, CLI, containerd, and Docker Compose plugin
  - Adds the SSH user to the `docker` group
  - Ensures the Docker service is enabled and running
- **Nginx and Certbot** (Debian family only)
  - Installs Nginx, `certbot`, and the `python3-certbot-nginx` plugin
  - Ensures Nginx service is enabled and running

## Requirements

- Control machine:
  - Ansible installed
  - SSH access to the target host
- Target host:
  - Linux server (Debian/Ubuntu for security/docker/nginx roles)
  - Python installed (default on most distros)
  - User with sudo access

## Configuration

### Inventory

Use `hosts.example.ini` as a template and create your own `hosts.ini`:

```ini
[servers]
192.168.1.100 ansible_user=ubuntu
```

### Variables

In `playbook.yml` you can adjust:

- `swap_file_path` (default `/swapfile`)
- `swap_file_size_mb` (default `2048`)

You can also override these via inventory/group vars or extra vars:

```bash
ansible-playbook -i hosts.ini playbook.yml -e swap_file_size_mb=4096
```

## Usage

Ping hosts to verify connectivity:

```bash
ansible -i hosts.ini servers -m ping
```

Run the full bootstrap playbook:

```bash
ansible-playbook -i hosts.ini playbook.yml
```

If your sudo requires a password:

```bash
ansible-playbook -i hosts.ini playbook.yml --ask-become-pass
```

## Tags

You can run only specific parts of the setup using tags:

- `swap`
- `security`
- `docker`
- `nginx`

Examples:

```bash
# Only configure swap
ansible-playbook -i hosts.ini playbook.yml --tags swap

# Run security hardening and Docker setup
ansible-playbook -i hosts.ini playbook.yml --tags "security,docker"
```

