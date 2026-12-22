# homelab-ansible

Ansible playbooks that patch and health-check my homelab server: a single-node k3s cluster running my [url-shortener](https://github.com/jxcarter92/url-shortener) app.

One command updates every package, reboots only if the update needs it, waits for every Kubernetes pod to be ready, and confirms the app is healthy.

## How it works

```mermaid
flowchart LR
    A[Laptop - WSL<br>control node] -->|SSH| B[homelab<br>managed node]
    B --> C[Update packages]
    C --> D{Reboot<br>required?}
    D -->|Yes| E[Reboot and wait]
    D -->|No| F[Check pods are Ready]
    E --> F
    F --> G[Check url-shortener /healthz]
```

- **Control node:** my laptop (WSL), where Ansible runs.
- **Managed node:** `homelab`, an Ubuntu Server machine running k3s. Ansible connects over SSH, so nothing extra is installed on the server.

## Files

| File | What it does |
|------|--------------|
| `inventory.ini` | Lists the servers Ansible manages and their connection settings |
| `patch.yml` | The playbook: patch, reboot if needed, check pods, check the app |
| `patch.sh` | Shortcut that runs the playbook in one command |

## The playbook, task by task

| Task | Module | Why |
|------|--------|-----|
| Update all packages | `ansible.builtin.apt` | `update_cache` + `upgrade: dist` installs every available update |
| Check if a reboot is needed | `ansible.builtin.stat` | Ubuntu creates `/var/run/reboot-required` when an update needs a restart; the result is saved with `register` |
| Reboot if needed | `ansible.builtin.reboot` | Runs only `when: reboot_file.stat.exists`, then waits for the server to come back |
| Check all pods are ready | `ansible.builtin.command` | `kubectl wait --for=condition=Ready pods --all --timeout=120s`; `changed_when: false` because checking changes nothing |
| Test url-shortener health | `ansible.builtin.uri` | Calls the app's `/healthz` route; retries up to 10 times, 15 seconds apart (`until` / `retries` / `delay`), so pods have time to start after a reboot |

## Running it

From the laptop:

```bash
./patch.sh
```

which runs:

```bash
ansible-playbook -i inventory.ini patch.yml -K
```

`-K` asks for the sudo password, since patching needs root (`become: true`).

Useful checks before a real run:

```bash
ansible-playbook -i inventory.ini patch.yml --syntax-check   # is the YAML valid?
ansible-playbook -i inventory.ini patch.yml --check -K       # dry run: show what would change
```

## Design choices

- **Idempotent:** running it twice is safe. If everything is already up to date, the second run reports no changes, and it never reboots unless a reboot is actually required.
- **Reboot only when needed:** the playbook checks Ubuntu's reboot flag instead of rebooting every time.
- **Verifies the app, not just the server:** a patch run isn't done until every pod is Ready and the app answers `/healthz` with status 200.

## Notes

- **sudo-rs on Ubuntu 26.04:** the default `sudo` is now `sudo-rs`, which made Ansible's privilege escalation hang. `inventory.ini` sets `ansible_become_exe=sudo.ws` to use classic sudo instead.
- **Python interpreter:** `ansible_python_interpreter=/usr/bin/python3` is set in the inventory to avoid interpreter-discovery warnings.

## What's next

- Schedule patching to run automatically
- Organize tasks into roles as more playbooks are added
- Manage Job Radar with Ansible, with secrets kept in Ansible Vault
