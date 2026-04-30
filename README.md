# ansible-lldap

Ansible project for deploying and managing [lldap](https://github.com/lldap/lldap) — a lightweight LDAP server — on a Proxmox VE homelab cluster.

lldap provides centralized authentication for homelab services. Initial deployment targets Immich, TrueNAS NFS share access, and the Docker VM. The inventory and roles are designed for fleet-wide expansion.

---

## Scope

This project is responsible for:

- Provisioning the lldap LXC container on `lala008` via the PVE API
- Installing and configuring the lldap service
- Base Debian hardening of the container (UFW, rsyslog, unattended-upgrades)
- Gotify failure notification via systemd `OnFailure=`

This project is **not** responsible for:

- Proxmox Backup Server configuration (`ansible-pbs`)
- Immich application deployment (`ansible-immich`)
- TrueNAS dataset or share provisioning (`ansible-immich`)
- lldap user and group schema (`playbooks/configure_lldap_users.yml` — not yet written)

---

## Infrastructure

| Host | Role | IP |
|---|---|---|
| lala008 | PVE node — hosts lldap LXC | 10.0.0.8 |
| lldap | lldap LXC container | 10.0.0.9 |
| gotify | Notification target | 10.0.0.6 |
| graylog | Log aggregation target | 10.0.0.104 |
| pihole | DNS (nameserver for LXC) | 10.0.0.10 |

---

## Project Structure

```
ansible-lldap/
├── ansible.cfg                             # Project Ansible configuration
├── requirements.yml                        # Collection dependencies
├── inventories/
│   ├── hosts.yml                           # Inventory — source of truth for all topology
│   ├── group_vars/
│   │   ├── all.yml                         # Global: ansible_user, timezone, DNS, log/notify hosts
│   │   ├── debian.yml                      # Debian defaults: apt, base packages, release
│   │   ├── lxc.yml                         # LXC provisioning defaults: template, memory, disk
│   │   ├── pve.yml                         # PVE API connection vars
│   │   ├── truenas.yml                     # TrueNAS API connection pattern
│   │   ├── ldap_servers.yml                # lldap service vars: ports, paths, version, secret refs
│   │   └── vault.yml                       # All secrets — encrypt before committing
│   └── host_vars/
│       ├── lldap.yml                       # LXC topology: vmid, IP, gateway, hostname
│       ├── docker.yml                      # Trixie release override
│       ├── lala110.yml                     # TrueNAS primary API key ref
│       └── lala160.yml                     # TrueNAS replica API key ref
├── roles/
│   ├── proxmox_lxc/                        # Reusable: create and start any LXC via PVE API
│   │   ├── defaults/main.yml               # Behavioral tuning: timeouts
│   │   ├── meta/main.yml
│   │   └── tasks/main.yml
│   ├── debian_bootstrap/                   # Reusable: first-run root bootstrap
│   │   ├── defaults/main.yml               # Behavioral tuning: shell, sudo options
│   │   ├── meta/main.yml
│   │   └── tasks/main.yml
│   └── debian_base/                        # Reusable: UFW, rsyslog, unattended-upgrades
│       ├── defaults/main.yml               # Feature flags: base_ufw_enabled, base_rsyslog_enabled
│       ├── handlers/main.yml
│       ├── meta/main.yml
│       ├── tasks/main.yml
│       └── templates/
│           └── rsyslog_graylog.conf.j2
├── playbooks/
│   └── deploy_lldap.yml                    # Four-play lldap deployment
└── templates/
    ├── lldap_config.toml.j2                # lldap service configuration
    ├── lldap.service.j2                    # lldap systemd unit
    ├── notify-gotify.j2                    # Gotify notifier shell script
    └── notify-gotify@.service.j2           # Gotify notifier systemd template unit
```

---

## Inventory Design

`inventories/hosts.yml` is the single source of truth for all host topology. No IP addresses, VMIDs, or host-specific facts appear anywhere else in the project except `inventories/host_vars/`.

Group membership drives which `group_vars` files apply:

| group_vars file | Applies to |
|---|---|
| `all.yml` | Every host |
| `debian.yml` | All Debian hosts (LXCs + Docker VM) |
| `lxc.yml` | All LXC containers |
| `pve.yml` | All PVE cluster nodes |
| `truenas.yml` | All TrueNAS VMs |
| `ldap_servers.yml` | lldap host only |
| `vault.yml` | Every host (secrets available fleet-wide) |

---

## Roles

### `proxmox_lxc`
Creates and starts an LXC container on a target PVE node via the `community.general.proxmox` module. Topology vars (vmid, IP, gateway) are sourced from `inventories/host_vars/` for the target LXC and passed in via `hostvars` from the play. Reusable for any future LXC deployment.

### `debian_bootstrap`
First-run role. Connects as root to a fresh Debian container, installs base packages, creates the `ansible` user, deploys the SSH authorized key, and configures passwordless sudo. After this role completes, all subsequent plays connect as `ansible_user`. Not idempotent on first run by design — root SSH is disabled or restricted after bootstrap in hardened environments.

### `debian_base`
Idempotent hardening role. Safe to re-run on any Debian host at any time. Configures UFW (default deny in, allow SSH), rsyslog forwarding to Graylog, and unattended-upgrades. fail2ban is not deployed — no direct internet exposure in this topology.

---

## Secrets and Vault

All secrets live in `inventories/group_vars/vault.yml`. This file must be encrypted with `ansible-vault` before committing.

```bash
# Encrypt (first time)
ansible-vault encrypt inventories/group_vars/vault.yml

# Edit in place
ansible-vault edit inventories/group_vars/vault.yml

# View decrypted
ansible-vault view inventories/group_vars/vault.yml
```

The vault password file path is set in `ansible.cfg`:
```
vault_password_file = ~/.ansible/.vault_pass_lldap
```

Required secrets:

| Variable | Purpose |
|---|---|
| `vault_pve_api_token_secret` | PVE API token for lala008 |
| `vault_lldap_admin_password` | lldap admin account password |
| `vault_lldap_jwt_secret` | JWT signing secret — generate with `openssl rand -hex 32` |
| `vault_gotify_lldap_token` | Gotify app token for lldap failure notifications |
| `vault_lala110_api_key` | TrueNAS primary API key |
| `vault_lala160_api_key` | TrueNAS replica API key |

---

## Deployment

See [RUNBOOK.md](RUNBOOK.md) for full pre-flight, execution, and validation steps.

Quick reference:

```bash
# Install collections
ansible-galaxy collection install -r requirements.yml

# Validate inventory
ansible-inventory --graph

# Full deploy
ansible-playbook playbooks/deploy_lldap.yml

# By phase
ansible-playbook playbooks/deploy_lldap.yml --tags provision
ansible-playbook playbooks/deploy_lldap.yml --tags bootstrap
ansible-playbook playbooks/deploy_lldap.yml --tags base
ansible-playbook playbooks/deploy_lldap.yml --tags install

# Targeted troubleshooting
ansible-playbook playbooks/deploy_lldap.yml --tags config
ansible-playbook playbooks/deploy_lldap.yml --tags notify
ansible-playbook playbooks/deploy_lldap.yml --check --diff --tags config
```

---

## Reusability

The three roles in this project are not lldap-specific:

- `proxmox_lxc` — call from any playbook that provisions an LXC
- `debian_bootstrap` — call from any playbook targeting a fresh Debian host
- `debian_base` — call from any playbook that needs base hardening

The `notify-gotify@.service` systemd template unit is also generic. Once deployed to a host, any future service on that host can trigger it with a single line in its service unit:

```ini
[Unit]
OnFailure=notify-gotify@%n.service
```

No additional Ansible work is needed on the notifier itself for new services — only a new vault token per service application.

When a second project begins consuming these roles, move them to a shared internal collection. Not before.

---

## Known Limitations

- lldap is a SPOF. Accepted by design — lala008 is the stable low-churn node.
- LDAPS (TLS) is not enabled. Port 6360 is defined in vars but inactive. Enable when an internal CA is available.
- SMTP for password reset is disabled. Enable via `lldap_smtp_enable: true` in `inventories/group_vars/ldap_servers.yml` when an SMTP relay is available.
- fail2ban is not deployed. No direct internet exposure — Tailscale handles perimeter. Re-evaluate if exposure changes.
