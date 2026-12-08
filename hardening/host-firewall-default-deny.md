# Host firewall: default-deny with explicit management allows

**Phase:** 1 · **Date:** 2026-08-30 (IPset follow-up 2026-08-31) · **Status:** Implemented and verified

## What and why

Enabled the Proxmox firewall with an input policy of **DROP**, then explicitly allowed only the two management paths that are actually needed: the web UI (TCP 8006) and SSH (TCP 22), from the LAN subnet only.

**Threat addressed:** any service on the host that is listening but not intentionally exposed, now or after a future package install. Default-deny means new exposure has to be opted into rather than noticed after the fact.

## Before

- Proxmox firewall installed but not enforcing. Any listening port on the host was reachable from anything on the LAN.

## Change

1. Kept an active SSH session open **and** a monitor and keyboard attached before enabling anything, so a bad rule couldn't cause a lockout.
2. Datacenter-level rules: `IN ACCEPT tcp` from `<LAN_SUBNET>` to ports 8006 and 22.
3. Input policy set to DROP; firewall enabled at both the datacenter and node level (both toggles are required for it to take effect).

## After / how verified

From the admin workstation:

| Test | Expected | Result |
| - | - | - |
| Connect to web UI (8006) | Accepted | Accepted |
| Connect to SSH (22) | Accepted | Accepted |
| Connect to an unlisted port (9999) | Refused | Refused |

## Gap found during verification, and the fix

Reading the generated rule chain (`PVEFW-HOST-IN`) showed that Proxmox **automatically allows some of its own management ports** (proxy and console ranges) to sources in a built-in management IPset. That set is **empty by default**, which means those ports were effectively open to *any* source, shielded only by the upstream gateway's NAT rather than by a firewall rule.

**Fix (2026-08-31):** populated the management IPset with the admin workstation's LAN and tailnet addresses only. The auto-allowed ports are now restricted to trusted sources and no longer depend on NAT.

## Lesson

Know what your firewall rules *don't* cover. The rule set looked complete, but the platform added implicit allows that only showed up by reading the generated chain.

## Risk accepted

Only the listed management hosts can administer the box. If they're unavailable, recovery is via physical console.
