# 04 — SSH Hardening

## Objective

Disable password and root logins, restrict SSH to public-key authentication, and add conservative limits that reduce brute-force and session-hijack exposure — then prove the configuration works before closing the session.

## Before You Begin

- [ ] [02 — UFW](02-ufw-firewall.md) is enabled and allows `22/tcp`.
- [ ] [03 — SSH Configuration](03-ssh-configuration.md) is complete.
- [ ] `ssh secure-lab` logs in with your key **without** asking for the Linux password.
- [ ] You have **two** SSH sessions open (or hypervisor console access): one to change settings, one kept open for testing.

> **Lockout warning:** once `PasswordAuthentication no` is active, losing the private key or breaking `sshd_config` means recovering through the VM console. Never close your existing session until a new key-based login succeeds.

---

## Hardening Settings

The complete drop-in lives at [`configs/00-security.conf`](../configs/00-security.conf).

| Directive | Value | Why |
| --- | --- | --- |
| `PermitRootLogin no` | Disabled | Removes the highest-value target; admins log in as themselves and use `sudo` |
| `PasswordAuthentication no` | Disabled | Keys are not guessable, phishable, or reusable from a breach dump |
| `KbdInteractiveAuthentication no` | Disabled | Closes the PAM challenge-response fallback, which could otherwise still prompt for a password |
| `PermitEmptyPasswords no` | Disabled | Defence in depth against accounts with blank passwords |
| `PubkeyAuthentication yes` | Enabled | The only accepted authentication method |
| `AuthenticationMethods publickey` | Public key only | Explicitly forbids `password,publickey` style combinations |
| `MaxAuthTries 3` | 3 attempts | Limits per-connection guesses; failures drop the connection |
| `MaxSessions 4` | 4 per connection | Bounds multiplexed sessions per TCP connection |
| `LoginGraceTime 30` | 30 seconds | Unauthenticated connections are cut quickly |
| `ClientAliveInterval 300` / `ClientAliveCountMax 2` | 10 minutes | Disconnects idle or dead sessions after ~10 minutes |
| `X11Forwarding no` | Disabled | No X11 channel to abuse on a headless server |
| `AllowAgentForwarding no` | Disabled | Prevents using the server as a proxy to your local SSH agent |
| `AllowTcpForwarding no` | Disabled | Blocks tunnelling/pivoting through the host |
| `PermitTunnel no` | Disabled | No layer-2/3 VPN tunnelling via SSH |
| `GatewayPorts no` | Disabled | Remote port forwards are not exposed beyond the host |
| `AllowUsers labadmin` | Only `labadmin` | Any other account, including system or future users, is refused SSH |
| `LogLevel VERBOSE` | Verbose | Records key fingerprints and failed attempts for auditing |

`Port 22` is left unchanged. On Ubuntu 24.04, SSH is **socket-activated** (`ssh.socket`), so a `Port` value inside `sshd_config` does not move the listening socket — see [Optional: Changing the SSH Port](#optional-changing-the-ssh-port) for the correct procedure.

---

## Step 1 — Deploy the Drop-In

On the **server**:

```bash
sudo install -o root -g root -m 644 /path/to/configs/00-security.conf /etc/ssh/sshd_config.d/00-security.conf
```

(If you copied the file to the VM another way, just ensure it lands at `/etc/ssh/sshd_config.d/00-security.conf` owned by `root:root` with mode `644`.)

Confirm the main configuration includes the drop-in directory **before** any directive it should override, and that no other drop-in sets conflicting values earlier:

```bash
grep -n 'Include' /etc/ssh/sshd_config
ls -l /etc/ssh/sshd_config.d/
grep -rn -E 'PasswordAuthentication|PermitRootLogin|Port' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

Typical output shows `50-cloud-init.conf` possibly containing `PasswordAuthentication yes` — this is normal on cloud images; `00-security.conf` sorts **before** `50-` and wins because sshd uses the first value it reads.

> If your file is actually plain Ubuntu Server (not a cloud image) there may be no `50-cloud-init.conf`. Either way, `00-security.conf` being first in lexical order makes it authoritative.

---

## Step 2 — Validate Before Reloading

A syntax error can prevent sshd from starting. Validate first, then inspect the **effective** configuration:

```bash
sudo sshd -t && echo "Syntax OK"
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|authenticationmethods|maxauthtries|logingracetime|clientaliveinterval|clientalivecountmax|x11forwarding|allowagentforwarding|allowtcpforwarding|permittunnel|allowusers|loglevel) '
```

Expected effective values:

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
authenticationmethods publickey
maxauthtries 3
logingracetime 30
clientaliveinterval 300
clientalivecountmax 2
x11forwarding no
allowagentforwarding no
allowtcpforwarding no
permittunnel no
allowusers labadmin
loglevel VERBOSE
```

If you see `passwordauthentication yes`, another file is being read first or `sshd -T` is picking up a command-line/match block — recheck the `grep -rn` output from Step 1.

---

## Step 3 — Apply the Configuration

Reloading keeps existing sessions alive:

```bash
sudo systemctl reload ssh
sudo systemctl status ssh --no-pager
```

On socket-activated systems the service may show as `ssh.socket`/`ssh.service`; `reload` is still the correct, non-disruptive action. If reload reports failure, read the reason before doing anything else:

```bash
sudo journalctl -u ssh -n 30 --no-pager
```

---

## Step 4 — Verify From the Workstation

In your **second**, new terminal:

```bash
# 1. Key login still works
ssh secure-lab
```

If that succeeds, test that password authentication is truly refused:

```bash
# 2. Force password auth - must fail with "Permission denied (publickey)"
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password labadmin@192.168.56.10
```

```bash
# 3. Root login must be refused
ssh -o PubkeyAuthentication=no root@192.168.56.10
```

```bash
# 4. Confirm which key authenticated you
ssh -v secure-lab exit 2>&1 | grep -E 'Authenticated to|Offering public key|Server accepts key'
```

Also useful on the server while still logged in:

```bash
sudo sshd -T | grep -E '^(passwordauthentication|permitrootlogin|authenticationmethods)'
sudo journalctl -u ssh -n 20 --no-pager     # should log "Accepted publickey for labadmin"
who
last -a | head
```

Expected log line after a successful login:

```text
sshd[1234]: Accepted publickey for labadmin from 192.168.56.1 port 51234 ssh2: ED25519 SHA256:...
```

---

## Step 5 — Audit the Result

| Check | Command | Expected |
| --- | --- | --- |
| Daemon syntax | `sudo sshd -t` | No output |
| Effective settings | `sudo sshd -T` | Hardened values from Step 2 |
| Listening sockets | `ss -tlnp \| grep ssh` | Only `:22` |
| Recent logins | `last -a \| head` | Only your key-based sessions |
| Failed attempts | `sudo journalctl -u ssh \| grep -i 'failed\|invalid'` | None from your tests except the deliberate ones |
| Firewall | `sudo ufw status verbose` | `22/tcp LIMIT IN` |

Baseline to compare against: [`sshd-baseline.png`](../screenshots/sshd-baseline.png) records the unhardened settings before this guide (`passwordauthentication yes`, `permitrootlogin prohibit-password`, `maxauthtries 6`). After deploying `00-security.conf`, `sudo sshd -T` should instead show `passwordauthentication no`, `permitrootlogin no`, `authenticationmethods publickey`, and `maxauthtries 3`, and a new key-based login should succeed while password login is refused.

---

## Optional: Additional Hardening

### Fail2ban

UFW's `limit` rule already rate-limits port 22. For longer bans driven by the auth log:

```bash
sudo apt install -y fail2ban
sudo nano /etc/fail2ban/jail.local
```

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
backend  = systemd

[sshd]
enabled = true
port    = 22
```

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

### Changing the SSH Port

Moving SSH off port 22 reduces log noise but is **not** a security control on its own. On Ubuntu 24.04 the listener is owned by `ssh.socket`, so a `Port` directive in `sshd_config` is ignored while socket activation is active. Override the socket instead:

```bash
sudo systemctl edit ssh.socket
```

```ini
[Socket]
ListenStream=
ListenStream=2222
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo ufw allow 2222/tcp comment 'SSH custom port'
sudo ufw delete limit 22/tcp
```

Then update `Port 22` → `Port 2222` in `00-security.conf` (and the `Port` line in `~/.ssh/config`), run `sudo sshd -t`, and test **before** closing the current session. Afterwards, `ss -tlnp | grep ssh` should show `:2222` only.

### Automatic Security Updates

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

---

## Verification Checklist

- [ ] `00-security.conf` is in `/etc/ssh/sshd_config.d/` with mode `644`, owned by root
- [ ] `sudo sshd -t` reports no errors
- [ ] `sudo sshd -T` shows `permitrootlogin no`, `passwordauthentication no`, `authenticationmethods publickey`
- [ ] `ssh secure-lab` succeeds with the key
- [ ] Forced password auth fails with `Permission denied (publickey)`
- [ ] Root login is refused
- [ ] `journalctl -u ssh` records `Accepted publickey`
- [ ] UFW still shows the SSH rule as active

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `sshd -t` fails | Syntax error in the drop-in | Read the reported line; fix, rerun `sudo sshd -t` |
| `passwordauthentication yes` still shown | A drop-in sorted earlier sets it | `grep -rn PasswordAuthentication /etc/ssh/sshd_config*`; rename yours to `00-` prefix or remove the conflicting line |
| Key login now fails | Key not actually accepted before hardening | Use the still-open session or console; temporarily revert by removing the drop-in and reloading |
| `Permission denied (publickey)` from a new terminal | Wrong user or key not offered | Check `AllowUsers labadmin`, `ssh -vvv secure-lab` |
| Locked out completely | Drop-in error or lost key | Hypervisor console → log in locally → fix `/etc/ssh/sshd_config.d/00-security.conf` → `sudo systemctl reload ssh` |
| `reload` fails | Config could not be parsed at reload | `sudo sshd -t` for details; existing sessions stay up until daemon restarts |
| Port change has no effect | Ubuntu 24.04 `ssh.socket` still owns port 22 | Follow the `systemctl edit ssh.socket` override above; restart `ssh.socket` |
| `Accepted password` appears in logs | Drop-in not loaded or overridden | Re-run Step 1 and Step 2 checks |
