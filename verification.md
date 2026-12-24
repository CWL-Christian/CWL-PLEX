# Woodserver verification matrix

[Project overview](README.md) · [Operational checklist](operations.md#6-validation-checklist) · [Privacy policy](SECURITY.md)

**Evidence reviewed December 24, 2026.** Dates below describe the original observations. No new measurements were taken during this documentation update.

## Recorded outcomes

| Period | Check and method | Observation | Evidence and limitation |
|---|---|---|---|
| Original build | Inspect the socket after no POST | Bent contacts found. System worked after board replacement. | [Firsthand account](hardware-build.md#remediation). No POST codes or electrical isolation log. |
| Oct 11 | Compare the first and final `lsblk` inventories | Two media disks initially visible, three after rechecking detection. Final sizes were 1.8, 3.6 and 3.6 TiB. | [Reconstructed inventory](migration.md#sanitized-inventory-evidence). Cause of the missing drive remains unknown. |
| Oct 11 | Check NTFS mounts and browse the library | Three volumes mounted at fixed paths. Existing media reported visible. | [Migration record](migration.md#what-happened). No full file manifest or checksum comparison. |
| Oct 11 | Connect from the workstation | Corrected the SSH login and opened Plex Web through a local tunnel. | [Access record](migration.md#what-happened). SFTP and Cockpit were configured. Later Cockpit use is documented below. A separate SFTP test is undocumented. |
| Oct 11 | Check systemd and request `/web/index.html` over loopback | Service enabled and active. HTTP 200 and HTML returned. | [Local checks](migration.md#sanitized-inventory-evidence). A local response establishes only the local path. |
| Oct 11 | Compare LAN playback before and after changing UFW | SSH tunnel worked first. Roku playback worked after allowing TCP 32400 from the LAN. | [Incident A](incident-report.md#incident-a-local-plex-access-blocked-october-11-2026). Rule summary only. |
| November | Play over cellular with Relay disabled | 1080p Direct Play at about 3 Mbps with a 20 Mbps quality ceiling. | [Incident B](incident-report.md#incident-b-remote-access). One observed stream. |
| December | Compare external availability with the status page | The server later reported external accessibility. | [Incident B](incident-report.md#incident-b-remote-access). Cause of the status change remains unknown. |
| Dec 12 | Compare hardware encoding paths | Green video and stalls with 480p HEVC output. Normal playback reported with 1080p H.264 output. | [Incident C](incident-report.md#controlled-configuration-change). Resolution also changed. This is a workaround. |

## Headless restarts

**Confirmed in routine use · reported December 24, 2026.** I reboot Woodserver from the Cockpit terminal. The media volumes mount automatically and Plex starts on its own. I do not need to open a desktop session, remount the drives or start Plex manually.

This observation covers normal reboots. The record does not include a post-boot filesystem ID comparison or a separate read test under the Plex account on each disk.

## Remaining checks

| Pending test | What would count as a pass |
|---|---|
| Playback stability | Repeat the same scene with the same client, quality, subtitles and network. Record output codec, resolution, duration, seeking and autoplay across episodes. Report any remaining failures. |
| Application recovery | Restore a separate backup of Plex state into an isolated test instance. Verify library mappings and expected settings without replacing the active server. |
| Media recovery | Restore selected files from an independent backup to a separate directory. Compare hashes to a known manifest and test playback. State the sample size and recovery time. |

Record new tests with their actual date, method, observed result and limits. A current sample cannot establish the integrity of every file at the original migration. Keep identifiers and filenames in private notes.
