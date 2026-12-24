# CWL-PLEX · Woodserver

![Christian Wood Labs Plex banner with a film reel and retro television](assets/plex-banner.png)

**Christian Wood · Christian Wood Labs**<br>
Migration completed October 11, 2026 · Documentation revised December 24, 2026

## Project overview

I built a Plex server from reused PC components. When the machine failed its power-on self-test (POST), I found bent socket contacts during inspection, replaced the motherboard and completed the build.

I later replaced Windows 10 with Linux Mint on the system SSD. I kept all three NTFS media drives in place and set up a fresh Plex installation that I could administer from my Linux workstation without a desktop login.

[Verification matrix](verification.md) · [Hardware recovery](hardware-build.md) · [Migration](migration.md) · [Incident report](incident-report.md)

## Results

| Area | Observed result | Evidence |
|---|---|---|
| Hardware recovery | The replacement board supported the completed build and subsequent Windows and Linux deployments. | [Inspection and replacement](hardware-build.md) |
| Storage | A missing 4 TB drive reappeared during troubleshooting. All three NTFS volumes were mounted and existing media was visible. | [Sanitized inventory](migration.md#sanitized-inventory-evidence) |
| Administration | I manage the server through SSH and Cockpit and configured SFTP for file transfers. | [Access checks](verification.md) |
| Headless restart | I reboot the server from the Cockpit terminal. The media drives mount automatically and Plex starts without manual intervention. | [Reboot observations](verification.md#headless-restarts) |
| LAN service | Plex was active and returned HTTP 200 locally. A scoped UFW rule restored Roku playback. | [Local access incident](incident-report.md#incident-a-local-plex-access-blocked-october-11-2026) |
| Remote service | A cellular client played 1080p with Direct Play and Plex Relay disabled. | [External playback](incident-report.md#incident-b-remote-access) |
| Playback recovery | Disabling HEVC output restored normal playback in the observed H.264 hardware transcode. | [Before and after](incident-report.md#controlled-configuration-change) |

**Storage scope.** The three drives provided **10 TB of nominal raw capacity** at migration. I saw the existing media after setup. I did not perform a complete pre/post checksum comparison. I intentionally left the old Plex database, preferences and watch history behind.

## Skills demonstrated

PC assembly, hardware fault isolation, motherboard replacement, Windows-to-Linux migration, disk identification, persistent NTFS mounts, headless Linux administration, SSH, SFTP, systemd, UFW, IPv4 NAT, incident investigation, change planning, validation and rollback considerations.

## Architecture

![LAN clients and a trusted admin workstation reach Linux Mint. Remote playback goes through UniFi to Plex on TCP 32400. The OS SSD is separate from three NTFS disks.](assets/architecture.svg)

The diagram shows the documented design. The [runbook](operations.md) describes the intended network boundaries and [verification record](verification.md) identifies which checks were completed.

<details>
<summary>Hardware at the October migration</summary>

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

</details>

## Troubleshooting

![Eight steps from parts inspection and motherboard replacement through Linux installation, storage detection, firewall correction and Roku playback.](assets/migration-workflow.svg)

**Why did the SSH tunnel work while the TV failed?** A local HTTP 200 and working tunnel established that Plex could respond. UFW lacked the client rule for TCP 32400. I added a rule scoped to the LAN and confirmed playback on the Roku.

**Was the replacement board failing?** The later green-screen incident improved after I disabled HEVC encoding while keeping hardware acceleration enabled. Output resolution also changed. The [incident report](incident-report.md#controlled-configuration-change) explains why a same-quality retest is still needed.

## Security and remaining work

SSH and Cockpit are intended for trusted management clients. The public case study omits the media catalog, accounts, live addresses and storage identifiers. [Security and privacy](SECURITY.md)

Open checks include repeat playback under matched conditions and restoring Plex state and media from independent backups. [Acceptance criteria](verification.md#remaining-checks)

## Documentation

- **Build** · [Hardware assembly](hardware-build.md) · [Storage migration](migration.md)
- **Operations** · [Administration runbook](operations.md) · [Incidents](incident-report.md) · [Verification](verification.md)
- **Portfolio** · [Project metadata](metadata.json) · [CWL-MAILU — Debian, Docker and email infrastructure](https://github.com/CWL-Christian/cwl-mailu)

## References and disclosure

[Upstream references](REFERENCES.md) · [Security and privacy](SECURITY.md)

I used AI for troubleshooting guidance and documentation. I assembled the hardware, configured the server and carried out the reported checks. This independent homelab project has no affiliation with Plex. The illustrations describe historical observations and do not display live status.
