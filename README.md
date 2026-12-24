# WarBronco

**Live fast. Always be wardriving.**

WarBronco is a Raspberry Pi-based mobile wireless research and wardriving platform built into a Ford Bronco Wildtrak. This repository documents the essential Kismet configuration used for passive wireless discovery, GPS integration, WiGLE logging, and automated operation.

A project by [Allow Some Deny All](https://allowsomedenyall.com).

## System Architecture

![WarBronco wardriving setup and planned antenna upgrades](./HZDLZMlWoAAtSId.jpg)

## Hardware baseline

- Raspberry Pi 4B running Debian Trixie (64-bit)
- Two MediaTek MT7612U wireless adapters using Linux kernel drivers
- u-blox VK-172 USB GPS receiver with GPSD
- Vehicle-powered operation

### AccelTex antenna mounts

The proposed [X-harness](./docs/antenna-harness.md) uses crossed nylon straps to hold each antenna pod level beneath the rear roll cage. The [printable diagram](./docs/WarBronco-X-Harness-Nylon-Webbing.pdf) shows how the straps attach to the ring under each pod. Fit and retention still need testing.

The [mounting notes](./docs/antenna-mount.md) document the temporary placement behind the rear speaker and why the original bracket did not fit the rear pillar.

### Removable wardriving enclosure — V3 (proposed)

The [V3 enclosure design](./docs/removable-enclosure-v3.md) documents a removable, battery-powered Raspberry Pi 4B system with four MediaTek radios, eight RP-SMA connections, passive cooling and externally charged battery. The proposed StarTech hub and RoyPow battery configuration has an estimated additional cost of $264 and remains provisional. Do not purchase additional hardware until power compatibility is validated. The existing hardware baseline above is unchanged.

## Configuration

- GPSD on localhost, port 2947
- WiGLE CSV-only logging in wardriving mode
- Access point-only Wi-Fi tracking
- Channel hopping at five hops per second, split across radios and randomized
- HT/VHT channel options disabled
- Automatic recovery of failed data sources
- Reduced packet and device metadata retention
- Kismet launched through systemd under a non-root account

## Configuration files

The following files are planned for publication; this README describes the supplied configuration baseline, not a complete installation package yet.

| File | Destination / purpose |
| --- | --- |
| `kismet_site.conf` | `/etc/kismet/kismet_site.conf` — local radios, GPS, hopping and log prefix |
| `kismet_wardrive.conf` | `/etc/kismet/kismet_wardrive.conf` — survey mode and logging |
| `systemd/kismet.service.d/override.conf` | `/etc/systemd/system/kismet.service.d/override.conf` — service user and wardriving startup |

Optional boot-time log archival is not required for wardriving. The existing archival script targets a different directory from the current Kismet log prefix and should be reconciled before deployment.

## Usage

Install Kismet and GPSD using the appropriate packages for your operating system. Back up existing configuration files before replacing them. Adjust radio interface names (the baseline uses `wlan1` and `wlan2`), the service account, group membership, and writable log prefix (`/home/user/wardrive`) for your system.

To launch Kismet manually in wardriving mode, with the system service stopped:

```bash
kismet --override wardrive
```

After installing the service drop-in and confirming GPSD and capture permissions are configured:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now kismet.service
systemctl status kismet.service
```

If Kismet was already running, restart it to apply the new configuration.

## Scope and privacy

This repository covers the configuration baseline and selected hardware designs. Captured wireless data, GPS tracks, credentials, and private network information are not intended for publication. Use the platform for lawful passive wireless research and comply with applicable local laws.

The configuration is based on the WarBronco build; compatibility with other hardware and Kismet versions has not been independently tested.

## References

- [Kismet configuration files](https://www.kismetwireless.net/docs/readme/configuring/configfiles/)
- [Kismet wardriving mode](https://www.kismetwireless.net/docs/readme/configuring/wardrive/)
- [WiGLE](https://wigle.net/)

**Live fast. Always be wardriving.**
