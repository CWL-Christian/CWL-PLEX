# Security and privacy

[Project overview](README.md) · [Network runbook](operations.md#5-network-and-firewall) · [Verification](verification.md)

Woodserver is a personal system. This repository documents historical observations and examples. The diagrams and sample rules do not describe a live firewall audit.

## Access boundaries

| Service | Intended access | Evidence boundary |
|---|---|---|
| SSH and SFTP on TCP 22 | Trusted administration clients | SSH and local forwarding worked during migration. |
| Cockpit on TCP 9090 | Trusted administration clients | Routine reboots via the Cockpit terminal confirmed management access. External isolation has no separate test record here. |
| Plex on TCP 32400 | Approved LAN clients and authorized remote playback through the gateway | A scoped LAN firewall change and a separate remote playback test are documented. |

Keep management ports and file shares off the public internet. Review gateway forwarding and host firewall rules together. Treat the example subnet in the runbook as a placeholder. Confirm mounts and media access before allowing automated library cleanup.

## Publishing evidence

- Keep original logs, media files, the application database, preferences, backups and diagnostic archives outside this repository.
- Remove tokens, account names, device and server identifiers, IP addresses, volume UUIDs, serial numbers, media titles, paths that identify people, artwork and location metadata.
- Prefer a short transcription of relevant fields. Inspect exported images and the staged diff before publishing. Ignore patterns only reduce accidental additions.
- If a credential is exposed, revoke or rotate it first. Review repository history and any published copies.

## Reporting a concern

Do not share credentials, private addresses or personal media in a public issue. Use a private reporting channel with the repository owner for sensitive details. Limit reports to the public material and avoid testing personal infrastructure.
