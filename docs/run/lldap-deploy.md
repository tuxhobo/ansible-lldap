# RUNBOOK: lldap Deployment

**Project:** ansible-lldap
**Target:** lldap LXC on lala008 (10.0.0.9)
**Playbook:** `playbooks/deploy_lldap.yml`
**Estimated time:** 15–20 minutes for a clean deploy

---

## Overview

The deployment runs four sequential plays. A single manual step is required between
Phase 1 and Phase 2. This is by design — the PVE nodes are API-only and do not
permit Ansible SSH shell access.

| Phase | Tag | Target | What happens |
|---|---|---|---|
| 1. Provision | `provision` | lala008 | LXC container created and started via PVE API |
| — | manual | lala008 web shell | ansible user created and SSH key deployed inside the container |
| 2. Bootstrap | `bootstrap` | lldap (as ansible) | sudo configured, hostname set, timezone set, unattended-upgrades enabled |
| 3. Base | `base` | lldap | UFW, rsyslog forwarding to Graylog applied |
| 4. Install | `install` | lldap | Gotify notifier deployed, lldap binary deployed, configured, and started |

---

## Pre-flight Checklist

Complete every item before running the playbook. Do not skip.

### 1. Verify VMID is free on lala008

```bash
ssh root@10.0.0.8 pct list
```

Confirm VMID `1008009` is not in use. it may be in use for one of 2 reasons:
  1. The lldap lxc container is already running
  2. Something else has taken this VMID.

If a new applicatin occupies VMID 1008009, then update 
`inventories/host_vars/lldap.yml`
with a free ID before proceeding.

### 2. Confirm the Debian 13 template is available on lala008

```bash
ssh root@10.0.0.8 ls /var/lib/vz/template/cache/ | grep debian-13
```

Expected output contains: `debian-13-standard_13.x-1_amd64.tar.zst`

If missing, download it from the PVE web UI: **lala008 → local → CT Templates → Templates → debian-13-standard**.

### 3. Confirm vault is accessible

```bash
ansible-vault view inventories/group_vars/all/vault.yml
```

Must decrypt without error. If the vault password file path in `ansible.cfg` is wrong
or the file is missing:

```bash
echo "your-vault-password" > ~/.ansible/.vault_pass_lldap
chmod 600 ~/.ansible/.vault_pass_lldap
```

Copy the value of 'vault_pve_api_token_secret' for the next step.

### 4. Verify PVE API token is working

```bash
curl -k -X GET "https://10.0.0.8:8006/api2/json/nodes" \
  -H 'Authorization: PVEAPIToken=ansible@pam!automation=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx' \
  | python3 -m json.tool | grep -B4 status
```
Replace "xxx...xxx" with the inventory value of 'vault_pve_api_token_secret' shown in step 3.

Expected: `"status": "online"` for lala008.

If this fails, check `inventories/group_vars/all/vault.yml`
for token ID alignment.


### 5. Confirm IP 10.0.0.9 is unused

```bash
ping -c 2 10.0.0.9
```

Expected: 100% packet loss. If something responds, resolve the IP conflict before proceeding.

### 6. Confirm collections are installed

```bash
ansible-galaxy collection list | grep -E "community\.(general|proxmox)|ansible\.(posix|utils)"
```

If missing:

```bash
ansible-galaxy collection install -r ./collections/requirements.yml
```

### 7. Validate inventory

```bash
ansible-inventory --list | python3 -m json.tool | grep -A5 lldap
ansible-inventory --graph
```

Confirm `lldap` appears under `lxc`, `ldap_servers`, and `debian` groups.

### 8. Confirm secrets are populated

```bash
ansible-vault view inventories/group_vars/all/vault.yml | grep CHANGEME
```

Empty output means all secrets are set. Generate `vault_lldap_jwt_secret` if not yet done:

```bash
openssl rand -hex 32
```

Edit vault:

```bash
ansible-vault edit inventories/group_vars/vault.yml
```

### 9. Create Gotify app and token for lldap

This step is manual. The token must exist in vault before the playbook runs.

1. Open Gotify at `http://10.0.0.6`
2. Navigate to **Apps → Add Application**
3. Name it `lldap`
4. Copy the generated token
5. Add the token to vault:

```bash
ansible-vault edit inventories/group_vars/all/vault.yml
```

Set `vault_gotify_lldap_token` to the copied token value.

6. Confirm Gotify is reachable from the control node:

```bash
curl -s -o /dev/null -w "%{http_code}" http://10.0.0.6/health
```

Expected: `200`.

### 10. Confirm Graylog is operational

```bash
curl -s -o /dev/null -w "%{http_code}" http://10.0.0.104:9000
```

Expected: `200`. If Graylog is down, rsyslog will buffer and forward when it
recovers — not a blocker, but note it.

### 11. Confirm GitHub is reachable from the lldap LXC

Phase 4 downloads the lldap binary from GitHub releases inside the LXC container,
not from lala008. The LXC must have outbound internet access.

After Phase 1 and the manual step complete, verify from the container:

```bash
ssh ansible@10.0.0.9 curl -s -o /dev/null -w "%{http_code}" \
  https://github.com/lldap/lldap/releases
```

Expected: `200`. If the LXC has no outbound internet access, pre-download the
binary and adjust the playbook to copy from local.

### 12. Verify lldap release binary exists

Confirm the pinned version `v0.6.1` release artifact exists:

```
https://github.com/lldap/lldap/releases/tag/v0.6.1
```

Confirm `lldap-v0.6.1-x86_64-unknown-linux-musl.tar.gz` is listed. If the version
has changed or the asset name differs, update `lldap_version` in
`inventories/group_vars/ldap_servers.yml` and verify the archive's internal
structure — the `unarchive` task uses `--strip-components=1` and will misplace
the binary if the tarball has no wrapper directory.

---

## Execution

### Phase 1 — Provision LXC

```bash
ansible-playbook playbooks/deploy_lldap.yml --tags provision
```

Verify before continuing:

```bash
ssh root@10.0.0.8 pct status 1008009
# expected: status: running
ping -c 2 10.0.0.9
# expected: replies from 10.0.0.9
```

---

### Manual Step — Create ansible user in the LXC

This step runs once on a fresh container. It cannot be automated — Ansible has no
SSH shell access to the PVE nodes and the container has no ansible user yet.

**Open the lala008 web shell** via the PVE web UI: lala008 → Shell.

Run the following as root on lala008:

```bash
pct exec 1008009 -- bash -c "
  apt update &&
  apt upgrade -y &&
  apt install -y sudo &&
  useradd -m -s /bin/bash ansible &&
  mkdir -p /home/ansible/.ssh &&
  chmod 700 /home/ansible/.ssh &&
  echo 'PASTE_ANSIBLE_PUBLIC_KEY_HERE' > /home/ansible/.ssh/authorized_keys &&
  chmod 600 /home/ansible/.ssh/authorized_keys &&
  chown -R ansible:ansible /home/ansible/.ssh &&
  usermod -aG sudo ansible &&
  mkdir -p /etc/sudoers.d &&
  echo 'ansible ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/ansible &&
  chmod 440 /etc/sudoers.d/ansible
"
```

Replace `PASTE_ANSIBLE_PUBLIC_KEY_HERE` with the contents of
`~/.ssh/ansible_pbs_key.pub` from the control node:

```bash
cat ~/.ssh/ansible_pbs_key.pub
```

Verify the ansible user is reachable before proceeding:

```bash
ssh -i ~/.ssh/ansible_pbs_key ansible@10.0.0.9 sudo whoami
# expected: root
```

If this fails, do not continue. Check the key and sudoers entry inside the container:

```bash
pct exec 1008009 -- cat /home/ansible/.ssh/authorized_keys
pct exec 1008009 -- cat /etc/sudoers.d/ansible
```
Check ability of ansible to reach the container using inventory values:
```bash
ansible lldap -m ping
# expected pong
```
If this fails, do not continue. Check inventory values for lldap host.
---

### Phase 2 — Bootstrap

```bash
ansible-playbook playbooks/deploy_lldap.yml --tags bootstrap
```

Verify before continuing:

```bash
# timezone is set
ssh -i ~/.ssh/ansible_pbs_key -i ~/.ssh/ansible_pbs_key ansible@10.0.0.9 timedatectl show --property=Timezone
# expected: Timezone=America/New_York
```

---

### Phase 3 — Base hardening

```bash
ansible-playbook playbooks/deploy_lldap.yml --tags base
```

Verify before continuing:

```bash
ssh -i ~/.ssh/ansible_pbs_key ansible@10.0.0.9 sudo ufw status
# expected: Status: active, with SSH rule present
ssh -i ~/.ssh/ansible_pbs_key ansible@10.0.0.9 sudo systemctl is-active rsyslog
# expected: active
```

---

### Phase 4 — Install lldap

```bash
ansible-playbook playbooks/deploy_lldap.yml --tags install
```

Proceed to post-run validation below.

---

### Full deployment (operational — after first run confirmed clean)

```bash
ansible-playbook playbooks/deploy_lldap.yml
```

---

### Targeted re-runs (troubleshooting)

Re-render config and restart service only:

```bash
ansible-playbook playbooks/deploy_lldap.yml --tags config
```

Re-deploy service unit and restart:

```bash
ansible-playbook playbooks/deploy_lldap.yml --tags service
```

Re-deploy Gotify notifier only:

```bash
ansible-playbook playbooks/deploy_lldap.yml --tags notify
```

Dry run — show what would change without making changes:

```bash
ansible-playbook playbooks/deploy_lldap.yml --check --diff --tags config
```

Step through install play task by task (interactive):

```bash
ansible-playbook playbooks/deploy_lldap.yml --tags install --step
```

---

## Post-run Validation

### 1. Confirm lldap service is running

```bash
ssh ansible@10.0.0.9 -i ~/.ssh/ansible_pbs_key sudo systemctl status lldap
```

Expected: `active (running)`.

### 2. Confirm lldap web UI responds

```bash
curl -s -o /dev/null -w "%{http_code}" http://10.0.0.9:17170
```

Expected: `200`. If connection refused:

```bash
ssh ansible@10.0.0.9 sudo journalctl -u lldap -n 50 --no-pager
```

### 3. Confirm LDAP port is listening

```bash
nc -zv 10.0.0.9 3890
```

Expected: `Connection to 10.0.0.9 3890 port [tcp/*] succeeded!`

### 4. Confirm UFW rules are correct

```bash
ssh -i ~/.ssh/ansible_pbs_key ansible@10.0.0.9 sudo ufw status verbose
```

Expected rules present:

| Port | Proto | Action |
|---|---|---|
| 22/tcp | tcp | ALLOW IN |
| 3890/tcp | tcp | ALLOW IN |
| 17170/tcp | tcp | ALLOW IN |

### 5. Confirm lldap admin login via web UI

Open `http://10.0.0.9:17170` in a browser.

Log in with:
- Username: `admin`
- Password: value of `vault_lldap_admin_password`

Expected: lldap dashboard loads. User list shows the default admin account.

### 6. Test Gotify notifier manually

```bash
ssh ansible@10.0.0.9 '/usr/local/bin/notify-gotify "lldap test" "Notifier working" 5'

ssh -i ~/.ssh/ansible_pbs_key ansible@10.0.0.9 '/usr/local/bin/notify-gotify "lldap test" "Notifier working" 5'
```

Expected: notification appears in Gotify at `http://10.0.0.6`.

If nothing arrives, verify the token rendered correctly:

```bash
ssh -i ~/.ssh/ansible_pbs_key ansible@10.0.0.9 sudo grep GOTIFY_TOKEN /usr/local/bin/notify-gotify
```

Confirm Gotify is reachable from the LXC:

```bash
ssh ansible@10.0.0.9 curl -s -o /dev/null -w "%{http_code}" http://10.0.0.6/health
```

Do not proceed without confirming the notifier works. The `OnFailure=` path cannot
be tested retroactively.

### 7. Confirm Gotify notifier systemd unit is registered

```bash
ssh -i ~/.ssh/ansible_pbs_key ansible@10.0.0.9 sudo systemctl status "notify-gotify@lldap.service"
```

Expected: unit is recognized by systemd. `inactive/dead` is correct — it only runs on failure.

### 8. Confirm rsyslog is forwarding to Graylog

```bash
ssh -i ~/.ssh/ansible_pbs_key ansible@10.0.0.9 sudo logger -t ansible-test "lldap post-deploy test message"
```

Check Graylog (`http://10.0.0.104:9000`) for a message with source `lldap` and tag
`ansible-test`. Allow 30 seconds for ingestion.

### 9. Idempotency check

Run the full playbook a second time. No task should report `changed`:

```bash
ansible-playbook playbooks/deploy_lldap.yml
```

Any `changed` on a second run indicates a non-idempotent task. Investigate and fix
before declaring the deployment stable.

---

## Rollback

lldap stores all data in `/var/lib/lldap/users.db`. If the deployment fails and the
LXC needs to be destroyed, run from the lala008 web shell:

```bash
pct stop 1008009
pct destroy 1008009
```

Re-run from Phase 1 after resolving the issue. If Phase 4 fails with a partially
configured lldap, prefer destroy-and-redeploy over attempting in-place repair.

No PBS snapshot is taken before this deployment. The container is fresh.

---

## Post-deployment Next Steps

1. **Create lldap groups and users** — run `playbooks/configure_lldap_users.yml` (separate playbook, not yet written)
2. **Configure Immich LDAP integration** — handled in `ansible-immich`
3. **Configure TrueNAS NFS access** — handled in `ansible-immich`

---

## Known Limitations

- lldap is a SPOF. Accepted by design.
- LDAPS (TLS) is not enabled. Port 6360 is defined but inactive. Enable when an internal CA is available.
- SMTP for password reset is disabled. Enable via `lldap_smtp_enable: true` in `inventories/group_vars/ldap_servers.yml` when an SMTP relay is available.
- fail2ban is not deployed. No direct internet exposure — threat model does not warrant it. Re-evaluate if exposure changes.
- The ansible user is created manually in the LXC via `pct exec` from the PVE web shell. This is a documented constraint of the API-only PVE ansible user. It applies to every new LXC container provisioned by this project.
