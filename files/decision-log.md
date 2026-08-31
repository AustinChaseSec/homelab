# Decision Log

A running record of architecture decisions: what was decided, when, why, and what
trade-off was accepted. New decisions go at the top. Each entry is short and stands
on its own.

Format:

```
## YYYY-MM-DD — Short title
**Decision:** what was chosen.
**Why:** the reasoning.
**Trade-off / risk accepted:** what this costs or exposes.
**Status:** decided / implemented / revisited / superseded.
```

---

## 2026-08-31 — Tailscale for remote access
**Decision:** Use Tailscale (WireGuard mesh) for remote access to the host instead
of forwarding ports through the gateway.
**Why:** Connections are established outbound from both ends via NAT hole-punching,
so nothing ever listens for inbound strangers. Remote access without widening the
attack surface. Free personal tier is sufficient for a single-user lab.
**Trade-off / risk accepted:** Dependence on Tailscale's coordination server (a
control-plane single point of failure for *new* connections). Self-hosting the
control plane (Headscale) is a possible future project if full independence is wanted.
**Status:** Implemented on the admin workstation; host side pending LAN access.
**Follow-up TODO:** Tailscale ACLs to restrict which devices may reach the host's
web UI — the mesh equivalent of the firewall management IPset.

## 2026-08-30 — Host firewall: default-drop with explicit management allows
**Decision:** Datacenter-level firewall rules allowing only the LAN subnet to the
web UI and SSH ports; input policy set to DROP.
**Why:** Default-deny is the correct posture; only explicitly needed management
paths are opened.
**Trade-off / risk accepted:** Proxmox auto-allows certain internal management
ports via a built-in source set that is currently **empty** — meaning those ports
allow any source, and are only shielded today by the gateway's NAT, not by a rule.
**Status:** Implemented.
**Follow-up TODO (blocks Phase 2 cutover):** Populate the management source set with
trusted hosts *before* removing NAT via gateway bridge mode. Removing NAT makes the
firewall rules load-bearing for the first time.

## 2026-08-30 — Repurposed HP EliteDesk over the originally planned Dell
**Decision:** Build on a used HP EliteDesk 800 G3 Mini instead of the Dell OptiPlex
in the original plan.
**Why:** Cheaper sourcing through used-enterprise channels; meets the low-power,
low-cost goals.
**Trade-off / risk accepted:** Single onboard NIC — this constraint shapes the
entire network design (see NIC decision below). Some cosmetic vendor firmware
warnings in logs, confirmed harmless.
**Status:** Implemented.

## 2026-08-30 — SSH: key-only authentication, all password paths closed
**Decision:** Public-key auth only; disable password login entirely.
**Why:** No shared secret to steal or brute-force; the private key never leaves the
admin workstation.
**Trade-off / risk accepted:** Loss of the admin key locks out remote SSH access
(console access remains). Key management becomes a responsibility.
**Key lesson:** Disabling the direct password method alone did **not** block
password logins — a second interactive auth path (backed by the system's login
modules) still accepted passwords. Both the direct and the interactive/challenge
paths had to be closed, then verified with a forced-password login attempt.
**Status:** Implemented and verified.

## 2026-08-25 — Router/firewall as a VM on the host (not a separate box)
**Decision:** Run OPNsense as a VM on the Proxmox host rather than on dedicated
hardware.
**Why:** Cost and power; avoids a second always-on machine.
**Trade-off / risk accepted:** Single point of failure — if the host is down, the
network is down. Accepted for a homelab.
**Status:** Planned (Phase 2).

## 2026-08-25 — VLAN trunk via managed switch over a USB NIC
**Decision:** Give OPNsense its second interface via a VLAN trunk on a managed
switch, not a USB-to-Ethernet adapter.
**Why:** USB NICs are widely reported as unreliable for a WAN role on the relevant
OS. The host has only one physical NIC, so a trunk + VLANs is the sound path.
**Trade-off / risk accepted:** Requires purchasing a managed switch.
**Status:** Planned (Phase 2).

## 2026-08-25 — Vulnerable lab targets deferred until segmentation exists
**Decision:** Do not deploy intentionally vulnerable software until VLAN
segmentation is in place.
**Why:** On a flat LAN, IoT and other devices can reach the host's management
ports. Segmentation must exist first, or "hardening" is meaningless and the lab
is a genuine risk.
**Trade-off / risk accepted:** The cybersecurity lab waits on Phase 2.
**Status:** Planned (Phase 2 prerequisite).

## 2026-08-25 — Bridge the gateway before running network-wide DNS filtering
**Decision:** Put the residential gateway into bridge mode (eliminating double-NAT)
before relying on Pi-hole as the network's DNS.
**Why:** Bridging gives real DHCP/firewall/VLAN control, which is needed to hand
out the DNS server cleanly network-wide.
**Trade-off / risk accepted:** Bridging **permanently and immediately disables the
gateway's built-in Wi-Fi.** A separate Wi-Fi access point is required *before*
cutover — easy to overlook, and a hard blocker if missed.
**Status:** Planned (Phase 2).

---

<!--
Add new decisions above this line. Keep entries short. When a decision is reversed,
don't delete it — add a new entry marking the old one superseded, and note why.
The history of *changed* decisions is as valuable as the decisions themselves.
-->
