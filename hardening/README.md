# Hardening

Security changes, each with a **before/after** so the effect is evidenced rather
than asserted. This directory is the "prove the hardening worked" record.

Each hardening note should capture:

- **What** was changed and **why** (the threat it addresses).
- **Before:** the state/behavior prior to the change (the evidence it was needed).
- **After:** the state/behavior once applied (the evidence it worked).
- **How verified:** the actual test performed — attempt the thing you just blocked
  and confirm it fails.

> **Sanitize live values.** Document the concept and the verification, not a live
> map of the network. Use placeholders for real IPs and hostnames.

## Index

<!-- Link each hardening note as you add it, e.g.: -->
<!-- - [SSH key-only authentication](ssh-key-only-auth.md) -->
<!-- - [Host firewall default-deny](host-firewall-default-deny.md) -->

_None committed yet. The SSH and firewall work from Phase 1 are good first entries —
each already has a clean before/after and a verification step._
