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
- Removable battery charged externally.
- No cooling fan, external charging port or permanent vehicle power wiring.
- No custom circuitry or soldering.

## Proposed power configuration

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

The proposed configuration powers the Raspberry Pi directly through USB-C and the powered USB hub through a conventional DC cable, eliminating the need for a separate voltage converter, subject to verification.

## Outstanding verification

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

Estimates exclude existing electronics, antenna pods and vehicle mounting hardware. No additional hardware should be purchased until the power configuration is validated.
