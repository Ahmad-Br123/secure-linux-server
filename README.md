# Secure Linux Server Lab

A hands-on, step-by-step home lab that takes a fresh **Ubuntu Server 24.04 LTS** virtual machine and hardens it for remote administration: static networking, a default-deny UFW firewall, and SSH locked down to key-only authentication.

Everything in this repository is reproducible. Follow the documents in order, copy the hardened configuration from [`configs/00-security.conf`](configs/00-security.conf), and use the screenshots as a visual reference for what success looks like.

---

## Repository Structure

```text
secure-linux-server/
├── README.md
├── docs/
│   ├── 01-lab-setup.md
│   ├── 02-ufw-firewall.md
│   ├── 03-ssh-configuration.md
│   └── 04-ssh-hardening.md
├── screenshots/
│   ├── network-connectivity.png
│   ├── ufw-status.png
│   └── ssh-key-login.png
└── configs/
    └── 00-security.conf
```

---

## Lab Architecture

| Component | Value |
| --- | --- |
| Hypervisor | VirtualBox 7.x (VMware / UTM also work) |
| Guest OS | Ubuntu Server 24.04 LTS (x86_64) |
| Hostname | `secure-lab` |
| Admin user | `labadmin` (member of `sudo`) |
| Adapter 1 (NAT) | `enp0s3` — internet access for updates |
| Adapter 2 (Host-only) | `enp0s8` — `192.168.56.10/24`, management network |
| Firewall | UFW — deny incoming by default, SSH rate-limited |
| SSH | Key-only (`ed25519`), no root login, no passwords |

```text
 +--------------------------+          +-----------------------------------+
 |    Your workstation      |  SSH 22  |        secure-lab (VM)            |
 |  ahmad@workstation       |--------->|  enp0s8: 192.168.56.10/24         |
 |  ~/.ssh/secure_lab_ed25519|  key    |  enp0s3: 10.0.2.15/24 (NAT)       |
 +--------------------------+          |  UFW: deny in / allow out         |
                                       +-----------------------------------+
```

> Replace `labadmin`, `ahmad`, and `192.168.56.10` with your own values where they appear.

---

## Documentation

| # | Guide | What you will do |
| --- | --- | --- |
| 01 | [Lab Setup](docs/01-lab-setup.md) | Build the VM, configure a static host-only IP with Netplan, update the system, and prove connectivity. |
| 02 | [UFW Firewall](docs/02-ufw-firewall.md) | Enable a default-deny firewall, rate-limit SSH, and verify every rule. |
| 03 | [SSH Configuration](docs/03-ssh-configuration.md) | Generate an `ed25519` key pair, install the public key, and create a client alias. |
| 04 | [SSH Hardening](docs/04-ssh-hardening.md) | Apply the hardened `sshd` drop-in, disable password login, and audit the result. |

---

## Screenshots

### Network connectivity (`ip addr`, `ping`)

![Network connectivity check](screenshots/network-connectivity.png)

### UFW status (`sudo ufw status verbose`)

![UFW status showing default deny and rate-limited SSH](screenshots/ufw-status.png)

### Key-based SSH login and effective `sshd` settings

![SSH key login and hardened sshd configuration](screenshots/ssh-key-login.png)

---

## Quick Start

```bash
# On the server - deploy the hardened SSH drop-in
sudo install -o root -g root -m 644 configs/00-security.conf /etc/ssh/sshd_config.d/00-security.conf
sudo sshd -t
sudo systemctl reload ssh

# Verify the effective configuration
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries)'
```

> **Important:** Complete [03-ssh-configuration.md](docs/03-ssh-configuration.md) first and confirm that key-based login works in a **new terminal** before deploying `00-security.conf`. Once password authentication is disabled, a lost key means console-only access.

---

## Hardening Checklist

- [ ] Static management IP on an isolated host-only network
- [ ] System fully updated (`apt full-upgrade`)
- [ ] UFW enabled with `deny (incoming)` by default
- [ ] SSH rate-limited with `ufw limit 22/tcp`
- [ ] `ed25519` key pair generated; private key never leaves the workstation
- [ ] `PermitRootLogin no`
- [ ] `PasswordAuthentication no`
- [ ] `KbdInteractiveAuthentication no`
- [ ] `PubkeyAuthentication yes` and `AuthenticationMethods publickey`
- [ ] `MaxAuthTries 3` and `LoginGraceTime 30`
- [ ] Idle sessions dropped (`ClientAliveInterval 300`, `ClientAliveCountMax 2`)
- [ ] Password login refused in a live test
- [ ] Configuration validated with `sshd -t`

---

## References

- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [OpenSSH `sshd_config(5)`](https://man.openbsd.org/sshd_config)
- [UFW manual](https://manpages.ubuntu.com/manpages/noble/en/man8/ufw.8.html)
- [Netplan documentation](https://netplan.readthedocs.io/)

## Disclaimer

This lab is for educational use on an isolated virtual network. Always keep an existing SSH session open while changing remote-access settings, and test changes before closing it.
