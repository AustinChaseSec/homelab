# VLAN Plan: Trust Zones

Part of [Phase 2](phase-2-opnsense-segmentation.md).

> **Live as of 2026-11-09:** Highest trust (management), Servers, Trusted. **Defined, no devices yet:** Not trusted (IoT), Insecure (lab).

Each zone is its own VLAN and subnet behind OPNsense. Traffic between zones is denied by default, and only the flows marked "Yes" in the policy matrix are allowed.

## Zones

**Highest trust**: Proxmox root, OPNsense, VLAN 10 (10.0.10.0/24) Purpose: management, shouldn’t be able to receive incoming connections (besides connected mesh)

**Servers**: Jellyfin, Home assistant VLAN 20 (10.0.20.0/24) Purpose: Secure services sitting isolated from management, accessible via mesh (plus a Fire TV in the same zone as Jellyfin's local client)

**Trusted**: PC, Kali, Mac, phones VLAN 30 (10.0.30.0/24) Purpose: Trusted personal devices that still shouldn’t be able to access management

**Not trusted**: IOT (Camera, Alexa, smart plug) VLAN 40 (10.0.40.0/24) Purpose: Securing devices that do not get regular security updates

**Insecure**: Lab VLAN 50 (10.0.50.0/24) Purpose: Isolating deliberately vulnerable labs to keep them from compromising the rest of the system if compromised 

## Inter-zone policy

| Source ↓ / Destination → | Highest Trust | Servers | Trusted | Not Trusted | Insecure | Internet |
| - | - | - | - | - | - | - |
| Highest trust | --- | Yes | Yes | Yes | No | Yes |
| Servers | No | --- | No | Home assistant connecting to IOT ONLY | No | Yes |
| Trusted | No | No | --- | No | No | Yes |
| Not Trusted | No | No | No | --- | No | Yes |
| Insecure | No | No | No | No | --- | No |


## Reasoning

_Pending: per-rule threat reasoning will be added here._
<!-- Chase: for each "No" in the matrix, what threat does it prevent? -->


