# Phase 2: OPNsense Firewall + Network Segmentation

> **Status:** Implemented 2026-11-09 (revised scope: gateway left in router mode, no bridge; 3 of 5 VLAN zones live)

## Goal

Put the project network behind a firewall I control and split it into trust zones, so that later phases (IoT, the deliberately vulnerable security lab) can't reach management or personal devices.

## Change of plan: no bridge mode

The original design bridged the residential gateway so OPNsense would route the whole household. I wrote a two-tier [rollback plan](phase-2-rollback-plan.md) for that cutover, including the known XB7 bridge-mode issues.

Partway through, I stopped short of the full bridge cutover. Running split NAT, with the Xfinity router still handling personal devices and OPNsense handling the project network behind it, already met everything the lab needs. Bridging would have added household-wide risk for no lab benefit.

- Household devices keep using the gateway's Wi-Fi exactly as before, so they don't depend on the homelab being up.
- Project devices join the project AP and get every OPNsense control (segmentation, firewall rules, DNS).
- The tradeoff is double NAT on the project side, and household devices get no protection or logging from OPNsense.

Full reasoning is in the [decision log](../decision-log.md).

## What was done

### Physical layout

Everything plugs into the managed switch: the Xfinity router, the Proxmox host, and the project Wi-Fi AP. Because the host has a single NIC, the switch carries both OPNsense's WAN (the uplink from the Xfinity router) and the project VLANs to the host over that one link. OPNsense then routes and filters between them.

### OPNsense VM

OPNsense runs as a VM on the Proxmox host and acts as router, firewall, and DNS resolver for the project network. It also manages the project AP. The Xfinity Wi-Fi is outside its control.

### VLAN trust zones

Five zones are defined in the [VLAN plan](VLAN.md). Three are live:

| Zone | VLAN | Live? | What's in it |
| - | - | - | - |
| Highest trust (management) | 10 | Yes | Proxmox and OPNsense management |
| Servers | 20 | Yes | Jellyfin, plus the Fire TV as its local client |
| Trusted | 30 | Yes | Laptop and PC, via the project AP |
| Not trusted (IoT) | 40 | Defined, empty | |
| Insecure (lab) | 50 | Defined, empty | |

### Project Wi-Fi

Project Wi-Fi is managed by OPNsense and serves two zones: **trusted** (my laptop and PC) and **servers** (the Fire TV, so it can stream from Jellyfin locally without crossing zones). Every other personal device stays on the Xfinity Wi-Fi.

### Firewall rules

Inbound traffic is denied by default. Inter-zone traffic follows the policy matrix in the [VLAN plan](VLAN.md), where anything not marked "Yes" is blocked. Verification of each rule is pending (see below).

### DNS

OPNsense's resolver handles DNS for the project network. Enabling DNS blocklists there is the next step, in place of a separate Pi-hole (see [decision log](../decision-log.md)).

## Key concepts

- **Router-on-a-stick:** one physical link carrying several VLANs, with the router (OPNsense) doing the inter-VLAN routing and filtering. It's how a single-NIC host can still run a segmented network.
- **Trust zones:** group devices by how much they can be trusted and how often they're patched, then default-deny between groups.
- **Split / double NAT:** the project network is NAT'd by OPNsense and again by the Xfinity router. That's harmless for outbound traffic but matters for anything inbound, which is one more reason remote access stays on Tailscale.

## Verification

_Pending: a test for each isolation claim in the VLAN policy matrix (e.g. trusted → Proxmox web UI blocked, servers → trusted blocked), with results recorded here._

## Incidents / rollback notes

Nothing notable. The cutover was scoped down to split NAT rather than the full bridge, and the rollback plan was never needed.

## Follow-ups

- Enable DNS blocklists in OPNsense (replaces the Pi-hole phase)
- Run and record the inter-VLAN isolation tests
- Hardening note for inter-VLAN default-deny with before/after evidence
- Populate the IoT zone, then (only after isolation is verified) deploy lab targets into the lab zone
