# 01 — Lab Setup

## Objective

Build an isolated Ubuntu Server LTS (24.04 or 26.04) virtual machine, give it a predictable IP address on a host-only network, and verify connectivity from both the VM and the workstation. Everything that follows (firewall, SSH) depends on a stable, reachable address.

## Prerequisites

| Item | Notes |
| --- | --- |
| Hypervisor | VirtualBox 7.x (VMware Workstation/Fusion or UTM work similarly) |
| ISO | Ubuntu Server LTS from [ubuntu.com/download/server](https://ubuntu.com/download/server) |
| Host resources | 2 vCPUs, 2 GB RAM, 25 GB disk, ~2.5 GB free for the ISO |
| Workstation | Linux, macOS, or Windows with an OpenSSH client |

Verify the ISO checksum before installing:

```bash
sha256sum ubuntu-26.04.1-live-server-amd64.iso   # use the version you downloaded
# compare with the SHA256SUMS published on the download page
```

---

## Step 1 — Create the Virtual Machine

1. **New VM** → Type `Linux`, Version `Ubuntu (64-bit)`.
2. **Memory:** `2048 MB`, **Processors:** `2`.
3. **Disk:** create a VDI of `25 GB`, dynamically allocated.
4. **Settings → Network:**
   - **Adapter 1:** attached to `NAT` (internet access through the host).
   - **Adapter 2:** attached to `Host-only Adapter` (e.g. `vboxnet0`).

> If no host-only network exists, create one in VirtualBox: **Tools → Network → Host-only Networks → Create**. The default network is `192.168.56.0/24` with gateway `192.168.56.1`.

5. **Settings → System → Processor:** enable PAE/NX if shown. Leave EFI disabled for simplicity.
6. Mount the Ubuntu Server ISO and start the VM.

---

## Step 2 — Install Ubuntu Server

Use the guided installer with these choices:

- **Language / keyboard:** your preference.
- **Type of install:** `Ubuntu Server` (minimized is fine).
- **Network:** leave DHCP enabled for now; static addressing is configured in Step 4.
- **Storage:** `Use an entire disk`, no LVM needed for a lab, confirm the partition layout.
- **Profile:**
  - Name: `Lab Admin`
  - Server name: `secure-lab`
  - Username: `labadmin`
  - Password: a strong, unique password
- **SSH setup:** check **Install OpenSSH server**.
- **Featured server snaps:** select none.

When the installer finishes, choose **Reboot Now** and remove the ISO.

---

## Step 3 — Identify the Network Interfaces

Log in at the VM console and inspect the interfaces:

```bash
ip -br addr
```

Expected output (names may differ, e.g. `ens33`/`ens37` on VMware):

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.2.15/24
enp0s8           UP             192.168.56.101/24
```

- `enp0s3` — NAT adapter, currently `10.0.2.15/24` via DHCP.
- `enp0s8` — host-only adapter, currently some DHCP lease in `192.168.56.0/24`.

Find the default route and DNS resolver:

```bash
ip route
resolvectl status | grep -E 'Current DNS|DNS Servers'
```

---

## Step 4 — Configure a Static IP with Netplan

Ubuntu 24.04 stores network configuration in `/etc/netplan/`. List the existing files:

```bash
ls -l /etc/netplan/
# 50-cloud-init.yaml  (or 00-installer-config.yaml)
```

Create a dedicated file for the host-only adapter. Netplan merges files in lexical order, and a file named `60-` is processed after `50-cloud-init.yaml`.

```bash
sudo nano /etc/netplan/60-host-only.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.56.10/24
      optional: true
```

> `optional: true` stops `systemd-networkd-wait-online` from delaying boot if the host-only adapter is absent (for example on a laptop without the network up).
>
> Replace `enp0s8` with your adapter name and, if your host-only network uses a different subnet, replace `192.168.56.10/24`.

Netplan ignores world-readable permissions and refuses to run if the file is too permissive. Apply safely:

```bash
sudo chmod 600 /etc/netplan/60-host-only.yaml
sudo netplan try
```

`netplan try` applies the change and waits 120 seconds for confirmation. From the workstation, test reachability; if it works press **Enter** to keep the configuration, otherwise wait for the automatic rollback.

```bash
sudo netplan apply
ip -br addr show enp0s8
# enp0s8           UP             192.168.56.10/24
```

Optionally add a hostname for convenience in `/etc/hosts` on the workstation:

```text
192.168.56.10   secure-lab
```

---

## Step 5 — Update the System

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y ufw openssh-server
sudo reboot
```

After the reboot, confirm the static address persisted:

```bash
hostname -I
# 192.168.56.10 10.0.2.15
```

---

## Step 6 — Verify Connectivity

From **inside the VM**:

```bash
# Host-only gateway (your hypervisor's virtual NIC)
ping -c 3 192.168.56.1

# Internet and DNS through the NAT adapter
ping -c 3 ubuntu.com
curl -sI https://ubuntu.com | head -n 1

# Local SSH daemon is listening
ss -tlnp | grep sshd
```

From the **workstation**:

```bash
ping -c 4 192.168.56.10
ssh labadmin@192.168.56.10
```

Expected: the ping replies with `0% packet loss`, and the first SSH login prompts for the `labadmin` password and shows the Ubuntu MOTD. At this stage password login is intentional — it will be replaced by key-only authentication in docs 03 and 04.

![ss output on ubuntu-server showing sshd listening on port 22](../screenshots/listening-ports.png)

An external scan from a second machine confirms only port 22 is reachable:

![Nmap scan showing only 22/tcp open on 10.0.2.4](../screenshots/nmap-port-scan.png)

---

## Verification Checklist

- [ ] VM boots to the `secure-lab` login prompt
- [ ] `enp0s3` has a NAT address and provides internet access
- [ ] `enp0s8` holds `192.168.56.10/24` after a reboot
- [ ] DNS resolution works (`ping ubuntu.com` resolves)
- [ ] Workstation can ping `192.168.56.10`
- [ ] OpenSSH server is installed and listening on port 22
- [ ] System packages are fully updated

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `enp0s8` missing after boot | Host-only network not created or attached | Check hypervisor network settings; create `vboxnet0` |
| `netplan try` reverts | YAML error or interface name mismatch | Run `sudo netplan --debug apply`; check indentation and interface name |
| `Permissions ... are too open` | Netplan file readable by others | `sudo chmod 600 /etc/netplan/60-host-only.yaml` |
| Can ping IP but not `ubuntu.com` | DNS problem on NAT adapter | Check `/etc/resolv.conf` and `resolvectl status` |
| Workstation cannot reach VM | Host-only adapter IP mismatch or host firewall | Compare workstation host-only NIC with `192.168.56.0/24` |
| SSH connection refused | OpenSSH server not installed | `sudo apt install openssh-server && sudo systemctl enable --now ssh` |
| Static IP lost after reboot | File not applied or overridden later | Use a `60-` prefix; check `ls /etc/netplan/` and `sudo netplan get` |
