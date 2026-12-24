# Removable Wardriving Enclosure — V3

**Status:** Proposed; power compatibility has not been validated. Do not purchase additional hardware until the power configuration is validated.

## Design requirements

- Hinged ABS enclosure, approximately 14 × 10 × 6 inches.
- Raspberry Pi 4B.
- Four MediaTek MT7612U Wi-Fi adapters.
- Eight RP-SMA bulkhead connections with quick-connect adapters.
- Four antenna connections per side.
- Rear USB connection for the GPS receiver.
- Passive ventilation and Raspberry Pi heatsink.
- Ignition-switched Bronco power for normal operation and automatic startup.
- Removable, externally charged battery for uninterrupted graceful shutdown.
- No cooling fan, external charging port or permanent vehicle power wiring.
- No custom circuitry or soldering.

## Proposed power configuration

Normal operation uses the Bronco's switched 12V outlet. A UPS/power controller must detect vehicle power loss, switch seamlessly to backup power, signal the Pi to shut down, and disconnect backup output after shutdown. It must restore power automatically when ignition returns. Both the Pi and powered hub should remain powered until Kismet has stopped. No permanent vehicle wiring is planned.



**Powered USB hub:** StarTech 5G4AIBS-USB-HUB-NA

- Four USB 3.0 data ports.
- 30W rated downstream power budget.
- 12V/3A power input.
- 5.5 × 2.1 mm center-positive barrel connector.
- Estimated cost: $29.

**Battery candidate:** RoyPow C86J Constant Voltage Enhanced Version

- 86.58Wh battery capacity.
- USB-C output supporting 5V/3A.
- Advertised regulated 12V DC output.
- Estimated cost: $111.
- Removable for external charging.

The battery outputs are candidates for backup power only. A compatible power controller and regulated vehicle supplies have not yet been selected; the battery alone does not establish seamless failover or ignition sensing.

## Operating workflow

1. Ignition on: boot the Pi and start GPSD and Kismet automatically.
2. Collect wireless observations and GPS data locally using the four external radios.
3. When trusted home Wi-Fi is connected through the Pi's onboard radio, synchronize pending collection data. Keep credentials private and retain failed or interrupted uploads for retry. No GPS geofencing is required.
4. Ignition off: switch to battery, stop synchronization safely, stop Kismet gracefully, preserve configuration, logs and pending uploads, flush filesystem writes, and shut down Linux.
5. Disconnect backup power after shutdown; restore power on the next ignition cycle. Shutdown never depends on network access or successful upload.

This is a proposed workflow, not an implemented or tested automation. Upload destination and controller hardware remain to be finalized.

## Temporary electronics test platform

Before building the ABS enclosure, mount the Pi, powered hub and four MT7612U adapters on a nonconductive plastic board using standoffs, reusable ties and short USB 3.0 extensions. Keep the GPS connected directly to the Pi and connect all four adapters to the externally powered hub. Attach antennas before operating the radios; support coax independently.

Start with the correct mains power supplies on a bench. For stationary vehicle testing, the existing 400W inverter may supply the Pi charger and hub power adapter, provided the actual combined load is within the Bronco outlet and inverter ratings. The inverter rating does not establish the outlet's available power. Manually shut down Linux before switching off vehicle power. This does not test automatic battery failover.

- [ ] Verify all four radios enumerate and support simultaneous monitor-mode capture and channel hopping.
- [ ] Verify GPS fixes and Kismet logging.
- [ ] Run for at least 60 minutes; monitor USB resets, temperature and undervoltage.
- [ ] Measure component footprint, cable clearance and actual power consumption.
- [ ] Perform the [stationary antenna suspension test](./antenna-mount.md#temporary-strap-suspension--december-23-2026).

Useful diagnostics: `lsusb`, `lsusb -t`, `iw dev`, `vcgencmd get_throttled`, `vcgencmd measure_temp`, and `sudo dmesg -w`. A throttling value of `0x0` is the desired baseline.

Keep exposed electronics protected against shorts and secure the platform; remove unvalidated overhead antenna mock-ups before driving.

## Outstanding verification

- [ ] Validate ignition sensing, automotive voltage protection, uninterrupted failover, shutdown signaling, output cutoff and automatic restart.
- [ ] Test trusted Wi-Fi synchronization, interrupted uploads and persistent queue recovery.

- [ ] Confirm simultaneous 5V/3A USB-C and regulated 12V/3A DC battery output.
- [ ] Confirm DC cable compatibility and connector polarity.
- [ ] Confirm the hub's available power under simultaneous operation of four MediaTek radios.
- [ ] Verify RF connector gender and polarity.
- [ ] Measure components before purchasing the enclosure.
- [ ] Test passive cooling under sustained operation.
- [ ] Measure actual power consumption and battery runtime.
- [ ] Verify USB stability during extended Kismet sessions.

## Design decisions

- The TP-Link UH720 is not currently owned or selected.
- The official Raspberry Pi USB hub was deprioritized due to its 15W external power budget.
- The Anker power bank remains an alternative if a suitable powered hub is identified.
- The standard, unregulated RoyPow battery is unsuitable for the proposed configuration.
- The StarTech and RoyPow configuration remains provisional pending compatibility verification.

## Estimated additional costs

| Component | Cost |
|---|---:|
| ABS enclosure | $30 |
| RP-SMA bulkhead pigtails | $24 |
| RP-SMA quick-connect adapters | $24 |
| GPS USB panel extension | $6 |
| USB 3.0 extensions | $12 |
| Mounting straps | $8 |
| Passive heatsink | $5 |
| StarTech powered hub | $29 |
| RoyPow battery | $111 |
| DC power cable | $10 |
| USB-C power cable | $5 |
| **Estimated total** | **$264** |

Estimates exclude existing electronics, antenna pods, vehicle mounting hardware, regulated vehicle supplies and the additional UPS/power controller. The $264 subtotal is not a complete revised power-system estimate. No additional hardware should be purchased until the power configuration is validated.
