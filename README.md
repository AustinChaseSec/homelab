# Homelab Build

A low-power homelab built on Proxmox VE, documenting as it's built. This repo is both the operational record and a portfolio artifact: it captures the architecture decisions, the hardening work, and the mistakes-and-fixes along the way.

> **Status:** Active build. See the [phase table](#build-phases) for current progress.

## Goals

This hardware is multi-purpose to help develop and display an understanding of multiple areas of IT, Security, and compliance. The currently planned projects are:

- **Data project:** a SQL/relational database project for portfolio work

- **Network-wide DNS filtering:** Pi-hole

- **A dedicated cybersecurity lab:** segmented network, SIEM, intentionally vulnerable targets (built after segmentation is in place — see [decision log](decision-log.md)

- **Media:** Jellyfin for a self-hosted library

- **Smart home:** Home Assistant for local automation

- **Local AI:** Ollama for on-device inference

## Hardware

| Component | Detail |
| - | - |
| Host | HP EliteDesk 800 G3 Mini (used enterprise mini PC) |
| CPU | Intel (VT-x + VT-d enabled) |
| Storage | NVMe M.2 (boot/OS) |
| NIC | Single onboard Intel I219-LM |
| Hypervisor | Proxmox VE 9.x |
| Internet | Residential gateway (double-NAT today; bridge mode planned) |


> **Note:** The original plan targeted a Dell OptiPlex but the budget supplier provided an HP EliteDesk with similar specs.

## Architecture (high level)

- **Proxmox VE** as the hypervisor, hosting LXC containers and VMs

- **Remote access** via Tailscale

- **Planned:** OPNsense VM as router/firewall with VLAN segmentation, enabling the isolated cybersecurity lab and protecting the network later when switching to bridge mode

A current network diagram lives in [`diagrams/`](diagrams/).

## Repo structure

```
.    
├── README.md              ← you are here    
├── decision-log.md        ← decisions, dated, with reasoning    
├── docs/                  ← writeups    
│   ├── phase-template.md ← copy this to start a new phase writeup    
│   └── phase-1-proxmox-foundation.md    
├── hardening/             ← security changes with before/after evidence    
└── diagrams/              ← network topology
```

## Build phases

| Phase | What | Status |
| - | - | - |
| 1 | Proxmox foundation; install OS, host hardening, firewall, remote access | Completed |
| 2 | Network segmentation + firewall: OPNsense VM, VLAN segmentation, gateway bridge | Planned |
| 3 | Pi-hole: network-wide DNS filtering | Planned |
| 4 | Jellyfin: media library | Planned |
| 5 | Smart home: Home Assistant | Planned |
| 6 | SQL project: relational DB, least-privilege, backup/restore drills | Planned |
| 7 | Wiki: internal documentation platform | Planned |


Phase 1 and 2 must be completed before later phases to ensure that the network is segmented and secured properly

## Documentation conventions

**Sanitization (important).** This is a public repo describing a live network. Everything here documents *concepts and process*, never a live attack map. Before committing:

- Replace real host IPs with placeholders (`<PVE_IP>`, `<MGMT_HOST>`) or fake examples.

- Never publish tailnet IPs (`100.x.y.z`), real internal hostnames, exact firewall source lists, or anything that precisely maps the live network.

- Generic private ranges (e.g. `10.0.0.0/24`) are fine.

**Each phase writeup** captures: what was done, why, verification evidence, and any incident/rollback notes. The natural speed bumps and fixes are deliberately left in to show the troubleshooting process.

**Commit cadence.** Commits are pushed at natural stopping points with descriptive messages to create a valuable audit trail that represents the timetable of the process.

## Disclaimer

This is a personal learning environment. Nothing here is production guidance. Security configurations are documented for educational purposes and reflect a homelab threat model, not an enterprise one.

