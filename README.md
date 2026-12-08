# Homelab Build

A low-power homelab built on Proxmox VE, documented as it's built. This repo is both the operational record and a portfolio artifact: it captures the architecture decisions, the hardening work, and the mistakes-and-fixes along the way.

> **Status:** Active build. Proxmox foundation, OPNsense segmentation (3 of 5 zones), and Jellyfin are live. See the [phase table](#build-phases) for current progress.
>
> **Last updated:** 2026-12-08

## Goals

This hardware is multi-purpose to help develop and display an understanding of multiple areas of IT, security, and compliance. The planned projects are:

- **Network segmentation:** OPNsense firewall with VLAN trust zones

- **Media:** Jellyfin for a self-hosted library

- **A dedicated cybersecurity lab:** segmented network, SIEM, intentionally vulnerable targets (built only after segmentation is in place; see [decision log](decision-log.md))

- **Data project:** a SQL/relational database project for portfolio work

- **Smart home:** Home Assistant for local automation

- **Local AI:** Ollama for on-device inference

## Hardware

| Component | Detail |
| - | - |
| Host | HP EliteDesk 800 G3 Mini (used enterprise mini PC) |
| CPU | Intel (VT-x + VT-d enabled) |
| Storage | NVMe M.2 (boot/OS + media folder) |
| NIC | Single onboard Intel I219-LM |
| Hypervisor | Proxmox VE 9.x |
| Network | Residential gateway (left in router mode) → managed switch → Proxmox host (OPNsense VM) + project Wi-Fi AP |

> **Note:** The original plan targeted a Dell OptiPlex but the budget supplier provided an HP EliteDesk with similar specs.

## Architecture (high level)

- **Proxmox VE** as the hypervisor, hosting LXC containers and VMs
- **OPNsense VM** as the router/firewall for the project network, with VLAN segmentation into trust zones ([VLAN plan](docs/VLAN.md))
- **Two networks side by side:** the residential gateway keeps serving personal devices unchanged, while the project LAN sits behind OPNsense with its own Wi-Fi AP. Bridge mode was planned but dropped. See the [decision log](decision-log.md) for why.
- **Remote access** via Tailscale, per-service, with no inbound ports opened on the gateway

The current network diagram lives in [`diagrams/`](diagrams/).

## Repo structure

```
.
├── README.md                          ← you are here
├── decision-log.md                    ← decisions, dated, with reasoning
├── docs/                              ← phase writeups
│   ├── phase-template.md              ← copy this to start a new phase writeup
│   ├── phase-1-proxmox-foundation.md
│   ├── phase-2-opnsense-segmentation.md
│   ├── phase-2-rollback-plan.md       ← written for the original bridge-mode plan
│   ├── phase-4-jellyfin.md
│   └── VLAN.md                        ← trust zones and inter-VLAN policy
├── hardening/                         ← security changes with before/after evidence
└── diagrams/                          ← network topology + revision history
```

## Build phases

| Phase | What | Status |
| - | - | - |
| 1 | Proxmox foundation: install OS, host hardening, firewall, remote access | Completed |
| 2 | Network segmentation + firewall: OPNsense VM, VLAN trust zones, project AP | Implemented (revised: no gateway bridge; IoT + lab zones pending) |
| 3 | DNS filtering: Pi-hole replaced by OPNsense DNS blocklists | Next up |
| 4 | Jellyfin: media library | Completed (built ahead of Phase 2; see note) |
| 5 | Smart home: Home Assistant | Planned |
| 6 | SQL project: relational DB, least-privilege, backup/restore drills | Planned |
| 7 | Wiki: internal documentation platform | Planned |

**On build order:** Phases 1 and 2 gate anything that opens new exposure. Jellyfin was built before segmentation because it opens no inbound ports: remote access is Tailscale-only and UPnP is disabled. The intentionally vulnerable lab targets stay blocked until segmentation is verified.

## Related work

- [HIPAA → NIST CSF 2.0 GRC mapping](https://github.com/AustinChaseSec/hipaa-nist-grc-mapping): control mapping, risk register, and audit-readiness checklist for a simulated outpatient provider

## Documentation conventions

**Sanitization (important).** This is a public repo describing a live network. Everything here documents *concepts and process*, never a live attack map. Before committing:

- Replace real host IPs with placeholders (`<PVE_IP>`, `<MGMT_HOST>`) or fake examples.
- Never publish tailnet IPs (`100.x.y.z`), real internal hostnames, exact firewall source lists, or anything that precisely maps the live network.
- Generic private ranges (e.g. `10.0.0.0/24`) are fine.

**Each phase writeup** captures: what was done, why, verification evidence, and any incident/rollback notes. The speed bumps and fixes are deliberately left in to show the troubleshooting process.

**Commit cadence.** Commits are pushed at natural stopping points with descriptive messages, creating an audit trail that reflects the timeline of the build.

## Disclaimer

This is a personal learning environment. Nothing here is production guidance. Security configurations are documented for educational purposes and reflect a homelab threat model, not an enterprise one.
