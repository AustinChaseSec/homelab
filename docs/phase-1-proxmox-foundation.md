# Phase 1: Proxmox Foundation

> **Status:** Completed

## Goal

Get Proxmox VE installed and hardened on the mini PC. This is the foundation on which the LXC containers and VMs are built on.

## What was done

### BIOS preparation

Enabled the two virtualization features the build needs:

- **VT-x** (CPU virtualization) required for any VM/LXC to run at hardware speed.

- **VT-d** (IOMMU / directed I/O) enables assigning a physical device directly to one VM (PCI passthrough). Not required for the current build but enabled proactively in case it's needed later.


Boot drive set to NVMe; onboard NIC left enabled. Secure Boot was left on. Proxmox 9 booted fine with it enabled.

### Install

Installed Proxmox VE 9 from USB. Chose the ext4 file system, the NVMe target disk, and set the host name and management interface. Set a static IP for the host. I checked the gateway and subnet already in use from another machine already on the LAN (`ip r`)

### Repository swap

A fresh Proxmox install points at the enterprise package repo, which requires a paid subscription key. With no key, `apt update` directs to that repo, gets a 401, and aborts all updates on other repos. To fix this the enterprise package repo was removed and replaced with the no subscription source leaving only the standard Debian repo untouched. The no subscription repo is similar to the enterprise repo except it gets updates sooner with less testing, this is fine for a home lab but for an enterprise server would deserve consideration. Once the changes were made the update was performed successfully.

### SSH hardening (key-only authentication)

Generated an ed25519 keypair on the admin workstation, copied the public half to the host, and configured the host for public-key-only login.

**Lesson: multiple pathways to password login** Disabling the direct password method alone still allowed for password logins, a second interactive auth path (backed by the system's login modules) was still prompting for and accepting the system password. Both the direct password method and the interactive/challenge method had to be disabled.

### Host firewall

Set the host firewall to default-drop on input, only adding rules allowing only the LAN subnet to reach the web UI and SSH ports. Kept an active session open and a monitor on the server while applying the changes, only going headless once remote access was confirmed working.

**Lesson: a built in management allow-set is currently empty.** Proxmox auto-allows some internal management ports with a default source set. That set is empty by default, which means those ports allow any source, they are shielded currently by the gateway's NAT. This is acceptable for now but becomes a risk in phase 2 when the NAT is removed for putting the gateway into bridge mode.

### Config backup

Archived the key config directories and copied the archive off the host to a second machine.

### Tailscale on host

Installed Tailscale on the PVE and an admin device to be able to access remotely and securely before disabling the NAT and setting up OPNsense.

**Lesson: Installing Tailscale overrides host DNS.** Tailscale changed the host’s DNS resolver to MagicDNS, which silently broke name resolution in containers that inherit the host’s DNS (the Jellyfin container). **Fix:** set the container's nameserver explicitly so it no longer inherits the host resolver (`pct set <CTID> --nameserver <GATEWAY_IP>`).

### Management host set

Populated the management IPset with the admin workstation's LAN and tailnet addresses only. Proxmox auto-allows its internal management ports to whatever is in this set, so filling it closes the "any source" gap described above instead of relying on gateway NAT.

## Key concepts

- **VT-x vs VT-d:** the first virtualizes the CPU and the second governs assigning physical devices to VMs and guarding their memory access.

- **Subnetting:** a host talks directly only within its own subnet and everything else routes through the gateway.

- **Repo tiers:** the free tier is the faster one, the paid tier is slower but better vetted releases along with support.

- **SSH authentication surface:** multiple independent code paths can accept a typed secret so closing one didn’t close the others. Always verify by attempting the login to confirm it’s blocked

- **Default-deny firewalling:** allow only what's needed and know what your rules *don't* cover (the empty management set relying on NAT).

## Verification

- **Firewall:** a closed port refused connections while the web UI and SSH ports accepted them — confirming the default-drop policy plus explicit allows behaved as intended.

- **SSH:** attempted a login *forcing* the password method. Result: permission denied. This proved the password paths were actually closed rather than assumed closed.

- **Filesystem after a hard power-off:** logs confirmed a clean journal recovery.

## Incidents / rollback notes

- **ARP-failed to gateway after relocating the box.** The static config was correct; the failure was transient stale ARP state. Cleared by a cold reboot.

- **One slow-shutdown hang** requiring a hard power-off. Next boot recovered the filesystem journal cleanly with no data issue.

- **Vendor firmware warnings in logs** on the repurposed enterprise box, confirmed cosmetic and harmless.

## Follow-ups / remaining

Phase 1 core objectives are complete. Remaining items are additional hardening:

| Item | Status |
| - | - |
| Management IPset populated (closes the empty allow-set gap) | Done (2026-08-31) |
| **Tailscale ACLs:** restrict which tailnet devices may reach the web UI / SSH | Open |
| **Mail alerts:** residential IPs can't send mail directly, so an outbound SMTP relay is needed for Proxmox notifications | Open |
| **ICMP policy:** decide whether the host answers ping from the LAN / mesh | Open |

Related hardening notes with before/after evidence: [SSH key-only auth](../hardening/ssh-key-only-auth.md), [host firewall default-deny](../hardening/host-firewall-default-deny.md).
