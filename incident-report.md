# Operational troubleshooting — Woodserver

## Incident A: Local Plex access blocked (October 11, 2026)

**Symptoms:** Plex Web worked locally and through an SSH tunnel, but direct LAN access and Roku failed.

**Isolation:** Local HTTP returned 200 and systemd showed Plex running. UFW listed OpenSSH and TCP 9090 but not Plex TCP 32400. This identified a host-firewall access gap, not a disk or Plex installation failure.

**Corrective action:** Added a source-scoped LAN rule allowing TCP 32400. No Plex reinstallation or drive reformat was needed.

**Verification:** The operator confirmed Roku playback and visible media after the correction.

## Incident B: Remote access

November and December 2026

Goal: stream existing media to authorized clients outside the home network using UniFi gateway port forwarding and UFW.

- November: 1080p playback over cellular confirmed with Plex Relay disabled. Dashboard showed Direct Play and approximately 3 Mbps for the tested stream, despite a 20 Mbps client quality ceiling.
- The remote-access status page initially disagreed with successful playback; an external LG client also experienced reachability or playback problems.
- December: the operator reported the remote-access page now indicated accessibility from outside the network. Remote connectivity was functional in the observed tests.
- The reason the reachability status changed is not conclusively established. Do not attribute it to a router, certificate or DNS change without evidence.

**Lesson:** A status check and a successful end-to-end stream test are different forms of evidence. Compare client, network and server observations before widening firewall rules.

## Incident C: Green-screen playback and hangs (December 12, 2026)

**Symptoms:** Green video, buffering, hanging and intermittent episode skipping; reproduced on TV and phone.

**Hypotheses:** Aging motherboard/CPU, source files, subtitles, client compatibility, network performance, and the hardware transcoding path. Hardware failure had not been substantiated.

![Before and after Plex hardware transcoding: HEVC playback instability, disable HEVC output, H.264 output with normal playback reported.](assets/playback-recovery.svg)

### Controlled configuration change

Dashboard evidence showed a 1080p HEVC Main 10 source being hardware-decoded and hardware-reencoded to HEVC at 480p. Lowering resolution had not reliably prevented trouble. Rather than replace the motherboard or CPU, the investigation identified experimental HEVC video encoding as a variable to isolate.

The Plex setting for HEVC video encoding was set to Never, retaining hardware decoding and encoding capabilities for supported formats. A subsequent dashboard showed hardware H.264 transcoding, and the operator reported normal playback.

| Test | Before | After |
|---|---|---|
| Source family | 1080p HEVC Main 10 | 1080p HEVC Main 10 |
| Output in observed sample | 480p HEVC (hw) | 1080p H.264 (hw) |
| Playback observation | Green picture, stalls/buffering | Normal playback reported |
| Hardware replacement | None | None |

The output resolution also differed between observations. The evidence establishes a useful workaround and a likely affected encoding path, not a definitive diagnosis of Plex, driver, firmware or silicon failure. This was not a controlled performance benchmark.

### Remaining tests

- Replay the original problematic files at the same quality with identical client/subtitle settings; record dashboard codec path.
- Check multiple consecutive episodes, autoplay and seeking. Episode-skipping resolution remains unverified.
- Compare Direct Play versus transcode and repeat on another client.
- If symptoms return, collect relevant sanitized logs and distinguish media-file faults, drive health, decoding, encoding, client and network issues before spending money on replacement hardware.

## Outcome

A working Linux deployment and remote stream were verified, with a configuration workaround for the reproduced green-screen symptom. Full long-duration stability, checksum validation and backup restoration are separate objectives.

[Return to project](README.md) · [Verification matrix](verification.md)
