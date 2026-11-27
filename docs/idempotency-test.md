# Idempotency Test

## Purpose

Demonstrate that a second, unchanged application of the baseline makes no changes. This document defines the test procedure; it does not assert that the test has already been run.

## Preconditions

- A snapshotted Debian or Ubuntu VM with console access.
- A verified SSH host key and working key-based login for a sudo-capable account.
- The first bootstrap completed successfully.
- The same inventory, variables, collection versions, and playbook are used for both runs.
- No unrelated package, configuration, or firewall changes occur between runs.

Run the second application immediately after the first. The APT cache task has a 3,600-second validity window, so waiting longer can legitimately refresh metadata.

## Procedure

From the repository root in Bash or WSL:

```bash
set -o pipefail
mkdir -p evidence
export ANSIBLE_NOCOLOR=1

ansible-playbook -i inventory/hosts.ini playbooks/bootstrap.yml \
  --limit lab-ubuntu --ask-become-pass \
  2>&1 | tee evidence/bootstrap-first.log

ansible-playbook -i inventory/hosts.ini playbooks/bootstrap.yml \
  --limit lab-ubuntu --ask-become-pass \
  2>&1 | tee evidence/bootstrap-second.log

ansible-playbook -i inventory/hosts.ini playbooks/verify.yml \
  --limit lab-ubuntu --ask-become-pass \
  2>&1 | tee evidence/verify.log
```

Replace `lab-ubuntu` with the actual inventory hostname. `set -o pipefail` prevents `tee` from hiding a failed Ansible command. Do not use `--check` for the idempotency result; check mode does not exercise handlers reliably.

## Acceptance criteria

| Run | Required result |
| --- | --- |
| First successful application | Normally `changed > 0`; `unreachable=0`, `failed=0` |
| Immediate second application | Every host has `changed=0 unreachable=0 failed=0` |
| Verification | Every host has `changed=0 unreachable=0 failed=0` |

Inspect the full task output, not only the recap. A zero recap with ignored errors is not acceptable. The SSH handler should appear only when the drop-in changed, and the Docker restart handler should appear only when Docker packages changed.

Record the hostname, OS release, architecture, playbook revision, Ansible and collection versions, test date, and both recaps. Keep evidence free of passwords, private keys, tokens, and unredacted sensitive inventory values.

## Interpreting unexpected changes

- **APT cache refresh:** More than one hour may have elapsed, or the cache may have been invalidated.
- **Package installation:** A package was removed or upgraded outside Ansible, or the repository metadata changed.
- **Timezone:** Another process changed the timezone.
- **Admin user or group:** Group membership, shell, or account state drifted.
- **SSH:** The drop-in changed, was deleted, or was reordered relative to another configuration source.
- **Docker:** Packages changed or the service was stopped externally. Service handlers are not a substitute for checking service drift.
- **UFW:** Rules, logging, or policies were changed outside the role.
- **Repository key:** The downloaded key was removed or replaced. The role does not force-redownload an existing key on every run.

Investigate the named changed task before changing the role. Do not hide drift with `changed_when: false` or ignored errors.

## Optional controlled drift test

On a disposable VM only, introduce one reversible drift, such as stopping Docker, then rerun the baseline. Confirm that Docker returns to `started` and that the immediately following unchanged run reports `changed=0`. Restore any deliberately altered package or firewall state through the appropriate role rather than ad hoc commands when possible.

## Evidence bundle

Retain:

1. `bootstrap-first.log` and `bootstrap-second.log`;
2. `verify.log`;
3. the exact non-secret variable overrides used;
4. the OS and tool versions;
5. a short note explaining any nonzero second-run changes;
6. confirmation that no secrets appear in the retained logs.

A completed bundle supports the portfolio claim for the tested VM and revision only.
