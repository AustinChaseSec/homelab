# Phase 1 — Proxmox Foundation

> **Status:** In progress (install, hardening, firewall done; remote access pending)
> **Depends on:** nothing — this is the base everything else sits on.

## Goal

Get Proxmox VE installed and hardened on the mini PC, so that later phases have a
stable, reasonably secure hypervisor to build LXC containers and VMs on. See the
[decision log](../decision-log.md) for hardware and hardening decisions.

## What was done

### BIOS preparation
Enabled the two virtualization features the build needs:
- **VT-x** (CPU virtualization) — required for any VM/LXC to run at hardware speed.
- **VT-d** (IOMMU / directed I/O) — not needed today, enabled ahead of time for a
  possible future where a physical device is assigned directly to one VM.

Boot drive set to NVMe; onboard NIC left enabled. Secure Boot was left on — Proxmox 9
booted fine with it enabled.

### Install
Installed Proxmox VE 9.x from USB. Chose the ext4 filesystem, the NVMe target disk,
and set the hostname and management interface. Set a static IP for the host.

**Lesson — discover the real network before assigning a static IP.** Rather than
assume a subnet, I checked the actual gateway and subnet already in use from another
machine already on the LAN (`ip r`). A device only talks directly to hosts *inside*
its own subnet; anything else goes to the default gateway. Guessing the wrong subnet
would have left the host booted but islanded — no gateway reachable, no internet, no
web UI. Matching reality avoided that.

### Repository swap (enterprise → no-subscription)
A fresh Proxmox install points at the enterprise package repo, which requires a paid
subscription key. With no key, `apt update` hits that repo, gets a 401, and **aborts
the entire update run** — you can't pull *any* updates until it's dealt with.

Fix: disabled the enterprise (and Ceph) sources and added the no-subscription source,
leaving the base Debian sources alone.
- The no-subscription repo is free and gets packages *sooner* — perfectly stable for
  a homelab; it's the faster-moving tier, not a cut-rate one.
- The base Debian sources supply the underlying OS (Proxmox 9 is built on Debian 13);
  they need no key and must stay enabled for OS-level security patches.
- Proxmox 9 uses the newer multi-line source format, which I worked with directly.

Then ran a full upgrade successfully.

### SSH hardening (key-only auth)
Generated an ed25519 keypair on the admin workstation, copied the public half to the
host, and configured the host for public-key-only login.

**Key lesson — "turn off passwords" is not a single switch.** Disabling the direct
password method alone did *not* stop password logins: a second interactive auth path
(backed by the system's login modules) was still prompting for and accepting the
system password. Both the direct password method **and** the interactive/challenge
method had to be disabled. See [Verification](#verification) for how this was proven.

### Host firewall
Set the host firewall to default-**drop** on input, with explicit rules allowing only
the LAN subnet to reach the web UI and SSH ports.

**Lesson — a built-in management allow-set is currently empty.** Proxmox auto-allows
several internal management ports via a built-in source set. That set is currently
empty, which means those ports allow *any* source — they're shielded today only by
the gateway's NAT, not by an actual firewall rule. This is fine now but becomes a
real exposure the moment NAT is removed (gateway bridge mode, Phase 2). Flagged as a
prerequisite TODO for that cutover.

### Config backup
Archived the key config directories and copied the archive off the host to a second
machine.

## Key concepts

- **VT-x vs VT-d:** the first virtualizes the CPU (needed now); the second governs
  assigning physical devices to VMs and guarding their memory access (future use).
- **Subnetting / default gateway:** a host talks directly only within its own subnet;
  everything else routes via the gateway. Wrong subnet = silently islanded host.
- **Repo tiers:** the free tier is the *faster-moving* one, not the inferior one; the
  paid tier buys slower, more-vetted releases plus support.
- **SSH auth surface:** multiple independent code paths can accept a typed secret;
  closing one doesn't close the others. Always verify by attempting the login you
  think you blocked.
- **Default-deny firewalling:** allow only what's needed; and know what your rules
  *don't* cover (the empty management set relying on NAT).

## Verification

- **Firewall:** a closed port refused connections while the web UI and SSH ports
  accepted them — confirming the default-drop policy plus explicit allows behaved
  as intended.
- **SSH:** attempted a login *forcing* the password method. Result: permission denied.
  This proved the password paths were actually closed rather than assumed closed.
- **Filesystem after a hard power-off:** logs confirmed a clean journal recovery.

## Incidents / rollback notes

- **ARP-failed to gateway after relocating the box.** The static config was correct;
  the failure was transient stale ARP state. Cleared by a cold reboot. (Distinct from
  a wrong-subnet misconfiguration, which would *not* self-clear.)
- **One slow-shutdown hang** requiring a hard power-off. Next boot recovered the
  filesystem journal cleanly; no data issue.
- **Vendor firmware warnings in logs** on the repurposed enterprise box — confirmed
  cosmetic and harmless.

## Follow-up TODOs

- **Remote access:** install Tailscale on the host, join the mesh, verify the web UI
  loads over the tailnet from the admin workstation. *(Pending LAN access.)*
- **Tailscale ACLs:** restrict which devices may reach the web UI over the mesh.
- **Management source set:** populate with trusted hosts **before** the Phase 2
  gateway-bridge cutover removes NAT.
- **Mail alerts:** the host can't relay mail directly from a residential IP; an
  outbound relay is needed for notification email.
