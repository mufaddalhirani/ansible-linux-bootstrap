# Troubleshooting

## Before changing anything

Keep an existing SSH session open and confirm console access. Prefer a VM snapshot before retrying a failed bootstrap. Capture the failing task and host recap without credentials. The bootstrap runs one host at a time and stops the play on a fatal error, but it cannot undo every external side effect.

## Inventory, connection, and sudo

### No hosts matched or the wrong host was targeted

The playbooks select `hosts: lab`; `localhost` is in a separate `[local]` group. Uncomment a host under `[lab]`, then inspect the parsed inventory:

```bash
ansible-inventory -i inventory/hosts.ini --list
ansible-playbook -i inventory/hosts.ini playbooks/bootstrap.yml --list-hosts
```

Use `--limit HOSTNAME` for the first run. Do not point the playbook at production systems.

### Host-key verification failed

Read the host-key fingerprint from the VM console and compare it with the SSH client's fingerprint. Add only the verified key to `known_hosts`. Do not disable host-key checking or blindly trust network scanners. If the VM was rebuilt, verify the new fingerprint through the console before replacing the old entry.

### Authentication or sudo failed

Confirm key-based login as the inventory `ansible_user`, then run `sudo -v` in an SSH session. Use `--ask-become-pass` when that account must enter a sudo password. If key login itself fails, fix access before running SSH hardening; this project intentionally does not distribute passwords or private keys.

### Python or APT module errors

The target needs `/usr/bin/python3` and working APT bindings. Set `ansible_python_interpreter=/usr/bin/python3` in the lab group if interpreter discovery chooses an unsuitable path. Repair Python/APT through the distribution's console or image tooling before retrying; do not add shell bootstrapping merely to bypass a broken target.

### Unsupported platform or service manager

The playbooks require Debian or Ubuntu with systemd. Containers, WSL, non-systemd images, and unsupported derivatives fail the preflight assertion. Use a full lab VM rather than weakening the assertion.

## Administrative account and Docker group

### `docker_user` does not exist

`admin_user` defaults to `docker_user`. Either set both to an existing account, as in the inventory examples, or explicitly enable `create_admin_user` and configure `admin_user`. The Docker role fails rather than silently skipping group membership.

### New admin account cannot log in

Account creation provisions no password or authorized key, and the new password is locked. Install the trusted public key through a separate process, check ownership and permissions under the account's home directory, and include the account in `ssh_allowed_users` only after key login works. Never troubleshoot by adding a plaintext password to Ansible variables.

### Docker group membership is not active

Group membership applies to new login sessions. Sign out and back in, or start a new SSH session, before running Docker without sudo. Treat the `docker` group as root-equivalent and remove untrusted users promptly through a deliberate configuration change.

## SSH hardening and lockout recovery

### `sshd -t` failed

The template's validation prevents an invalid rendered drop-in from being installed. The handler also validates the complete configuration before reloading. If validation fails, SSH is not reloaded and the running daemon retains its previous configuration.

From the console:

1. Run `sudo sshd -t` and read the first error.
2. Inspect `/etc/ssh/sshd_config` and `/etc/ssh/sshd_config.d/*.conf`, remembering that the first obtained value generally wins.
3. Repair the conflicting directive or move the offending managed file out of the `.conf` include path.
4. Run `sudo sshd -t` again.
5. Reload SSH with `sudo systemctl reload ssh`, then test a new session before closing the console session.

Do not restart SSH repeatedly while the configuration is invalid. A syntactically valid file can still lock out users if it excludes the connection account or changes authentication without a working key.

### Current user is not allowed

The role fails before installing the drop-in when a non-empty `ssh_allowed_users` list omits the connection account. Add the actual `ansible_user` to the list. An empty list means this role adds no restriction; existing restrictions in other SSH configuration still apply.

### Password login was disabled unexpectedly

`ssh_password_authentication: null` preserves the image's policy. An explicit `no` sets both password and keyboard-interactive authentication to `no`. Check the variable sources and effective configuration:

```bash
ansible-config dump --only-changed
sudo sshd -T | grep -E '^(passwordauthentication|kbdinteractiveauthentication) '
```

Use console access to restore a known-good policy or add a verified authorized key. Prefer keys; do not commit credentials to recover access.

### New SSH port does not accept connections

The managed port must be open in UFW and in any hypervisor, cloud security group, or NAT rule. Test from a separate session:

```bash
ss -ltnp | grep ssh
sudo ufw status verbose
ssh -p PORT USER@HOST
```

If needed, temporarily retain the old port in `ufw_extra_rules` during a planned transition. Keep console access until the new port and key-based login are proven.

### Emergency console recovery

From the VM console, inspect `sudo ufw status verbose`. If UFW is the problem, allow the verified SSH port with `sudo ufw allow PORT/tcp`. Only if console access is stable and recovery requires it, disable UFW with `sudo ufw --force disable`, then repair the Ansible variables and reapply deliberately. UFW reset is not part of this project.

## Docker installation

### Repository download or signature failure

Check outbound HTTPS access, DNS, proxy settings, system time, and the configured URL. The official repository uses `/etc/apt/keyrings/docker.asc` and a `signed-by` directive. Do not replace this with an unverified key or `trusted=yes`.

### Repository or architecture is unsupported

Docker publishes repositories for supported Debian/Ubuntu releases and a limited architecture set. Confirm `ansible_distribution`, `ansible_distribution_release`, and the architecture mapping. Unsupported releases need a supported VM image; do not silently redirect to an unrelated repository.

### Package conflicts or held packages

Distribution packages such as `docker.io` or separately managed container runtimes can conflict with Docker CE. The role deliberately does not remove packages. Inspect `apt-cache policy`, package holds, and the APT error, then plan and test any migration on a disposable VM. Remove holds only with an explicit operational decision.

### Docker service fails after installation

Inspect:

```bash
sudo systemctl status docker --no-pager
sudo journalctl -u docker -u containerd --no-pager -n 100
sudo docker info
```

Check storage, kernel, cgroup, and containerd errors. Do not bypass service validation or mark the handler successful when Docker is unhealthy.

## UFW

### UFW activation blocks another lab service

The baseline denies new inbound connections by default. Add the required source-restricted rule to `ufw_extra_rules` before applying it. Existing rules are not reset. Use the console if the management session is interrupted.

### Verification cannot find the SSH rule

Compare `ssh_port` and `ufw_ssh_rule.port`, then run `sudo ufw status verbose`. The verifier looks for a line containing the configured TCP port followed by `ALLOW IN`. A stale override or a manually modified rule can make the declared baseline differ from the live firewall.

## Static checks and repeat runs

### Collection not found

Install the declared collection and use the repository configuration:

```bash
ansible-galaxy collection install -r requirements.yml
ansible-config dump | grep -E 'COLLECTIONS_PATH|ROLES_PATH'
```

The workflow pins `ansible-core` 2.17.3 and `ansible-lint` 24.7.0. Local version drift can produce different lint results.

### Lint or syntax failure

Run syntax checks for both playbooks, then `ansible-lint --strict`. Fix the reported source rather than excluding the rule globally. `--syntax-check` does not contact a VM and does not prove module arguments or live service behavior.

### Second run reports changes

Use the procedure in [idempotency-test.md](idempotency-test.md). Check whether the APT cache expired, packages or services drifted, the SSH drop-in changed, or UFW was modified externally. Preserve the task output as evidence and investigate the cause instead of suppressing change reporting.
