# WarBronco

**Live fast. Always be wardriving.**

[Allow Some Deny All](https://allowsomedenyall.com) built WarBronco into a two-door 2024 Ford Bronco Wildtrak to study how computing hardware, wireless radios and vehicle mounting choices perform on the road.

![WarBronco system overview from an earlier build](assets/images/warbronco-overview.jpg)

## What is wardriving?

Wardriving is the practice of mapping wireless networks while traveling. WarBronco records observations from public wireless broadcasts without connecting to networks or collecting private communications. The project publishes aggregate findings and [privacy practices](docs/ethics.md).

## Field results

Over one weekend in December 2026, the project recorded **15,125 total discoveries**, including **11,268 Wi-Fi networks new to [WiGLE](https://wigle.net/)**. These figures cover multiple devices and predate V4. They provide a reference point for the project, not a benchmark for a single radio.

[How we compare hardware](docs/field-testing.md) · [Project history](CHANGELOG.md)

## Current build

| Component | Field setup |
| --- | --- |
| Computer | Raspberry Pi 4B running 64-bit Debian Trixie |
| Wireless | Two MediaTek MT7612U USB adapters in the documented Pi baseline |
| Location | u-blox VK-172 USB GPS receiver and GPSD |
| Power | Bronco's built-in 400W inverter; manual SSH shutdown before power removal |
| Software | [Kismet](https://www.kismetwireless.net/) with WiGLE CSV logging |
| Independent recorders | Google Pixel 4a 5G, Pixel 7a and Pixel 10 Pro XL |
| Portable recorder | [Mini Wardriver](https://github.com/INIT6Source/Mini-Wardriver), a battery-powered ESP32 device that operates independently of the Raspberry Pi |

## V4 plans

The next build will mount one AccelTex antenna pod on each side of the rear cargo area. MOLLE panels will also carry the Raspberry Pi, powered USB hub, four wireless adapters, GPS receiver and cabling. Dedicated dashboard mounts will give each phone a consistent position across tests.

The first checks will cover equipment retention, rear speaker and hatch clearance, driver visibility and usable cargo space. See the [V4 roadmap](ROADMAP.md) for milestones and longer-term goals.

## Power management

The Raspberry Pi and powered USB hub will use the Bronco's built-in 400W inverter. The Raspberry Pi boots when power is supplied. During wardriving runs, a laptop will be used to connect to the Raspberry Pi over SSH and execute `sudo shutdown -h now` before turning off the vehicle. Power will be removed only after shutdown completes, and the system will be unplugged when not in use. No UPS, battery backup or automatic battery cutover is planned for V4. The independent Mini Wardriver retains its own battery-powered design.

## Hardware partnerships

**Allow Some Deny All is seeking partners for V4** in three areas.

- **Computing** — Raspberry Pi systems, mini PCs and storage.
- **Networking** — wireless adapters, antennas and powered USB hubs.
- **Vehicle mounting** — two-door Bronco cargo MOLLE panels, dashboard mounts and phone holders.

[Explore partnership opportunities](docs/partnerships.md) for illustrated installation guides, field comparisons and event demonstrations.

Community members donated both AccelTex antenna pods. AccelTex Solutions manufactured them and did not sponsor the donation.

## Build documentation

- [Hardware inventory and mounting requirements](docs/hardware.md)
- [Power management and research findings](docs/power-management.md)
- [Installation and software notes](docs/installation.md)
- [Field testing and reporting](docs/field-testing.md)
- [Research ethics and privacy](docs/ethics.md)

## Related projects

- [WarScope](https://github.com/INIT6Source/WarScope) analyzes WiGLE uploads and compares sessions.
- [Mini Wardriver](https://github.com/INIT6Source/Mini-Wardriver) documents a portable, battery-powered ESP32 build.
- [Wardriving Devices](https://github.com/INIT6Source/Wardriving-Devices) compares hardware options for different budgets.

## About Allow Some Deny All

[Allow Some Deny All](https://allowsomedenyall.com) is Brock Warner’s cybersecurity education project. WarBronco brings that work to automotive and cybersecurity communities through public build notes, field reports and demonstrations.
