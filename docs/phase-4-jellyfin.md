# Phase 4: Jellyfin Media Server

> **Status:** Completed (built ahead of Phase 2; see [README build-order note](../README.md#build-phases))

## Goal

Self-host an audiobook library that's reachable from my phone anywhere, without opening any inbound port on the home network, while keeping the service disposable and least-privileged.

## What was done

### Container

Created an **unprivileged** LXC for Jellyfin with a static IP, 2 cores, 2 GB RAM, and a 12 GB root disk. Unprivileged means root inside the container maps to an unprivileged UID on the host, so a container escape doesn't hand over host root.

### Media storage: host folder, bind-mounted

Media lives in a folder on the host (`/srv/media`), bind-mounted into the container at `/media`, instead of on the container's own disk. The container stays disposable: it can be rebuilt without touching the library. Storage is on the internal NVMe because the reclaimed spare drive was a 3.5" SATA disk with no USB interface ([decision log](../decision-log.md)).

**Lesson: unprivileged UID mapping.** The container could see the mount but not read it. Root in an unprivileged container is UID 100000 on the host, so the host folder had to be owned by `100000:100000` before the container could use it.

### File transfer: SMB with a least-privilege user

Added a password-protected Samba share for loading audiobooks, using a dedicated `media` user with no login shell and no home directory. If the share credentials leak, they reach the media folder and nothing else. A guest share and the root account were both rejected for that reason.

### Remote access: Tailscale inside the container

Installed Tailscale in the container itself rather than routing to it through the host, so the service can be reached, and later ACL'd, on its own.

**Lesson: VPNs need the TUN device.** Tailscale wouldn't start in an unprivileged container because it had no access to `/dev/net/tun`. Rather than making the container privileged, I granted just that one device with two lines in the container config:

```
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```

**Lesson: host Tailscale broke container DNS.** Tailscale on the Proxmox host switched the host resolver to MagicDNS, and the container inherited it and lost name resolution. Fixed by setting the container's nameserver explicitly (`pct set <CTID> --nameserver <GATEWAY_IP>`).

### Jellyfin configuration

- Library type **Books**, pointed at `/media/audiobooks`.
- **UPnP / automatic port mapping disabled.** UPnP would let Jellyfin open a public inbound port on the gateway by itself. All remote access stays on the encrypted mesh.

## Key concepts

- **Unprivileged containers and UID mapping:** container UIDs are offset on the host (0 → 100000), which is the security boundary and also why bind-mount ownership needs care.
- **Separating data from compute:** bind-mounting data from the host makes the service container replaceable.
- **Least privilege at every layer:** a no-shell service account for SMB, a single device passthrough instead of a privileged container, and no public ports.
- **Mesh VPN vs. port forwarding:** Tailscale connects outbound from both ends, so nothing listens for inbound strangers.

## Verification

- **End to end:** copied an audiobook over SMB from the workstation and confirmed it was readable inside the container at `/media/audiobooks` and showed up in the Jellyfin library.
- **Remote:** reached Jellyfin from the iPhone over the tailnet, off the home network. The only local (non-tailnet) client is a Fire TV, which sits in the same servers zone over project Wi-Fi; every other device connects over Tailscale.
- **No public exposure:** UPnP confirmed off in Jellyfin's network settings.

## Incidents / rollback notes

- Container couldn't read the bind mount → host-side ownership fixed to `100000:100000`.
- Tailscale wouldn't start in the unprivileged container → TUN device granted explicitly.
- Container DNS failed after host Tailscale install → nameserver set per-container.

## Follow-ups

- **Permanent SMB mount** on the workstation (fstab entry over the tailnet address): open
- **iPhone lock-screen playback test** for the Books library type: open
- ~~Move the container into the servers VLAN~~: done in the Phase 2 cutover (2026-11-09)
- **Tailscale ACLs** limiting which devices can reach Jellyfin
