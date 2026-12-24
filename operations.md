# Build and administration runbook

This is a sanitized reconstruction of the build approach with additional safety checks for future use. It is **not** a copy of the production configuration. Check distribution/package versions and upstream documentation before applying changes.

## 1. Install and protect storage

- Back up and restore-test critical data. Record source drive models, capacities, partition labels, filesystem identifiers and file inventory privately.
- On Windows, shut down cleanly (no hibernation/Fast Startup). Address filesystem errors in Windows first.
- Follow the [Linux Mint installation guide](https://linuxmint-installation-guide.readthedocs.io/en/latest/). Physically disconnect media drives before installing to the independently identified OS SSD. Confirm the selected installation target; do not choose a media disk.
- Reconnect HDDs only when powered down. Inspect detection and mount state rather than formatting.

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,LABEL,UUID,MOUNTPOINTS
findmnt
```

When a drive is missing, stop migration work on the affected volume; check firmware detection and cables with power off, then rerun inventory. Do not force mount an unclean NTFS filesystem. Consult the NTFS driver manual.

## 2. Headless administration

Install updates and local administration packages where supported by the selected release. Establish SSH key-based access and verify login before tightening authentication or firewall rules.

```bash
sudo apt update
sudo apt install openssh-server cockpit ntfs-3g
sudo systemctl enable --now ssh cockpit.socket
systemctl status ssh --no-pager
```

Examples (documentation-only address; replace with your own):

| Function | Endpoint |
|---|---|
| SSH shell | ssh admin@192.0.2.10 |
| SFTP file management | sftp://admin@192.0.2.10 |
| Cockpit administration | https://192.0.2.10:9090 |
| Plex Web | http://192.0.2.10:32400/web |

Restrict SSH and Cockpit to trusted management clients. Confirm working access before applying new rules; do not forward either service from the internet. Use key authentication, appropriate firewall policy and updates.

## 3. Persistent NTFS mounts

Identify the actual filesystem UUIDs on your own system. Stop Plex if running and close open file handles before unmounting desktop-mounted volumes. Verify paths and capitalization. Do not use forced unmounts on active files.

```bash
sudo mkdir -p /mnt/media/media{1,2,3}
sudo cp -a /etc/fstab /etc/fstab.pre-plex
id
sudoedit /etc/fstab
```

Illustrative fstab pattern from the original plan. Replace each placeholder and adjust UID/GID for your own access policy. Do not paste these example identifiers literally; replace existing entries for the same filesystem rather than adding duplicates.

```fstab
UUID=REPLACE_MEDIA1 /mnt/media/media1 ntfs-3g rw,uid=1000,gid=1000,umask=022,nofail,x-systemd.device-timeout=30s 0 0
UUID=REPLACE_MEDIA2 /mnt/media/media2 ntfs-3g rw,uid=1000,gid=1000,umask=022,nofail,x-systemd.device-timeout=30s 0 0
UUID=REPLACE_MEDIA3 /mnt/media/media3 ntfs-3g rw,uid=1000,gid=1000,umask=022,nofail,x-systemd.device-timeout=30s 0 0
```

The historical plan used a permissive read mask so Plex could traverse directories. For a stricter deployment, use a dedicated media group and mount permissions that allow Plex read/traverse access without broad local access. NTFS mount options determine Linux-side ownership and permissions; changing POSIX ownership on the mount alone may not persist.

```bash
sudo systemctl daemon-reload
sudo mount -a
for p in /mnt/media/media{1,2,3}; do
  findmnt --mountpoint "$p" || { echo "Missing mount: $p"; exit 1; }
  ls -lah "$p"
done
```

Inspect the output and media before proceeding. nofail avoids a missing disk making the host unbootable but allows Plex to start with a missing volume. Consider explicit mount dependencies for Plex after testing the failure behavior. Disable automatic trash emptying and media deletion; verify mount availability before library scans. These are preventive measures, not a claimed implemented dependency.

## 4. Native Plex service

Obtain the current appropriate amd64 Debian package from Plex's official downloads and follow its Linux installation guide. Example (substitute the verified local package filename):

```bash
sudo apt install ./plexmediaserver-VERSION_amd64.deb
sudo systemctl enable --now plexmediaserver
systemctl status plexmediaserver --no-pager
curl -I http://127.0.0.1:32400/web/index.html
sudo ss -lntp
```

With the package installed, verify that its service account can read the mounted media and traverse the directories. Do not recursively change all media permissions blindly. For initial setup from your workstation:

```bash
ssh -L 8888:127.0.0.1:32400 -N admin@192.0.2.10
```

Keep the SSH connection open and visit http://127.0.0.1:8888/web/index.html. The idle terminal is normal when using -N. Claim the new server and configure libraries pointing to the corresponding mounted folders, scan them, and test playback.

## 5. Network and firewall

- TCP 22: SSH/SFTP, management network only.
- TCP 9090: Cockpit HTTPS, management network only.
- TCP 32400: Plex service and web access; permit approved client networks.
- Do not expose raw media shares or administrative ports over the WAN.

Example using RFC 5737 documentation network; replace with an approved client subnet:

```bash
sudo ufw status numbered
sudo ufw allow from 192.0.2.0/24 to any port 32400 proto tcp
sudo ufw status numbered
```

If remote access is required, configure a destination-specific TCP forwarding rule at the gateway, matched by the host firewall; the destination service is TCP 32400. Review Plex's remote-playback requirements and security guidance before enabling exposure. Limit services, prefer secure client connections, and test from a different network. Relay disabled was part of the successful historical direct-streaming test, not a universal requirement.

## 6. Validation checklist

Use a fresh copy for each deployment. For Woodserver’s observed behavior during routine reboots, see [headless restarts](verification.md#headless-restarts).

- [ ] All expected UUIDs match the recorded pre-change storage inventory.
- [ ] After a host reboot, confirm that media volumes mount and Plex starts without a desktop login.
- [ ] Plex can read representative files from each drive.
- [ ] Service is enabled, active and responding locally.
- [ ] Direct LAN access and a real client can play media.
- [ ] External access (if intentionally enabled) works over cellular; compare Plex Dashboard with the reachability indicator.
- [ ] Test representative direct-play and transcoded content; verify codecs and hardware acceleration.
- [ ] Backup and restore Plex state and important media separately; keep an independent verified copy.
- [ ] Save a sanitized record of results, rollback and outstanding risks.

[Return to project](README.md) · [Verification matrix](verification.md) · [Troubleshooting case study](incident-report.md)
