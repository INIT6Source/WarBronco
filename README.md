# WarBronco

**Live fast. Always be wardriving.**

WarBronco is a mobile wireless research platform built into a Ford Bronco Wildtrak using a Raspberry Pi, Kismet and GPSD. It is a project by [Allow Some Deny All](https://allowsomedenyall.com).

![WarBronco wardriving setup and planned antenna upgrades](./HZDLZMlWoAAtSId.jpg)

## Hardware

| Component | Current baseline | Planned V3 |
| --- | --- | --- |
| Computer | Raspberry Pi 4B, Debian Trixie (64-bit) | Same |
| Wi-Fi radios | Two MediaTek MT7612U adapters | Four MT7612U adapters |
| GPS | u-blox VK-172 USB receiver | Same |
| Power | Vehicle power | Ignition-controlled power with battery backup |
| Enclosure | Existing setup | Removable ABS enclosure, passive cooling, eight RP-SMA connections |

Thank you to the WarBronco community for donating both [antenna pods](./docs/antenna-mount.md). AccelTex Solutions manufactured the antennas. The company did not provide or sponsor the donation.

## V4 mounting plans and partnerships

WarBronco V4 will use MOLLE panels in the rear cargo area of the two-door Bronco to secure the Raspberry Pi, two AccelTex antenna pods, wireless adapters, powered USB hub, GPS receiver and cabling. The goal is to keep equipment accessible, protect cables and preserve usable cargo space.

Dedicated dashboard mounts will hold the Pixel 4a 5G, Pixel 7a and Pixel 10 Pro XL in consistent positions across field tests while keeping the driver's view clear.

[Allow Some Deny All](https://allowsomedenyall.com) is **actively seeking hardware partners** for V4.

- **Computing equipment** — Raspberry Pi systems, mini PCs, storage and power management.
- **Networking equipment** — wireless adapters, antennas and powered USB hubs.
- **Vehicle mounting hardware** — rear cargo MOLLE panels, dashboard mounts and phone holders.

Partnership opportunities include illustrated installation guides, comparative field tests and demonstrations at automotive events and cybersecurity conferences.

## Exploratory hardware upgrades

A proposed [AsiaRF hardware evaluation](./docs/asiarf-evaluation.md) will assess newer MediaTek radios as a potential upgrade from MT7612U, including 6 GHz where supported. The Bronco's 400 W inverter and grounded 120 V AC outlet also allow consideration of mini PCs with expanded hardware interfaces. Neither the radio upgrade nor a host replacement is finalized; the existing V3 baseline remains unchanged.

## Planned automated operation

1. Bronco ignition supplies power and the Pi boots automatically.
2. GPSD and Kismet start collecting wireless observations locally.
3. Pending data synchronizes when the Pi's onboard Wi-Fi connects to the trusted home network.
4. When vehicle power is lost, a portable battery takes over without interruption.
5. Kismet stops gracefully; configuration, logs and pending uploads are preserved, filesystem writes are flushed, and Linux shuts down.
6. The power controller disconnects backup output after shutdown and restores power on the next ignition cycle.

Uploads are never required for shutdown. Failed or interrupted uploads remain queued locally. GPS is used for wireless discovery location data, not geofencing. The external radios remain dedicated to wardriving.

The power controller, synchronization service and upload destination are not yet finalized or validated.

## Portable Mini Wardriver

A separate [battery-powered Segfault Mini ESP32 Wardriver prototype](https://github.com/INIT6Source/Mini-Wardriver) supports extended wireless surveys independently of the primary Raspberry Pi platform. Its stacked enclosure and optional ignition-controlled power remain experimental.

## Hardware documentation

- [Portable Mini Wardriver](https://github.com/INIT6Source/Mini-Wardriver) — standalone companion project; hardware, enclosure, testing and future improvements.
- [AsiaRF evaluation plan](./docs/asiarf-evaluation.md) — candidate hardware, test methodology, deliverables and timeline.
- [Removable enclosure V3](./docs/removable-enclosure-v3.md) — proposed components, power architecture, operating workflow and validation checklist.
- [Antenna mounting notes](./docs/antenna-mount.md) — speaker-cavity placement, temporary cam buckle suspension and mounting constraints.
- [Nylon X-harness design](./docs/antenna-harness.md) — proposed level suspension beneath the rear roll cage.
- [Printable harness diagram](./docs/WarBronco-X-Harness-Nylon-Webbing.pdf).

The V3 hardware and harness remain provisional. Validate fit, retention, power compatibility and thermal performance before purchasing or installing additional components.

## Next steps — prototype validation

1. Assemble the [temporary electronics test platform](./docs/removable-enclosure-v3.md#temporary-electronics-test-platform) and validate four-radio operation, GPS, power and cooling.
2. Test [temporary cam buckle suspension](./docs/antenna-mount.md#temporary-strap-suspension--december-23-2026) while parked, without sewing the permanent harness.
3. Measure clearances and strap lengths with both pods level before fabricating the X-harness.
4. Validate the ignition-controlled backup power system before final enclosure assembly.

The temporary setups are not validated roadworthy installations. Ratchet clearance, harness retention and automatic power failover remain unverified.

## Kismet configuration

- GPSD on localhost, port 2947.
- WiGLE CSV-only logging in wardriving mode.
- Access point-only Wi-Fi tracking.
- Randomized channel hopping at five hops per second, split across radios.
- HT/VHT channel options disabled.
- Automatic recovery of failed data sources.
- Reduced packet and device metadata retention.
- Systemd startup under a non-root account.

### Planned configuration files

This repository documents the configuration baseline; it is not yet a complete installation package.

| File | Destination / purpose |
| --- | --- |
| `kismet_site.conf` | `/etc/kismet/kismet_site.conf` — radios, GPS, hopping and log prefix |
| `kismet_wardrive.conf` | `/etc/kismet/kismet_wardrive.conf` — survey mode and logging |
| `systemd/kismet.service.d/override.conf` | `/etc/systemd/system/kismet.service.d/override.conf` — service user and startup |

Optional boot-time log archival is not required. Reconcile the existing archival script's directory with the Kismet log prefix before deployment.

### Usage

Install Kismet and GPSD for your operating system. Back up existing configuration files and adjust radio interfaces (currently `wlan1` and `wlan2`), service account, group membership and writable log prefix (`/home/user/wardrive`).

To launch manually with the system service stopped:

```bash
kismet --override wardrive
```

After installing the service drop-in and verifying GPSD and capture permissions:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now kismet.service
systemctl status kismet.service
```

Restart Kismet if it was already running.

## Privacy and scope

Keep captured wireless data, GPS tracks, credentials and private network details out of the public repository. Use the platform for lawful passive wireless research. Compatibility with other hardware and Kismet versions has not been independently tested.

## References

- [Kismet configuration](https://www.kismetwireless.net/docs/readme/configuring/configfiles/)
- [Kismet wardriving mode](https://www.kismetwireless.net/docs/readme/configuring/wardrive/)
- [WiGLE](https://wigle.net/)
