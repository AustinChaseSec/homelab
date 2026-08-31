# Homelab Build

A budget-conscious, low-power homelab built on Proxmox VE, documented as it's built.
This repo is both the operational record and a portfolio artifact: it captures the
architecture decisions, the hardening work, and the mistakes-and-fixes along the way.

> **Status:** Active build. See the [phase table](#build-phases) for current progress.

---

## Goals

This single machine is deliberately multi-purpose. The build works toward:

- **Media** — Jellyfin for a self-hosted library
- **Smart home** — Home Assistant for local automation
- **Local AI** — Ollama for on-device inference
- **Data project** — a SQL/relational database project for portfolio work
- **Network-wide DNS filtering** — Pi-hole
- **A dedicated cybersecurity lab** — segmented network, SIEM, intentionally
  vulnerable targets (built *after* segmentation is in place — see
  [decision log](decision-log.md))

Two constraints shape every decision: **low power draw** and **low cost**.

---

## Hardware

| Component | Detail |
|---|---|
| Host | HP EliteDesk 800 G3 Mini (used enterprise mini PC) |
| CPU | Intel (VT-x + VT-d enabled) |
| Storage | NVMe M.2 (boot/OS) |
| NIC | Single onboard Intel I219-LM |
| Hypervisor | Proxmox VE 9.x (on Debian 13 "trixie") |
| Internet | Residential gateway (double-NAT today; bridge mode planned) |

> **Note:** The original plan targeted a Dell OptiPlex; the build was reworked
> around an HP EliteDesk sourced more cheaply. The single-NIC constraint drives
> much of the network architecture — see the decision log.

---

## Architecture (high level)

<!-- Replace this bullet summary with an actual diagram once drawn -->
<!-- See diagrams/ for the network topology -->

- **Proxmox VE** as the hypervisor, hosting LXC containers and VMs
- **Remote access** via Tailscale (WireGuard mesh) — no inbound port-forwarding
- **Planned:** OPNsense VM as router/firewall with VLAN segmentation, enabling
  the isolated cybersecurity lab

A current network diagram lives in [`diagrams/`](diagrams/).

---

## Repo structure

```
.
├── README.md              ← you are here
├── decision-log.md        ← every architecture decision, dated, with rationale
├── docs/                  ← per-phase build writeups
│   ├── _phase-template.md ← copy this to start a new phase writeup
│   └── phase-1-proxmox-foundation.md
├── hardening/             ← security changes with before/after evidence
└── diagrams/              ← network topology, kept current with revisions
```

---

## Build phases

| Phase | What | Status |
|---|---|---|
| 1 | Proxmox foundation — install, host hardening, firewall, remote access | 🟡 In progress |
| 2 | Network + firewall — OPNsense VM, VLAN segmentation, gateway bridge | ⬜ Planned |
| 3 | Pi-hole — network-wide DNS filtering | ⬜ Planned |
| 4 | Jellyfin — media library | ⬜ Planned |
| 5 | Smart home — Home Assistant | ⬜ Planned |
| 6 | SQL project — relational DB, least-privilege, backup/restore drills | ⬜ Planned |
| 7 | Wiki — internal documentation platform | ⬜ Planned |

Ordering rationale is in the [decision log](decision-log.md). In short: everything
downstream depends on the network the firewall phase creates, and the vulnerable
lab targets don't go up until segmentation exists.

---

## Documentation conventions

**Sanitization (important).** This is a public repo describing a live network.
Everything here documents *concepts and process*, never a live attack map. Before
committing:

- Replace real host IPs with placeholders (`<PVE_IP>`, `<MGMT_HOST>`) or clearly
  fake examples.
- Never publish tailnet IPs (`100.x.y.z`), real internal hostnames, exact firewall
  source lists, or anything that precisely maps the live network.
- Generic private ranges (e.g. `10.0.0.0/24`) are fine — millions of networks use them.
- The *deep* operational runbooks (real values, credentials-adjacent detail) belong
  in a private wiki, not here.

**Each phase writeup** captures: what was done, *why*, verification evidence, and
any incident/rollback notes. The mistakes-and-fixes are the most valuable part —
don't sanitize those *out*, just sanitize the sensitive *values*.

**Commit cadence.** Commit at natural stopping points with descriptive messages.
The dated history is itself part of the portfolio — it shows methodical, consistent
process over time.

---

## Disclaimer

This is a personal learning environment. Nothing here is production guidance.
Security configurations are documented for educational purposes and reflect a
homelab threat model, not an enterprise one.
