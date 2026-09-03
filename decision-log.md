# Decision Log

A running record of architecture decisions. New decisions go at the top. Each entry is short and stands on its own.

Format:

```
## YYYY-MM-DD: Short title     
**Decision:** what was chosen.     
**Why:** the reasoning.     
**Risk accepted:** what this costs or exposes.     
**Status:** decided / implemented / revisited / superseded.
```

## 2026-08-31: Lock Down IPSet

**Decision:** Set Kali LAN ip and Kali Tailscale IP to the only ones on the allowed list for system hardening **Why:** Protects from lateral movement to the server if anyone gets on the LAN after the NAT has been removed for the bridge in phase 2 **Risk accepted:** Only one computer is able to get access currently, if it's locked out I will have to connect a monitor to the server to configure

**Status:** Implemented

## 2026-08-31: Tailscale for remote access

**Decision:** Use Tailscale for remote access to the host instead of forwarding ports through the gateway. **Why:** Connections are established outbound from both ends via NAT hole punching, so nothing ever listens for inbound strangers. This allows remote access without widening the attack surface **Risk accepted:** Dependence on Tailscale's coordination server for new connections.

**Status:** Implemented

## 2026-08-30: Host firewall default-drop with explicit management allows

**Decision:** Datacenter level firewall rules allowing only the LAN subnet to the web UI and SSH ports, input policy set to DROP. **Why:** Default deny is the most secure posture. Only explicitly needed management paths are opened. **Risk accepted:** Proxmox auto allows some internal management ports via a built in source set that is currently empty. Those ports allow any source, and are only currently shielded by the gateway's NAT. 

**Status:** Implemented

**Follow-up TODO (blocks Phase 2 cutover):** Populate the management source set with trusted hosts *before* removing NAT via gateway bridge mode. Removing NAT makes the firewall rules the first line of defense

## 2026-08-30: Repurposed HP EliteDesk over the originally planned Dell

**Decision:** Build on a used HP EliteDesk 800 G3 Mini instead of the Dell OptiPlex in the original plan. **Why:** Cheaper sourcing a used HP EliteDesk, still meets the low power, cost, and quiet operation. **Risk accepted:** Single onboard NIC this constraint shapes the network design (see NIC decision below)

**Status:** Implemented

## 2026-08-30: SSH key only authentication, all password paths closed

**Decision:** Public key authentication only. Password login disabled entirely. **Why:** Prevents shared secret to be stolen and eliminates the risk of brute force login attempts. Private key is kept secure on the main workstation. **Risk accepted:** Loss of the admin key locks out remote SSH access (console access remains) **Troubleshooting:** Disabling the direct password authentication did not block password logins a second interactive auth path still accepted passwords. Both paths had to be closed, then verified with a forced password login attempt. 

**Status:** Implemented and verified

## 2026-08-25: Router/firewall as a VM on the host (not a separate box)

**Decision:** Run OPNsense as a VM on the Proxmox host rather than on dedicated hardware. **Why:** meets budget constraints with minimal risk. **Risk accepted:** Single point of failure, if the host is down then the network is down. Minimal security risk because DHCP will also be down.

 **Status:** Planned (Phase 2)

## 2026-08-25: VLAN trunk via managed switch over a USB NIC

**Decision:** Give OPNsense its second interface via a VLAN trunk on a managed switch, not a USB-to-Ethernet adapter. **Why:** USB NICs are widely reported as unreliable for a WAN role on the relevant OS. The host has only one physical NIC, so a trunk and two VLANs is the sound path. **Risk accepted:** Requires purchasing a managed switch. 

**Status:** Planned (Phase 2)

## 2026-08-25: Vulnerable lab targets deferred until segmentation exists

**Decision:** Do not deploy intentionally vulnerable software until VLAN segmentation is in place. **Why:** On a flat LAN, IoT and other devices can reach the host's management ports. Segmentation must exist first or the lab exposes the whole network. **Risk accepted:** The cybersecurity labs wait until the OPNsense is set up confirmed working. 

**Status:** Planned (Phase 2 prerequisite)

## 2026-08-25: Bridge the gateway before running network-wide DNS filtering with PI-hole

**Decision:** Put the residential gateway into bridge mode (eliminating double-NAT) before relying on Pi-hole as the network's DNS. **Why:** Bridging gives DHCP control, which is needed to hand out the DNS server cleanly network-wide. **Risk accepted:** Bridging disables the gateway's built-in Wi-Fi and firewall. A separate Wi-Fi access point is required and a managed switch is required for the VLAN. **Status:** Planned (Phase 2)

