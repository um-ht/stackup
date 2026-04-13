# Server Setup — Ansible Playbook

Bootstraps a fresh Ubuntu 24.04 server with Docker, optional NVIDIA support,
and security hardening.

## Prerequisites

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install ansible-core
ansible-galaxy collection install -r collections/requirements.yml
```

The playbook uses the `community.general` and `ansible.posix` collections,
tracked in [`collections/requirements.yml`](./collections/requirements.yml).

## Quick start

1. **Edit `inventory.ini`** — set your server IP and PEM path:
   ```ini
   myserver ansible_host=1.2.3.4 ansible_user=ubuntu
   [servers:vars]
   ansible_ssh_private_key_file=~/.ssh/your-key.pem
   ```

2. **Tweak `group_vars/all.yml`** if needed (ports, deploy user, etc.).

3. **Run:**
   ```bash
   ansible-playbook -i inventory.ini server-setup.yml
   ```

4. **Optional syntax check before touching a server:**
   ```bash
   ansible-playbook -i inventory.ini server-setup.yml --syntax-check
   ```

## What it does

| Role | What happens |
|------|-------------|
| `common` | `apt upgrade`, install base tools, install `pciutils`, create `deploy` user, enable auto-security-updates |
| `docker` | Install Docker CE + Compose plugin from the official repo, configure `daemon.json`, add managed users to the `docker` group |
| `nvidia` | Detect GPU via `lspci -nn`; install NVIDIA drivers and `nvidia-container-toolkit` only when hardware is present |
| `security` | UFW firewall (22/80/443/8080), validated SSH hardening, fail2ban, sysctl tweaks, auditd |

## Notes

- Docker group membership is applied to the SSH login user from `inventory.ini`, plus the optional deploy user.
- NVIDIA setup does not force an automatic reboot. If drivers were installed or upgraded, reboot before relying on GPU containers.
- Generated local artifacts like `.venv/`, `.ansible/`, and downloaded collections are ignored by [`.gitignore`](./.gitignore).

## Selective runs (tags)

```bash
# Only update packages
ansible-playbook -i inventory.ini server-setup.yml --tags update

# Only Docker
ansible-playbook -i inventory.ini server-setup.yml --tags docker

# Skip GPU step
ansible-playbook -i inventory.ini server-setup.yml --skip-tags nvidia

# Only firewall + hardening
ansible-playbook -i inventory.ini server-setup.yml --tags security
```

## Customising firewall ports

In `group_vars/all.yml`:
```yaml
firewall_allowed_tcp_ports:
  - 22
  - 80
  - 443
  - 8080
  - 3000   # add any extra ports here
```

## Skipping the deploy user

```yaml
# group_vars/all.yml
create_deploy_user: false
```

## Directory structure

```
.
├── inventory.ini                  # hosts + SSH settings
├── server-setup.yml               # main playbook
├── collections/requirements.yml   # required Ansible collections
├── group_vars/
│   └── all.yml                    # global variables
└── roles/
    ├── common/tasks/main.yml      # system update + deploy user
    ├── docker/tasks/main.yml      # Docker CE installation
    ├── docker/handlers/main.yml   # Docker service handlers
    ├── nvidia/tasks/main.yml      # NVIDIA toolkit + GPU detection
    ├── nvidia/handlers/main.yml   # NVIDIA-related handlers
    ├── security/tasks/main.yml    # UFW, SSH, fail2ban, sysctl
    └── security/handlers/main.yml # SSH and fail2ban handlers
```
