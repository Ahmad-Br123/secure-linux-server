# 02 — UFW Firewall

## Objective

Configure **UFW (Uncomplicated Firewall)** on `secure-lab` so that every inbound connection is denied unless it is explicitly allowed, while outbound traffic keeps working for updates. SSH is allowed through a rate-limited rule to slow down brute-force attempts.

> **Order matters:** enable the SSH rule *before* enabling UFW. Enabling a default-deny firewall over SSH without allowing port 22 will drop your current session and lock you out.

---

## How UFW Works

UFW is a front end for `iptables`/`nftables`. Its behaviour is defined by:

1. **Default policies** — what happens to traffic that matches no rule.
2. **Rules** — exceptions, evaluated in order for incoming traffic.

| Traffic | Default policy | Result |
| --- | --- | --- |
| Incoming | `deny` | Unsolicited connections are dropped |
| Outgoing | `allow` | The server can reach package mirrors, DNS, NTP |
| Routed | `deny` (disabled) | The VM does not forward traffic |

Established connections (such as your current SSH session) are tracked by the firewall's stateful `RELATED,ESTABLISHED` rule, so replies to outbound requests and ongoing SSH sessions continue to work.

---

## Step 1 — Install and Inspect UFW

```bash
sudo apt update
sudo apt install -y ufw
sudo ufw status verbose
# Status: inactive
```

If UFW is already active from the installer, reset it so you start from a known state (this is safe on a fresh lab VM; it closes your SSH session if you are connected remotely — use the VM console):

```bash
sudo ufw --force reset
```

---

## Step 2 — Set Default Policies

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw default deny routed
```

Verify:

```bash
sudo ufw status verbose
# Default: deny (incoming), allow (outgoing), disabled (routed)
```

---

## Step 3 — Allow SSH (Rate-Limited)

`ufw limit` allows the connection but blocks an IP address that makes **more than 6 connections within 30 seconds** — a cheap, effective brake on password guessing.

```bash
sudo ufw limit 22/tcp comment 'Rate-limit SSH'
```

If you want SSH reachable **only from the host-only management network**, scope the rule to `192.168.56.0/24` instead:

```bash
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp comment 'SSH from management LAN'
```

> For this lab we use the rate-limited rule for all sources. Restricting the source subnet is a sensible extra step once the lab works.

Optional rules commonly added to a web server (not needed for this lab, shown for reference):

```bash
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
```

---

## Step 4 — Enable UFW

```bash
sudo ufw enable
# Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
```

Confirm it survives reboots and is active:

```bash
sudo systemctl is-enabled ufw
# enabled
sudo ufw status verbose
```

Expected output:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     LIMIT IN    Anywhere
22/tcp (v6)                LIMIT IN    Anywhere (v6)
```

![UFW status screenshot](../screenshots/ufw-status.png)

> If your rule was added with a `comment`, the comment is shown at the end of the line and the `To` column may read `22/tcp # Rate-limit SSH`.

---

## Step 5 — Verify the Ruleset

```bash
# Human-readable view
sudo ufw status verbose

# Numbered view - used to delete rules
sudo ufw status numbered

# Underlying nftables ruleset
sudo nft list ruleset
```

From the **workstation**, confirm the rule actually works:

```bash
# Should still succeed (existing style of access)
ssh labadmin@192.168.56.10

# From the VM, any port with no allow rule should time out / be refused
nc -zv 192.168.56.10 8080   # run on the workstation: no route / timeout expected
```

Open a second SSH session while the first stays open. Rate limiting does not affect a small number of legitimate sessions; opening many in quick succession may briefly delay new ones.

---

## Step 6 — Logging and Maintenance

Enable low-volume logging and watch blocked traffic:

```bash
sudo ufw logging low
sudo journalctl -k -f | grep -i ufw
```

Common management commands:

| Task | Command |
| --- | --- |
| Add a rule | `sudo ufw allow 443/tcp` |
| Rate-limit a port | `sudo ufw limit 22/tcp` |
| Delete by number | `sudo ufw delete <number>` |
| Delete by specification | `sudo ufw delete allow 80/tcp` |
| Disable temporarily | `sudo ufw disable` |
| Reload after editing `/etc/ufw/*.rules` | `sudo ufw reload` |
| Reset everything | `sudo ufw --force reset` |

---

## Why These Choices?

| Setting | Reason |
| --- | --- |
| `default deny incoming` | Nothing is exposed by accident; each open port is a deliberate decision |
| `default allow outgoing` | Required for `apt`, DNS, and NTP without extra rules |
| `limit 22/tcp` | Blocks an IP after 6 connections in 30 seconds, slowing brute force |
| `default deny routed` | The VM cannot be abused as a router or pivot host |
| IPv6 rules shown automatically | `Anywhere (v6)` rules keep parity with IPv4 |

---

## Verification Checklist

- [ ] `sudo ufw status verbose` reports `Status: active`
- [ ] Default policy is `deny (incoming), allow (outgoing)`
- [ ] `22/tcp` is `LIMIT IN` (or restricted to the management subnet)
- [ ] No unexpected ports are allowed
- [ ] `systemctl is-enabled ufw` returns `enabled`
- [ ] A new SSH session still succeeds
- [ ] Logging is on

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| SSH session freezes right after `ufw enable` | Port 22 rule not added before enabling | Log in from the VM console: `sudo ufw allow 22/tcp` then `sudo ufw reload` |
| `ERROR: Couldn't load 'ufw'` | Another firewall manager (e.g. firewalld) is present | Stop/disable it before using UFW |
| Rule doesn't appear to work | Wrong port/protocol or a rule earlier in the chain allows it | Check `sudo ufw status numbered` and `sudo nft list ruleset` |
| Can't delete a rule | Numbers shifted after a previous delete | Re-run `sudo ufw status numbered` before each deletion |
| `ufw enable` warns about disrupting SSH | Normal prompt | Safe as long as the SSH rule already exists |
| Locked out of SSH | Firewall or later SSH changes | Use the hypervisor console; UFW can be disabled there |
