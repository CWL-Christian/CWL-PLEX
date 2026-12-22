# References and further reading

This list connects the historical build to official documentation for replication. It is a curated reference set, not a claim that every page was consulted during October 2026. Some product controls may change over time.

## Operating system and storage

- [Linux Mint installation guide](https://linuxmint-installation-guide.readthedocs.io/en/latest/) — bootable media, disk selection and installation.
- [Linux Mint partitioning](https://linuxmint-installation-guide.readthedocs.io/en/latest/partitioning.html) — understand partitions before selecting a target.
- [Ubuntu ntfs-3g manual](https://manpages.ubuntu.com/manpages/noble/man8/mount.ntfs-3g.8.html) — NTFS mounting and ownership masks.
- [Ubuntu fstab manual](https://manpages.ubuntu.com/manpages/noble/man5/fstab.5.html) — persistent mount syntax and filesystem identifiers.
- [Cockpit installation and setup](https://cockpit-project.org/running.html) — administration UI.

## Plex deployment and client access

- [Plex installation](https://support.plex.tv/articles/200288586-installation/) — Linux installation and initial setup.
- [Plex quick-start](https://support.plex.tv/articles/200264746-quick-start-step-by-step-guides/) — libraries and playback.
- [Opening Plex Web](https://support.plex.tv/articles/200288666-opening-plex-web-app/) — local access and SSH tunneling.
- [Plex firewall ports](https://support.plex.tv/articles/201543147-what-network-ports-do-i-need-to-allow-through-my-firewall/) — TCP 32400 and additional local-only services.
- [Plex client connection troubleshooting](https://support.plex.tv/articles/204604227-why-can-t-the-plex-app-find-or-connect-to-my-plex-media-server/) — verification when clients cannot connect.

## Remote access and transcoding

- [Setting up remote access](https://support.plex.tv/articles/200289506-remote-access/) — port mapping.
- [Troubleshooting remote access](https://support.plex.tv/articles/200931138-troubleshooting-remote-access/) — external connection tests.
- [Remote personal media playback requirements](https://support.plex.tv/articles/requirements-for-remote-playback-of-personal-media/) — current account requirements.
- [Hardware-accelerated streaming](https://support.plex.tv/articles/115002178853-using-hardware-accelerated-streaming/) — media codec acceleration and constraints.
- [Plex network settings](https://support.plex.tv/articles/200430283-network/) — connectivity and security configuration.

Local manuals worth consulting: man lsblk, man findmnt, man systemctl, man journalctl, man ssh, man sftp, man ufw.

[Return to project](README.md)
