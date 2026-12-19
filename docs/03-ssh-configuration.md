# 03 — SSH Configuration

## Objective

Replace password-based SSH logins with an **ed25519 key pair**, install the public key on the server, and create a workstation-side `~/.ssh/config` host alias. At the end of this document both key and password logins work; password login is switched off in [04-ssh-hardening.md](04-ssh-hardening.md).

## How SSH Key Authentication Works

```text
Workstation                                   secure-lab
-----------                                   ----------
~/.ssh/secure_lab_ed25519   (private)  --->   challenge signed with private key
~/.ssh/secure_lab_ed25519.pub (public)        ~/.ssh/authorized_keys
```

1. The private key stays on the workstation and is protected by a passphrase and file permissions (`600`).
2. The public key is copied to `~/.ssh/authorized_keys` on the server.
3. On login, the server issues a challenge; the client signs it with the private key; the server verifies the signature with the stored public key.

> Commands in this document are run on the **workstation** unless marked otherwise. On Windows, use PowerShell, Git Bash, or WSL — the OpenSSH client is built into Windows 10/11.

---

## Step 1 — Generate the Key Pair

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "ahmad@workstation secure-lab" -f ~/.ssh/secure_lab_ed25519
```

- **Passphrase:** set one. It encrypts the private key at rest, so a stolen laptop does not hand over server access. (You can cache it with `ssh-agent`.)
- `-t ed25519` gives a modern, compact, fast key — preferred over RSA for new deployments.
- `-f` gives the key a descriptive name so it is not confused with other keys.

Check the files:

```bash
ls -l ~/.ssh/secure_lab_ed25519*
# -rw-------  ... secure_lab_ed25519        <- private, must stay 600
# -rw-r--r--  ... secure_lab_ed25519.pub    <- public, safe to share
```

---

## Step 2 — Copy the Public Key to the Server

### Option A — `ssh-copy-id` (Linux, macOS, Git Bash, WSL)

```bash
ssh-copy-id -i ~/.ssh/secure_lab_ed25519.pub labadmin@192.168.56.10
```

You will be asked for the `labadmin` password **once**. The command creates `~/.ssh` with mode `700` and appends the key to `~/.ssh/authorized_keys`.

### Option B — Manual copy (PowerShell or no `ssh-copy-id`)

```bash
type $env:USERPROFILE\.ssh\secure_lab_ed25519.pub | ssh labadmin@192.168.56.10 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Or, on Linux/macOS:

```bash
cat ~/.ssh/secure_lab_ed25519.pub | ssh labadmin@192.168.56.10 \
  'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'
```

Verify on the **server**:

```bash
ls -ld ~/.ssh ~/.ssh/authorized_keys
wc -l ~/.ssh/authorized_keys
```

Expected: `~/.ssh` is `drwx------` and `authorized_keys` is `-rw-------` with one line.

> Never paste a private key into a chat, repository, or ticket. Only the `.pub` file leaves the workstation.

---

## Step 3 — Test Key-Based Login

```bash
ssh -i ~/.ssh/secure_lab_ed25519 labadmin@192.168.56.10
```

If the key is protected by a passphrase, you will be prompted for that passphrase (not the Linux password). Once logged in:

```bash
whoami      # labadmin
hostname    # secure-lab
```

---

## Step 4 — Create a Workstation SSH Alias

Typing the IP and key path each time is error-prone. Define a host entry in `~/.ssh/config`:

```bash
nano ~/.ssh/config
```

```sshconfig
Host secure-lab
    HostName 192.168.56.10
    User labadmin
    Port 22
    IdentityFile ~/.ssh/secure_lab_ed25519
    IdentitiesOnly yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

| Directive | Purpose |
| --- | --- |
| `HostName` | The VM's static host-only address |
| `User` | Login user on the server |
| `IdentityFile` | The private key to present |
| `IdentitiesOnly yes` | Offer only this key, avoiding "Too many authentication failures" from other loaded keys |
| `ServerAliveInterval 60` | Send a keep-alive every 60 seconds |
| `ServerAliveCountMax 3` | Drop a dead session after 3 missed keep-alives |

Lock down permissions and test:

```bash
chmod 600 ~/.ssh/config
ssh secure-lab
```

On first connection, verify the host key fingerprint matches the server before accepting.

To avoid typing the key passphrase repeatedly, load the key into a local agent:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/secure_lab_ed25519
```

(Windows: `Set-Service ssh-agent -StartupType Automatic; Start-Service ssh-agent; ssh-add $env:USERPROFILE\.ssh\secure_lab_ed25519`.)

---

## Step 5 — Server Side: Ensure Key Auth Is Enabled

On the **server**, confirm the current effective settings:

```bash
sudo sshd -T | grep -E '^(port|pubkeyauthentication|passwordauthentication|permitrootlogin|authorizedkeysfile|include)'
```

You should see at least:

```text
port 22
pubkeyauthentication yes
authorizedkeysfile .ssh/authorized_keys .ssh/authorized_keys2
```

Ubuntu 24.04 loads `/etc/ssh/sshd_config.d/*.conf` at the top of `/etc/ssh/sshd_config` via an `Include` line. **For sshd, the first value found for a keyword wins**, so drop-in files earlier in lexical order override later ones. Keep your changes in `/etc/ssh/sshd_config.d/00-security.conf` (created in doc 04) rather than editing the main file.

If you want to pre-stage only the key-related lines now, create the drop-in with those lines; the complete hardened version is in [`configs/00-security.conf`](../configs/00-security.conf).

---

## Verification Checklist

- [ ] `~/.ssh/secure_lab_ed25519` and `.pub` exist on the workstation
- [ ] Private key permissions are `600`
- [ ] Public key is present in `~/.ssh/authorized_keys` on the server (exactly one line, `600`)
- [ ] `ssh -i ~/.ssh/secure_lab_ed25519 labadmin@192.168.56.10` logs in without the Linux password
- [ ] `ssh secure-lab` works using the alias
- [ ] `Host key fingerprint` was verified on first connection

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Still prompted for the Linux password | Key not accepted | Check `~/.ssh/authorized_keys` contents; run `ssh -vvv secure-lab` and look for `Offering public key` / `Server accepts key` |
| `Permissions 0644 for '...' are too open` | Private key readable by others | `chmod 600 ~/.ssh/secure_lab_ed25519` |
| `Permission denied (publickey)` | Wrong key offered or wrong user | Use `ssh -i <key> -o IdentitiesOnly=yes labadmin@192.168.56.10` |
| `Too many authentication failures` | Agent is offering every loaded key | Add `IdentitiesOnly yes` to the host block |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | VM was rebuilt and has a new host key | Remove the old entry: `ssh-keygen -R 192.168.56.10` |
| `ssh-copy-id` not found (Windows) | PowerShell lacks the script | Use the manual `type ... | ssh ...` command above |
| `authorized_keys` rejected | Home directory or `.ssh` too permissive | `chmod 750 ~` (or tighter), `chmod 700 ~/.ssh`, `chmod 600 ~/.ssh/authorized_keys` |
