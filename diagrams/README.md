# Diagrams

Network topology, kept current with a short revision history. A diagram that lags the real network is worse than none, so it gets redrawn whenever the topology changes.

> **Sanitized.** These diagrams show structure, not a live target map. Host IPs, tailnet addresses, and internal hostnames are left out on purpose.

## Current topology (after the Phase 2 cutover)

The residential gateway stays in router mode for household devices. The gateway, the Proxmox host, and the project AP all connect through a managed switch, and the project network sits behind an OPNsense VM, split into VLAN trust zones (see [VLAN plan](../docs/VLAN.md)). Dotted lines are zones that are defined but not yet populated. Remote access to services is over Tailscale.

```mermaid
%% As-built topology after the Phase 2 cutover (2026-11-09): gateway left in router mode, split NAT
flowchart TB
    INET["Internet"] --> GW["Residential gateway<br/>router mode: NAT · DHCP · Wi-Fi"]
    GW -- "Wi-Fi" --> HOME["Personal / household devices<br/>(not behind OPNsense)"]
    GW -- "uplink" --> SW["Managed switch"]

    SW -- "single NIC: WAN + VLAN trunk" --- PVE

    subgraph PVE["Proxmox VE host"]
        OPN["OPNsense VM<br/>router · firewall · DNS"]
        JF["Jellyfin LXC<br/>VLAN 20 · servers"]
        MGMT["Host management<br/>VLAN 10 · management"]
    end

    SW -- "VLANs 20 + 30" --> AP["Project Wi-Fi"]
    AP -- "VLAN 30 · trusted" --> TRUST["Laptop, PC"]
    AP -- "VLAN 20 · servers" --> FTV["Fire TV<br/>(Jellyfin client)"]

    IOT["VLAN 40 · IoT<br/>(defined, not yet populated)"]
    LAB["VLAN 50 · lab, isolated<br/>(defined, not yet populated)"]
    OPN -.- IOT
    OPN -.- LAB

    PVE -- "tailnet" --> TS["Tailscale mesh"]
    ADMIN["Admin workstation"] -- "tailnet" --> TS
    PHONE["Phone"] -- "tailnet" --> TS

```

Source: [`Network Diagram (post cutover).mmd`](<Network Diagram (post cutover).mmd>)

## Previous topology (before the cutover)

A flat LAN behind the residential gateway. Gateway NAT was the only thing between the internet and the host's management ports, which is why the management IPset was locked down in Phase 1.

```mermaid
%% Topology before the Phase 2 cutover: flat LAN behind the residential gateway
flowchart TB
    subgraph s1["Proxmox VE host"]
        n3["Jellyfin LXC"]
    end
    n1["Internet"] --> n2["Residential gateway<br>NAT · DHCP · Wi-Fi"]
    n2 -- LAN --> s1 & n6["Admin workstation"]
    n2 -- WiFi --> n5["End systems<br>(phone, PC, laptop)"]
    s1 -- Tailnet --> n4["Tailscale mesh"]
    n6 -- Tailnet --> n4
    n7["Phone"] -- Tailnet --> n4

```

Source: [`Network Diagram (pre cutover).mmd`](<Network Diagram (pre cutover).mmd>)

## Revision history

| Date | Change |
| - | - |
| 2026-12-08 | Redrew post-cutover diagram as-built: gateway left in router mode, everything wired through the managed switch, live vs. planned VLAN zones marked, Pi-hole removed (deferred). Sanitized pre-cutover diagram. |
| 2026-10-29 | Initial topology diagrams (pre-cutover, planned post-cutover) |
