# Phase 2: Cutover Rollback Plan

> **Outcome:** This plan was written for the original bridge-mode cutover. Bridge mode was later dropped in favor of keeping the gateway in router mode (see [decision log](../decision-log.md) and the [Phase 2 writeup](phase-2-opnsense-segmentation.md)). It stays here as a record of the change-management planning.
 
> **Purpose:** Return the apartment to a known working internet state if the
> gateway-bridge / OPNsense cutover fails at any point. The rollback target is
> **today's working state**: XB7 gateway in normal (routing + NAT + Wi-Fi) mode,
> OPNsense VM off, devices getting DHCP from the gateway.
 
---
 
## Critical dependency
 
There is a known issue on XB7/XB8 gateways where the bridge mode toggle can be
missing after a firmware update, and the local Admin Tool (10.0.0.1) is disabled
by default on newer firmware until enabled through the Xfinity app. **Un-bridging
may therefore be a clean toggle (Tier 1) or may require a factory reset (Tier 2).**
 
**Do not attempt the cutover until the Pre-flight bridge-mode round-trip test below
has passed.** Bridge mode must be able to  be cleanly enabled and disabled before 
Phase 2 is attempted.
 
---
 
## Original cabling / intended cutover cabling

**Original (rollback target):**

```
Gateway (XB7, unbridged) → Server (Proxmox host)
```

**Intended cutover:**

```
Gateway (XB7, bridged) → Switch → Server (Proxmox host)
                         Switch → Wi-Fi AP
```

Rollback requires switching back to original cabling from cutover cabling
 
---
 
## Pre-flight (complete BEFORE cutover day)
 
- [ ] **XB7 bridge-mode round-trip verified.** In the Xfinity app, enable
      *Admin Tool online access* (WiFi tab → View WiFi equipment → Advanced
      Settings). Then browse to `http://10.0.0.1` → Gateway → At a Glance and
      confirm the **Bridge Mode toggle is present**. Enabling and disabling it
      cleanly is the whole basis of Tier 1 rollback. If the toggle is missing,
      stop and resolve with Xfinity support before scheduling the cutover.
- [ ] **Admin Tool credentials on hand** (gateway sticker password, or app access).
- [ ] **OPNsense VM built and confirmed booting** (staged).
- [ ] **Wi-Fi AP configured and tested** working on the intended network.
- [ ] **Managed switch configured** with the VLAN trunk / port assignments.
- [ ] **Physical console (monitor + keyboard) attached to the Proxmox host** — the
      out-of-band access path if the network is down.
- [ ] **Management IPset populated** (done — Phase 1).
- [ ] **One known-good ethernet cable + a laptop** set aside for direct-to-gateway
      recovery.
- [ ] **This document read through once** before starting.
---
 
## When to roll back (triggers)
 
Roll back if, after completing the cutover steps:
 
- No internet on the LAN after ~15 minutes of troubleshooting, **or**
- Devices are not receiving DHCP / cannot resolve DNS, **or**
- The Proxmox host or OPNsense VM is unreachable and cannot be recovered from the
  physical console in reasonable time, **or**
- Internet is up but unstable (drops, severe speed loss — a known XB7 bridge
  symptom), **or**
- At any point the situation is unclear and it is getting late — rolling back to a
  working state and retrying another night is always the safe choice.
---
 
## Tier 1 rollback — clean un-bridge (preferred)
 
Use this if the Pre-flight confirmed the bridge-mode toggle works.
 
1. **Stop OPNsense from routing.** On the Proxmox host (physical console if
   needed): shut down the OPNsense VM.
   `qm stop 101`  *(confirm `qm status 101` shows stopped)*
2. **Connect a device directly to the gateway.** Plug the recovery laptop into a
   gateway LAN port with ethernet (direct, bypassing the switch/OPNsense path).
3. **Access the Admin Tool.** Browse to `http://10.0.0.1`. If it redirects to an
   app message, enable *Admin Tool online access* in the Xfinity app first, then
   retry.
4. **Disable bridge mode.** Gateway → At a Glance → set **Bridge Mode: Disable**.
   The gateway reboots and returns to normal routing + NAT + Wi-Fi.
5. **Wait for the gateway to come back** (a few minutes; watch its status lights).
6. **Restore normal cabling** — the household devices/AP connect through the
   gateway as they did before Phase 2, OR temporarily connect key devices directly
   to the gateway to confirm service.
7. **Verify** (see Verification section).
---
 
## Tier 2 rollback — factory reset (fallback)
 
Use this ONLY if the bridge-mode toggle is missing/broken and Tier 1 is impossible.
Messier and slower, but restores gateway routing and Wi-Fi.
 
> This wipes the gateway's settings and will require reactivation. Expect Wi-Fi
> SSID/password to revert to the label defaults, and possibly a reactivation flow.
 
1. **Stop OPNsense** (`qm stop 101`) so nothing else is contending for the WAN.
2. **Factory reset the XB7** — with the gateway powered on, hold the reset button
   for ~30 seconds until it reboots. (This is the reported method to restore
   Wi-Fi/routing when the toggle is gone.)
3. **Connect the recovery laptop directly to the gateway via ethernet** *before*
   connecting any other devices — several reports note direct-ethernet-first is
   what makes recovery work.
4. **Reactivate if prompted** — follow the Xfinity activation flow (app or
   `https://www.xfinity.com/activate`). This can take a while.
5. **Confirm the gateway is routing normally** (DHCP + internet + Wi-Fi).
6. **Verify** (see Verification section).
---
 
## Verification (confirm you are truly back to working state)
 
- [ ] Recovery laptop pulls a DHCP lease from the gateway (an address in the
      gateway's normal range, not an OPNsense range).
- [ ] Internet works from that laptop (load a couple of external sites).
- [ ] Gateway Wi-Fi is broadcasting and a device can join and reach the internet.
- [ ] Household's essential devices are back online.
- [ ] Proxmox host is reachable again on the restored network (web UI / SSH),
      confirming the host itself is healthy.
---
 
## Post-rollback notes (fill in after any rollback)
 
Capture this while it's fresh — it feeds the next attempt and is portfolio evidence
of change-management discipline.
 
- **What failed / trigger for rollback:**
- **Which tier used (1 or 2):**
- **What worked / what didn't during recovery:**
- **Root-cause suspicion:**
- **What to change before the next cutover attempt:**
---
 
## Notes / known risks
 
- Bridging the XB7 **permanently disables its Wi-Fi** while bridged — this is why
  the separate AP must be confirmed working before cutover, and why Wi-Fi returns
  only after un-bridging (Tier 1) or factory reset (Tier 2).
- XB7 in bridge mode has reported instability/speed issues for some users — if
  service is up but degraded, that is a valid rollback trigger, not something to
  push through late at night.
- Single-NIC / single-host topology means OPNsense being down = no routing;
  keeping the physical console attached is the out-of-band lifeline.
