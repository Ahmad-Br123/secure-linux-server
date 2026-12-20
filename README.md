# Secure Linux Server Lab

A hands-on, step-by-step home lab that takes a fresh **Ubuntu Server LTS** virtual machine and hardens it for remote administration: a default-deny UFW firewall and SSH locked down to key-only authentication. The included screenshots were captured on **Ubuntu Server 26.04 LTS** in VirtualBox.

Everything in this repository is reproducible. Follow the documents in order, copy the hardened configuration from [`configs/00-security.conf`](configs/00-security.conf), and use the screenshots as a visual reference for what the baseline looks like.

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
│   ├── ufw-status.png
│   ├── listening-ports.png
│   ├── nmap-port-scan.png
│   └── sshd-baseline.png
└── configs/
    └── 00-security.conf
```

---

## Lab Architecture

| Component | Value (as captured in the screenshots) |
| --- | --- |
| Hypervisor | VirtualBox 7.x on Windows 11 |
| Guest OS | Ubuntu Server 26.04 LTS (x86_64) |
| Hostname | `ubuntu-server` |
| Admin user | `ubuntu-server` (member of `sudo`) |
| Network adapter | NAT — `enp0s3`, `10.0.2.4/24` |
| Firewall | UFW — deny incoming by default, outgoing allowed |
| SSH | OpenSSH 10.2p1, port 22 |

> The guides below use the example values `secure-lab`, `labadmin`, `ahmad@workstation`, and `192.168.56.10` (a static host-only address) for readability. Substitute the names and addresses of your own VM wherever they appear.

```text
 +--------------------------+          +-----------------------------------+
 |    Your workstation      |  SSH 22  |        ubuntu-server (VM)         |
 |  ahmad@workstation       |--------->|  enp0s3: 10.0.2.4/24 (NAT)        |
 |  ~/.ssh/secure_lab_ed25519|  key    |  UFW: deny in / allow out         |
 +--------------------------+          +-----------------------------------+
```

> In the included screenshots the VM uses a single NAT adapter (`10.0.2.4`). The host-only static address (`192.168.56.10`) described in the guides is optional; the same firewall and SSH steps apply either way.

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

### UFW active with default-deny incoming (`sudo ufw status verbose`)

![UFW status showing active firewall, default deny incoming and SSH allowed](screenshots/ufw-status.png)

> The rule is a plain `ALLOW IN` for `22/tcp (OpenSSH)`. The rate-limited `ufw limit 22/tcp` rule from [02 — UFW Firewall](docs/02-ufw-firewall.md) is the next step and is not yet applied in this capture.

### Listening sockets on the server (`sudo ss -tulnp`)

![ss output showing sshd listening on port 22 and only local resolver/DHCP sockets otherwise](screenshots/listening-ports.png)

### External scan from a second machine (`nmap -sV -sC -p- 10.0.2.4`)

![Nmap scan from Kali showing host up and only 22/tcp open running OpenSSH](screenshots/nmap-port-scan.png)

### SSH daemon baseline (`sudo sshd -T`) — before hardening

![sshd -T baseline showing passwordauthentication yes, permitrootlogin prohibit-password and maxauthtries 6](screenshots/sshd-baseline.png)

> This is the **starting state** captured before applying [`configs/00-security.conf`](configs/00-security.conf). It shows `passwordauthentication yes`, `permitrootlogin prohibit-password`, and `maxauthtries 6`. After deploying the drop-in (doc 04), the same command should report `passwordauthentication no`, `permitrootlogin no`, `authenticationmethods publickey`, and `maxauthtries 3`.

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

Items are ticked only once the change is applied **and** verified in the lab VM. The included screenshots cover the baseline up to UFW enabled; the remaining steps are performed with the guides in `docs/`.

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
