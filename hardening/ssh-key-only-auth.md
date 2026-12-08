# SSH: key-only authentication, all password paths closed

**Phase:** 1 · **Date:** 2026-08-30 · **Status:** Implemented and verified

## What and why

Disabled every password-based SSH login path on the Proxmox host and kept public-key authentication only.

**Threat addressed:** password brute-forcing and credential stuffing against SSH, plus theft or reuse of a typed shared secret. With key-only auth, an attacker needs the private key, which never leaves the admin workstation.

## Before

- Default Proxmox SSH config: root could log in with the system password.
- **First attempt was incomplete.** Setting `PasswordAuthentication no` alone *did not* stop password logins. A forced-password test was still prompted for, and accepted, the root password. The cause was a second, independent path: keyboard-interactive authentication, which goes through the system's PAM login modules and accepts the same password.

## Change

1. Generated an ed25519 keypair on the admin workstation and copied the public key to the host (`ssh-copy-id`).
2. Confirmed key login worked **before** touching any password settings, in a second session, so a mistake couldn't cause a lockout.
3. Added a drop-in file (`/etc/ssh/sshd_config.d/10-hardening.conf`) rather than editing the main config, so it survives package updates and is easy to audit:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
ChallengeResponseAuthentication no
PubkeyAuthentication yes
PermitRootLogin prohibit-password
```

4. Reloaded sshd and re-tested.

## After / how verified

Forced the client to use only password-based methods:

```
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive root@<PVE_IP>
```

**Result:** `Permission denied (publickey).` The server no longer offers any password method. Normal key-based login still succeeds.

## Lesson

"Password authentication" isn't a single switch. SSH has several independent methods that can accept a typed secret, so closing one doesn't close the others. The only trustworthy check is attempting the thing you blocked and watching it fail.

## Risk accepted

Losing the admin private key means no remote SSH. Physical console access to the host remains the recovery path.
