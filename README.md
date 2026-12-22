# CWL-PLEX — Woodserver

![Retro Plex Woodserver title graphic with Christian Wood Labs crest and media-player controls](assets/plex-banner.png)
**Windows 10 → Linux Mint | Headless media server | Storage preservation**

Christian Wood · Christian Wood Labs  
Migration completed October 11, 2026 · Documentation compiled December 22, 2026

## Project overview

I assembled a dedicated Plex Media Server from parts of my past PC builds. During assembly, the system failed to POST. I tore it down, inspected the components, and discovered bent pins in the original motherboard’s CPU socket. I purchased a replacement motherboard and completed the build. Later, I replaced Windows 10 with Linux Mint Cinnamon while retaining the three existing NTFS media drives. I wanted a fresh Plex installation, not a migration of the old Plex database or preferences. The goal was to preserve my media files and run the new server headlessly from my Linux workstation.

During the transition, one 4 TB hard drive was initially missing, desktop-mounted volumes needed permanent mount points, SSH authentication required correction, and the local firewall blocked Plex clients. I worked through each layer, verified the server locally, then restored access on the television. Later I configured remote access and isolated playback instability to a likely HEVC encoding-path issue without replacing hardware.

## Results

| Outcome | Evidence |
|---|---|
| Hardware assembly and recovery | Built from salvaged components; diagnosed no-POST through physical inspection and replaced the original motherboard |
| Media storage retained | All three original NTFS volumes detected and mounted; operator reported existing media present after library setup |
| Storage capacity | **10 TB nominal raw media capacity** at migration (2 + 4 + 4 TB; approximately 9 TiB shown by Linux) |
| Headless management | SSH access from CachyOS and successful local SSH tunnel; SFTP and Cockpit configured for administration |
| Service availability | systemd showed Plex enabled and active; local HTTP check returned 200 |
| LAN playback | Roku playback confirmed October 11 |
| Remote playback | 1080p Direct Play over cellular with Relay disabled in November; external accessibility later confirmed in December |
| Playback troubleshooting | Green-screen symptoms improved after HEVC video encoding was disabled; H.264 hardware transcoding continued working |

**Scope of “no data loss”:** no media loss was reported and the existing volumes were retained without reformatting. This was a functional verification, not a full pre/post checksum audit. Plex settings, metadata and watch history were intentionally not migrated. 10 TB is installed capacity, not an audited byte count of recovered files or a backup.

## Hardware at the October migration

| Component | Configuration |
|---|---|
| Processor | Intel Core i7-7700K (4 cores / 8 threads) |
| Motherboard | Purchased replacement ASUS Prime Z270-family board |
| Memory | 32 GB DDR4 |
| Graphics | Intel HD Graphics 630 / Quick Sync; dedicated GTX 980 historically removed |
| Power supply | EVGA 850 W |
| OS drive | Samsung 850 EVO 250 GB SATA SSD, ext4 root and EFI partition |
| Media drive 1 | Seagate 2 TB ST2000DM001, NTFS |
| Media drive 2 | Seagate 4 TB ST4000NM0033, NTFS |
| Media drive 3 | HGST 4 TB HUS726T4TALE6L4, NTFS |
| Networking | Wired Ethernet, UniFi gateway/switching |
| OS | Linux Mint Cinnamon, native Plex service (not Docker) |

Historical capacity and hardware are based on migration records, not a new physical inventory. Later case and storage changes are not assumed.

## Conceptual architecture

![Conceptual logical architecture: authorized LAN clients, remote clients through UniFi NAT and TCP 32400, trusted admin workstation, Linux Mint and UFW with Plex, Quick Sync, SSD, and three NTFS HDDs.](assets/architecture.svg)

Logical diagram, not a verified current VLAN or physical wiring map. Administrative services are not intended for WAN exposure.

## Build and migration at a glance

![Eight-step workflow from reused components and no-POST inspection through replacement motherboard, Mint installation, media mounts, firewall correction and Roku verification.](assets/migration-workflow.svg)

## Documentation

- [Hardware assembly and no-POST troubleshooting](hardware-build.md)
- [Migration and storage-preservation case study](migration.md)
- [Build and administration runbook](operations.md)
- [Playback and connectivity troubleshooting](incident-report.md)
- [Upstream references](REFERENCES.md)
- [Portfolio metadata](metadata.json)

## Skills demonstrated

PC assembly; physical hardware troubleshooting; POST diagnosis; motherboard replacement; Linux installation; disk identification; NTFS interoperability; UUID-based persistent mounts; systemd service management; SSH and SFTP; UFW/CIDR; IPv4 port forwarding; application-layer verification; hardware transcoding troubleshooting; business-like change planning and evidence-based remediation.

This is an independent homelab case study, not an official Plex project or endorsement. AI-assisted troubleshooting and documentation were used. No private media catalog, account credentials, live network addresses, volume identifiers or raw logs are included.
