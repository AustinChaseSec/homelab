# Hardening

Security changes, each with a **before/after** so the effect is evidenced rather
than asserted. This directory is the "prove the hardening worked" record.

Each hardening note captures:

- **What** was changed and **why** (the threat it addresses).
- **Before:** the state/behavior prior to the change (the evidence it was needed).
- **After:** the state/behavior once applied (the evidence it worked).
- **How verified:** the actual test performed: attempt the thing you just blocked
  and confirm it fails.

> **Sanitize live values.** Document the concept and the verification, not a live
> map of the network. Use placeholders for real IPs and hostnames.

## Index

| Note | Phase | Verified by |
| - | - | - |
| [SSH key-only authentication](ssh-key-only-auth.md) | 1 | Forced-password login attempt → `Permission denied` |
| [Host firewall default-deny](host-firewall-default-deny.md) | 1 | Allowed ports accept, unlisted port refused; empty management IPset found and closed |

<!-- Candidates for next notes: OPNsense inter-VLAN default-deny (verify a lab/IoT host can't reach management), Jellyfin UPnP disabled + Tailscale-only access, unprivileged LXC with TUN passthrough instead of a privileged container -->
