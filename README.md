# Ansible-linux-baseline

A minimal, opinionated Ansible playbook for hardening a fresh ubuntu/rocky server. Run it once and the server comes out with SSH locked down, a default deny firewall, brute-force protection, tailscale mesh VPN and zram, creating a baseline to run anything on it.

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Security Hardened](https://img.shields.io/badge/Security-Hardened-brightgreen?style=flat-square&logo=linuxfoundation&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-Integrated-5B49E9?style=flat-square&logo=tailscale&logoColor=white)
![Firewall](https://img.shields.io/badge/Firewall-UFW%20%2B%20Fail2Ban-blue?style=flat-square&logo=shautomatik&logoColor=white)
![CI](https://github.com/tanvir-glide/ansible-linux-baseline/actions/workflows/test-playbook.yml/badge.svg)
![CI](https://github.com/tanvir-glide/ansible-linux-baseline/actions/workflows/molecule.yml/badge.svg)

## Table of Contents

- [Core Features](#core-features)
- [Repository Structure](#repository-structure)
- [Usage](#usage)
  - [Prerequisites](#prerequisites)
  - [Server Pre-configuration](#1-server-pre-configuration)
  - [Install Ansible and Collections](#2-install-ansible-and-collections)
  - [Create Inventory File](#3-create-inventory-file)
  - [Configure Variables](#4-configure-your-variables)
  - [Run the Playbook](#5-run-the-ansible-playbook)
- [Troubleshooting](#troubleshooting)
- [Testing](#testing)
- [Roadmap](#roadmap)
- [References and Acknowledgments](#references-and-acknowledgments)
- [License](#license)

## Core Features

After a successful run the server will have:

- SSH restricted to key-based authentication only on port `2222`, root login disabled
- UFW (Debian/Ubuntu) or firewalld (Rocky) enabled with default-deny incoming traffic, open `tailscale0` access, and optional SSH rate limiting when `linux_baseline_expose_ssh_public` is `true`. UFW's `rule: limit` is per source IP; firewalld's rich-rule `limit value="5/m"` is a global bucket across matching source IPs, so fail2ban provides the per-IP brute-force protection
- Fail2ban automatically banning after 5 failed attempts for 24 hour
- Tailscale installed and running for remote access; unless `linux_baseline_expose_ssh_public` is `true`, the playbook fails fast if the node has not joined your tailnet (set `linux_baseline_tailscale_auth_key` to join automatically)
- System clock synchronized with NTP via the distribution's native service (systemd-timesyncd on Debian/Ubuntu, chronyd on Rocky), pool servers configurable via `linux_baseline_ntp_servers`
- Automatic security updates applied via unattended-upgrades (Debian/Ubuntu) or dnf-automatic (Rocky)
- Zram swap active, default `swap.img` removed

---

## Repository Structure

```bash
.
├── ansible.cfg
├── bootstrap.yml
├── CHANGELOG.md
├── CONTRIBUTING.md
├── examples
│   └── hosts.ini.example
├── docs
│   └── MANUAL_SETUP.md
├── LICENSE
├── molecule
│   ├── debian
│   │   ├── converge.yml
│   │   ├── molecule.yml
│   │   └── verify.yml
│   ├── rocky
│   │   ├── converge.yml
│   │   ├── molecule.yml
│   │   └── verify.yml
│   ├── shared
│   │   ├── verify_common.yml
│   │   └── verify_debian_family.yml
│   ├── ubuntu
│       ├── converge.yml
│       ├── molecule.yml
│       └── verify.yml
│   └── ubuntu2404
│       ├── converge.yml
│       ├── molecule.yml
│       └── verify.yml
├── playbook.yml
├── README.md
├── requirements.yml
└── roles
    └── linux_baseline
        ├── defaults
        │   └── main.yml
        ├── handlers
        │   └── main.yml
        ├── templates
        │   ├── 00-baseline.conf.j2
        │   ├── 99-custom.conf.j2
        │   ├── chrony.conf.j2
        │   ├── jail.local.j2
        │   ├── sshd_banner.j2
        │   └── timesyncd.conf.j2
        ├── tasks
        │   ├── base.yml
        │   ├── fail2ban.yml
        │   ├── firewall_debian.yml
        │   ├── firewall_redhat.yml
        │   ├── kernel.yml
        │   ├── main.yml
        │   ├── validate.yml
        │   ├── ntp.yml
        │   ├── ssh.yml
        │   ├── system.yml
        │   ├── tailscale.yml
        │   ├── updates_debian.yml
        │   └── updates_redhat.yml
        └── vars
            ├── debian.yml
            ├── main.yml
            └── redhat.yml
```

## Usage

### Prerequisites

- Server running **Ubuntu 22.04+, Debian 12+, or Rocky Linux 10+**, reachable over SSH with its initial password login
- Ansible installed on **host machine** (the machine you run the playbook from)
- `sshpass` on the host machine (needed once by the bootstrap playbook's password login)
- `ansible.posix` and `community.general` collections

### 1. Server Pre-configuration

The only manual step left is making sure you have an SSH key pair. Everything else - admin user, key deployment, disabling password logins - is automated by a one-time bootstrap playbook (run in [step 5](#5-run-the-ansible-playbook)). Note that `ansible_user` must already exist on the server to log in initially; the bootstrap ensures `/bin/bash` and sudo/wheel membership but does not create the login user from scratch.

#### Step 0: Make a ssh key (if needed)

If you do not already have an SSH key pair on your **local machine**, generate a modern, secure ed25519 key:

```bash
ssh-keygen -t ed25519
```

That's it. The old manual sequence (ssh-copy-id, hand-editing `sshd_config`, `visudo`, testing logins) is replaced by `bootstrap.yml`, which does all of it in one idempotent run by reusing the role's SSH tasks: deploy your public key -> disable SSH password authentication (sshd restarts at the end of the play, once the key is in place). You never log into the server by hand.

> sudoers is never modified by either playbook. `sudo` on the server keeps asking for its password between runs, exactly as before.


---

### 2. Install ansible and collections

Install Ansible on your host machine:

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install ansible -y

# Fedora / RHEL
sudo dnf install ansible -y

# Arch Linux
sudo pacman -S --noconfirm ansible

# macOS
brew install ansible
```

Then install the required collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

---

### 3. Create inventory file

Copy the shipped example and edit it for your server. `hosts.ini` itself is gitignored, so your real hosts and keys never get committed:

```bash
cp examples/hosts.ini.example hosts.ini
```

`hosts.ini`

```ini
[homelab]
192.168.0.150 ansible_port=22 ansible_user=your_username ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

---

### 4. Configure your variables

Open `roles/linux_baseline/defaults/main.yml` and set your values:

```yaml
linux_baseline_manage_user_ssh_key: true         # Create the user and deploy the SSH key
linux_baseline_username: "your_username"         # Primary user on the server
linux_baseline_pub_key: "~/.ssh/id_ed25519.pub"  # Path to ssh public key
linux_baseline_ssh_port: "2222"                  # Set your custom ssh port
linux_baseline_ssh_banner: "default"             # Pre-login banner; 'default' = stock warning, any other text = custom, empty = off
```

Other defaults you may want to override:

```yaml
linux_baseline_expose_ssh_public: false      # true only if the host must be reachable over public/LAN SSH (enables rate limiting on the SSH port)
linux_baseline_extra_tcp_ports: []           # Extra TCP ports to allow, e.g. ["80", "443"]
linux_baseline_tailscale_auth_key: ""        # Tailscale auth key for unattended tailnet join; empty = manual 'tailscale up'
```

> The pre-login banner is shown by sshd before authentication (via its `Banner` directive and `/etc/ssh/sshd_banner`), so it is visible to every connection attempt, including failed ones. It is off by default, setting `linux_baseline_ssh_banner` to `default` deploys the stock authorized-access warning, and any other non-empty value is used as the banner text verbatim.

> You can also set these variables in your inventory. Inventory values override the defaults. You then do not need to edit the role.
>
> Inventory values override the role defaults. Play 1 reads the defaults without `vars_files` and probes the configured `linux_baseline_ssh_port`, the inventory `ansible_port` (when present), and port `22`; set `linux_baseline_ssh_port=2223` in `hosts.ini` to override the default. Set `linux_baseline_skip_ssh_probe: true`, or use `ProxyJump`/`ProxyCommand`, to bypass the raw TCP probe and go directly to `wait_for_connection`.

> Note: with `linux_baseline_manage_user_ssh_key` left as `false` (the default), the user-creation and key-deploy steps are skipped. When set to `true`, both `linux_baseline_username` and `linux_baseline_pub_key` must be set.

> To tune individual sysctl keys without wiping the baseline dict, override `linux_baseline_sysctl_overrides` in your inventory (e.g. `linux_baseline_sysctl_overrides: { kernel.sysrq: 1 }`). These are merged on top of `linux_baseline_sysctl_params` per-key.
>
> Changing `linux_baseline_ssh_port` later does not remove the old UFW/firewalld port rule by itself. Set `linux_baseline_previous_ssh_ports` in your inventory (for example `["2222"]`) and the firewall tasks delete those stale rules on the next run.
>
> Rocky 10's `chrony-4.8-2.el10` package has no `/etc/chrony.d` include directive in `/etc/chrony.conf` (it only has `sourcedir /run/chrony-dhcp`). The role therefore continues to manage `/etc/chrony.conf` on RedHat rather than writing an unused drop-in; `chrony.conf.j2` replaces the distribution pool with `linux_baseline_ntp_servers`. Debian/Ubuntu use `/etc/systemd/timesyncd.conf.d/99-baseline.conf`.

---

### 5. Run the Ansible playbook

Run the bootstrap playbook **once** against the fresh server. It prompts for the server's initial SSH and sudo passwords, then reuses the role's SSH tasks to set up the admin user, your public key, and SSH key-only login:

```bash
ansible-playbook -i hosts.ini bootstrap.yml
```

> Connect as the user you intend to keep on the server (`ansible_user` in your `hosts.ini`); it must already exist to log in initially. The bootstrap keeps SSH on the connection port (`ansible_port`, default 22) so port-22-only firewalls don't lock you out; `playbook.yml` moves it to `linux_baseline_ssh_port`. The bootstrap run needs `sshpass` on your host machine.

Then run the baseline playbook with `-K` so Ansible asks for your sudo password once per run (Ansible caches it in memory for the whole run; sudoers on the server is never modified):

```bash
ansible-playbook -i hosts.ini playbook.yml -K
```

 Or run specific sections:

| Tag       | What it does                   |
| -----------| --------------------------------|
| packages  | System update + base packages; also reboots the host after a kernel update when `linux_baseline_reboot_on_kernel_update: true` (Debian via `/var/run/reboot-required`, RedHat via `needs-restarting -r`) |
| ssh       | SSH hardening + key deployment + SELinux port labeling |
| security  | ufw/firewalld, fail2ban, automatic updates |
| tailscale | Mesh VPN service               |
| kernel    | kernel hardening parameters (sysctl) |
| system    | zram, swap file removal, crontab permissions, NTP time sync |

> Tag-limited runs skip the base package install. On a fresh host, run `--tags packages` first so the packages each section needs are present. Be careful with `--tags security` on a fresh host: it skips `tailscale.yml`, which will lock you out if `linux_baseline_expose_ssh_public` is `false` and the node isn't on a tailnet yet.

``` bash
# Security hardening only
ansible-playbook -i hosts.ini playbook.yml -K --tags security

# SSH setup only
ansible-playbook -i hosts.ini playbook.yml -K --tags ssh

# Everything except the system
ansible-playbook -i hosts.ini playbook.yml -K --skip-tags system
```

---

## Troubleshooting

- ### **Playbook fails at the first task with "sudo: a password is required"**

  Sudo on the server requires a password (by design, and neither playbook modifies sudoers). Run the playbook with `-K` and enter your sudo password when prompted; Ansible reuses it for the rest of the run.


- ### **UFW locked me out of SSH**

  If the playbook fails mid-run and UFW is left in a broken state, access your server via your hosting provider's console and run `sudo ufw disable` to recover access, then re-run the playbook from the beginning.


- ### **Tailscale task fails**

  The Tailscale installer requires internet access from the target server. If your server is behind a restrictive firewall, allow outbound traffic on port `443` before running.

- ### **Playbook fails with "node is not authenticated to a tailnet"**

  With `linux_baseline_expose_ssh_public: false` (the default) SSH is expected to be reachable over the tailnet, so the playbook refuses to finish on a node that has not joined one. Either run `sudo tailscale up` on the host and re-run the playbook, or set `linux_baseline_tailscale_auth_key` in your inventory so the playbook joins the tailnet itself. The check is skipped when `linux_baseline_expose_ssh_public: true`, since the host stays reachable over public SSH.

### For manual step-by-step setup without Ansible, see [Manual Setup](./docs/MANUAL_SETUP.md).

---

## Testing

This playbook is tested using [Molecule](https://ansible.readthedocs.io/projects/molecule/) with podman as the container driver. Tests run automatically on every push via GitHub Actions. `molecule test` also converges a second time and fails if that run reports changes, so idempotence is verified, not just first-run posture. See [CONTRIBUTING.md](./CONTRIBUTING.md) for the local commands.

[![Molecule CI](https://github.com/tanvir-glide/ansible-linux-baseline/actions/workflows/molecule.yml/badge.svg)](https://github.com/tanvir-glide/ansible-linux-baseline/actions/workflows/molecule.yml)

### Test matrix

| Distro         | Status |
| ----------------| --------|
| Debian 12      | ✅      |
| Ubuntu 22.04   | ✅      |
| Ubuntu 24.04   | ✅      |
| Rocky Linux 10 | ✅      |


---

## Roadmap

- [x] NTP hardening
- [x] SSH banner / MOTD
- [x] Molecule tests for playbook validation
- [x] Distro-agnostic support (Debian, Rocky Linux)

### For a full list of changes, see [CHANGELOG.md](./CHANGELOG.md).

---

## References and Acknowledgments

### [Lynis by Cisofy](https://github.com/cisofy/lynis) - The open-source security auditing tool to benchmark and guide these hardening configurations

### [Linux Audit Blog](https://linux-audit.com) - A valuable resource website for in-depth technical guide for standard Linux system hardening practices.

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](./LICENSE) file for details.

Copyright (c) 2026 [@tanvir-glide](https://github.com/tanvir-glide)
