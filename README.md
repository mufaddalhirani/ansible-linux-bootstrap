# Ansible Linux Bootstrap

**Status: Code scaffold ready — execution pending in Ubuntu VM**

Owner: Mufaddal Hirani, final-year BSc IT student. This project is an infrastructure portfolio artifact for NOC, network, and Linux roles. It is a reusable lab baseline, not a record of a completed deployment.

## Scope

The playbooks target the `lab` inventory group and configure systemd-based Debian or Ubuntu VMs with:

- base packages, APT cache maintenance, and a configurable timezone;
- optional administrative group and account creation;
- a validated OpenSSH hardening drop-in that preserves key-based access;
- Docker Engine from Docker's official signed APT repository;
- UFW with an SSH allow rule, default-deny ingress, and allowed egress;
- a separate, read-only verification playbook.

The default `localhost` entry is intentionally outside the `lab` group. Bootstrap commands do not modify the Ansible control node.

## Safety first

1. Use disposable or snapshotted lab VMs and confirm console access works before changing SSH or UFW.
2. Verify the SSH host-key fingerprint through the hypervisor console. Keep `host_key_checking = True`; do not use `StrictHostKeyChecking=no`.
3. Confirm the connection account can log in with an SSH key and can use sudo. No password or private key belongs in this repository.
4. Run against one host with `--limit`, inspect `--check --diff`, then keep the original SSH session open while testing a new session.
5. SSH is reloaded, not restarted, only after both the drop-in and complete configuration pass `sshd -t`. Existing sessions normally survive a reload.
6. UFW opens the configured SSH port before default-deny ingress is enabled. When changing ports, also permit the new port in the VM provider's firewall or security group and consider allowing the old port temporarily in `ufw_extra_rules`.
7. `ssh_password_authentication` defaults to `null`, which leaves the image's effective password-login policy unchanged. Setting it to `no` is an explicit, potentially disruptive opt-in. Test key-based login first.
8. `ssh_allowed_users` defaults to an empty list, so this role adds no `AllowUsers` rule. If you set a list, it must include the current `ansible_user`; the role fails before changing the file otherwise.
9. Membership in the `docker` group is effectively root access. Add only a trusted local account.
10. The roles do not reset UFW, remove conflicting Docker packages, delete users, rotate keys, or manage secrets.

## Requirements

### Control node

- Linux, macOS, or WSL with Python 3.10–3.12.
- `ansible-core` 2.17.x; the documented pin is 2.17.3.
- The `community.general` collection, version 10.x.
- SSH client access and a verified host-key entry for each lab VM.
- `ansible-lint` 24.7.0 for the same checks used by the workflow.

### Lab VM

- Debian or Ubuntu with systemd; a minimal server image is suitable.
- Python 3 available at `/usr/bin/python3` for Ansible's module execution.
- A non-root SSH account with key authentication and sudo privileges.
- Outbound HTTPS access to the distribution mirrors and `download.docker.com`.
- A supported Docker APT architecture: `amd64`, `arm64`, `armhf`, `ppc64el`, or `s390x`.

The automation assumes a full VM, not a container or a system without systemd. It does not install Python on a host that Ansible cannot reach.

## Quick start

Run these commands from the repository root. Examples use Bash; on Windows, use WSL or activate `.venv\Scripts\Activate.ps1` in PowerShell.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --disable-pip-version-check \
  ansible-core==2.17.3 ansible-lint==24.7.0
ansible-galaxy collection install -r requirements.yml
```

1. Open `inventory/hosts.ini`, uncomment one lab host, and replace the example address and account. `ansible.cfg` already points to this inventory.
2. Connect with SSH and compare the presented fingerprint with the fingerprint read from the VM console. Accept it only if they match.
3. Test connectivity and privilege escalation:

   ```bash
   ansible -i inventory/hosts.ini lab -m ansible.builtin.ping
   ansible -i inventory/hosts.ini lab --become \
     -m ansible.builtin.command -a 'id -u' --ask-become-pass
   ```

   The second command must return `0`. Omit `--ask-become-pass` when sudo is already configured for non-interactive use.

4. Preview the baseline against one host:

   ```bash
   ansible-playbook -i inventory/hosts.ini playbooks/bootstrap.yml \
     --limit lab-ubuntu --check --diff --ask-become-pass
   ```

   Check mode is a preview, not proof that package installation, handlers, or firewall transitions will succeed.

5. Apply and verify:

   ```bash
   ansible-playbook -i inventory/hosts.ini playbooks/bootstrap.yml \
     --limit lab-ubuntu --ask-become-pass
   ansible-playbook -i inventory/hosts.ini playbooks/verify.yml \
     --limit lab-ubuntu --ask-become-pass
   ```

6. Keep the first session open and test a fresh key-based SSH connection. If the port changed, use `ssh -p PORT USER@HOST`.

For repeatability and static checks:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/bootstrap.yml --syntax-check
ansible-playbook -i inventory/hosts.ini playbooks/verify.yml --syntax-check
ansible-lint --strict
```

The GitHub Actions workflow runs syntax checks and strict linting. It does not connect to a VM or use secrets.

## Inventory examples

The shipped inventory contains two commented examples. For existing cloud-image accounts:

```ini
[lab]
lab-ubuntu ansible_host=192.168.56.10 ansible_user=ubuntu admin_user=ubuntu
lab-debian ansible_host=192.168.56.11 ansible_user=debian admin_user=debian

[lab:vars]
ansible_python_interpreter=/usr/bin/python3
```

`admin_user` is also the default `docker_user`, so it must exist unless account creation is enabled. To create a separate account:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/bootstrap.yml \
  --limit lab-ubuntu --ask-become-pass \
  -e create_admin_user=true -e admin_user=nocadmin -e docker_user=nocadmin
```

The new account is password-locked and receives no authorized key. Provision its public key through a separate, trusted process before expecting SSH login. Never place a private key or password in inventory, group variables, extra variables, or logs.

For per-host policy, create a non-secret `host_vars/lab-ubuntu.yml` with values such as:

```yaml
ssh_port: 2222
ssh_allowed_users:
  - ubuntu
  - nocadmin
ssh_password_authentication: null
```

The default `lab_timezone` is `Europe/Berlin`; override it in `group_vars/all.yml` or per host. All checked-in variables are non-secret.

## Password authentication is opt-in

`ssh_password_authentication: null` emits no password-policy directive in the managed drop-in, preserving settings supplied by the base image. After proving that a key-based login works, disable password login explicitly:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/bootstrap.yml \
  --limit lab-ubuntu --ask-become-pass -e ssh_password_authentication=no
```

This sets both `PasswordAuthentication` and `KbdInteractiveAuthentication` to `no`. Setting the variable to `yes` is also explicit. Do not combine `no` with an account that has no working authorized key. The default `PermitRootLogin prohibit-password` still allows root login with a key; set `ssh_permit_root_login: "no"` only if that is intended.

## Roles

| Role | Purpose | Main safety or idempotency control |
| --- | --- | --- |
| `common` | APT cache, base packages, timezone, optional admin group/user | `cache_valid_time`, package `state: present`, creation gated by `create_admin_user` |
| `docker` | Official Docker repository, Engine/CLI, service, group membership | Architecture assertion, signed keyring, package `state: present`, restart handler |
| `firewall` | UFW package, SSH/additional rules, default policies, service | SSH allowed before activation; policies and rules are variables |
| `ssh_hardening` | OpenSSH drop-in and validated reload | Allow-list guard, `sshd -t` validation before template installation and reload |

Handlers live with their roles. SSH reload is conditional on a template change. Docker restart is notified only when its package task changes.

## Verification

`playbooks/verify.yml` is read-only and checks:

- required packages, service state, and enabled-at-boot state for SSH, Docker, and UFW;
- full SSH syntax and effective port, public-key, root-login, allow-list, and explicit password settings;
- active UFW, configured default policies, and the SSH allow rule;
- Docker daemon responsiveness and configured user membership in the `docker` group;
- the optionally created administrative account and configured timezone.

Useful manual spot checks from the VM console or an established session:

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(port|pubkeyauthentication|passwordauthentication|allowusers) '
sudo ufw status verbose
sudo systemctl is-active ssh docker ufw
docker version
getent group docker
timedatectl
```

A passing verification playbook is evidence for that VM at that time, not proof of production readiness.

## Idempotency test

After a successful first application, immediately run the same command again and compare the recaps:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/bootstrap.yml \
  --limit lab-ubuntu --ask-become-pass
```

The second unchanged run should report `changed=0`, `unreachable=0`, and `failed=0` for every host. The first run should normally report changes. See [docs/idempotency-test.md](docs/idempotency-test.md) for log capture, acceptance criteria, and common causes of unexpected changes.

## Troubleshooting

Start with [docs/troubleshooting.md](docs/troubleshooting.md). Frequent issues are missing inventory overrides, an absent `admin_user`, host-key or sudo failures, unsupported systemd/architecture assumptions, Docker package conflicts, and SSH/UFW changes made without console recovery access.

If SSH validation fails, the handler does not reload the service. Use the console, run `sudo sshd -t`, inspect the managed drop-in and other drop-ins, and repair or move the failing `.conf` file out of `/etc/ssh/sshd_config.d/`. Do not repeatedly restart SSH with an invalid configuration.

## Evidence checklist

Store sanitized evidence in the ignored `evidence/` directory or in the portfolio's evidence system:

- [ ] VM name, Debian/Ubuntu release, architecture, snapshot ID, and test date.
- [ ] Redacted inventory showing host, connection user, and `admin_user`; no credentials.
- [ ] First bootstrap recap and relevant changed tasks.
- [ ] Second bootstrap recap showing `changed=0 unreachable=0 failed=0`.
- [ ] Verification recap and effective SSH settings.
- [ ] UFW status and SSH/Docker service state.
- [ ] Docker Engine version and trusted user's group membership.
- [ ] Timezone and installed base-package evidence.
- [ ] A fresh key-based SSH session after the run, including a non-default port if used.
- [ ] Notes on deviations, failed attempts, and console recovery tests.
- [ ] Confirmation that logs contain no passwords, private keys, tokens, or personal host secrets.

Until those VM artifacts exist, the project status remains **Code scaffold ready — execution pending in Ubuntu VM**.

## License

[MIT](LICENSE), Copyright (c) 2026 Mufaddal Hirani.
