# Migration case study — preserving existing media

## October 10–11, 2026

The server entering this migration was a custom build assembled from parts of earlier PCs, with a purchased replacement motherboard after a no-POST incident and inspection of bent CPU socket pins. See [hardware assembly and troubleshooting](hardware-build.md) for that earlier build phase.

### Objective and change boundary

Replace the Windows 10 operating system on the 250 GB SSD with Linux Mint Cinnamon and create a new Plex installation. Retain the three physical media HDDs in place, including their NTFS filesystems. The operator explicitly requested a fresh Plex server rather than carrying over its database, settings or watch history.

Separating the system disk from data disks reduced the risk of accidental formatting and eliminated the need to copy the media collection simply to change operating systems.

### Planned safeguards

The original migration plan called for shutting Windows down cleanly after disabling Fast Startup and checking NTFS health, then disconnecting the media HDDs before installing Mint only on the SSD. The migration records confirm the resulting SSD/NTFS layout, not every preparatory action. For a future replication, back up irreplaceable files and verify restores **before** changing partitions or operating systems. Disk separation alone does not replace backups.

![Woodserver assembly, hardware diagnosis, operating system migration, storage detection and verification workflow.](assets/migration-workflow.svg)

For a repeat migration, inventory and protect data disks before changing the OS, then stop and investigate any missing media drive before configuring mounts.

## What happened

| Phase | Observation | Response and result |
|---|---|---|
| OS installation | Mint on SSD with ext4 root and EFI | Media volumes remained NTFS |
| SSH access | Permission denied using the guide's example login | Diagnosed authentication rather than network reachability; corrected login; later tunnel worked |
| Disk detection | Only two of three media drives appeared in the first inventory | Checked physical detection path and re-enumerated; missing HGST 4 TB drive appeared. Exact physical root cause not recorded. |
| Mount discovery | Desktop automount paths used capital letters and spaces | Checked actual mount paths instead of assuming Linux case-insensitive behavior |
| Persistent mounts | Desktop login-dependent media paths unsuitable for headless use | Moved to fixed paths under /mnt/media using the UUID-based fstab plan |
| Plex setup | Root URL returned XML instead of Plex Web | Used the actual /web/index.html endpoint and tested HTTP locally |
| LAN access | Plex worked via SSH tunnel; direct client access failed | UFW permitted SSH and Cockpit but lacked TCP 32400; added source-scoped Plex rule |
| Acceptance | Operator reported Roku worked and all media appeared present | Migration operational, with functional rather than exhaustive integrity verification |

## Sanitized inventory evidence

Reconstructed from the operator's October 11 lsblk outputs; order simplified, device letters and identifiers removed.

| Role | Initially detected? | Final filesystem | Final mount | Linux-reported size |
|---|---|---|---|---|
| Boot SSD | Yes | ext4 (+ EFI VFAT) | / | ~232.4 GiB root |
| Media 1 | Yes | NTFS | /mnt/media/media1 | 1.8 TiB |
| Media 2 | Yes | NTFS | /mnt/media/media2 | 3.6 TiB |
| Media 3 | No; subsequently detected | NTFS | /mnt/media/media3 | 3.6 TiB |

Two drives had small 16 MB reserved partitions as well. The media partitions themselves were retained. Linux device order changed between observations, illustrating why /dev/sdX letters are not a stable configuration key.

Additional evidence:

- October 11: systemd reported plexmediaserver enabled and active.
- A request to loopback port 32400 at /web/index.html returned HTTP 200 and HTML.
- The operator confirmed Plex Web worked through the SSH tunnel.
- UFW initially omitted port 32400; after correction the operator reported Roku playback working and existing media visible.

## Lessons and limitations

- Treat disk detection, filesystem mounting, permissions and application behavior as separate layers.
- Never initialize, format, or repartition a storage disk merely because it is not visible in the application.
- Confirm the correct disk model/capacity and partition type; investigate power, SATA connection and firmware detection before filesystem changes.
- UUID-based mounts decouple application paths from device enumeration and desktop session state.
- Separate original evidence from recommendations. A pre/post file manifest, file hashes, backup restore and repeated unattended reboot test would strengthen formal proof. Those are not documented as completed during this migration.
- Preserve media and Plex application state as separate backup categories. If migrating metadata or watched history is required, follow Plex's separate server-move procedure instead of this clean deployment approach.

[Return to project](README.md) · [Verification matrix](verification.md) · [Replication runbook](operations.md)
