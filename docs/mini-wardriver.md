# WarBronco: Building a Portable Mini Wardriver

December 24, 2026

As part of WarBronco, I wanted a compact, self-contained wardriving device that could operate independently of the larger Raspberry Pi platform. The goal was an inexpensive, portable, low-power device for extended sessions.

## Hardware

- Segfault Mini ESP32 Wardriver
- MicroSD card
- Hot glue
- Two U.FL laptop Wi-Fi antennas
- Two miniature transparent plastic storage containers
- Repurposed portable USB battery pack
- USB-C cable
- Double-sided adhesive tape

## Enclosure design

The two stacked containers separate the wireless hardware from the power supply. The upper compartment houses the Mini Wardriver and two antennas secured to the underside of the lid with double-sided tape. A drilled opening between the compartments routes the USB-C cable. The plastic enclosure avoids the shielding associated with metal enclosures.

The lower compartment houses a portable battery pack removed from its original casing. USB-C is accessible for powering the wardriver or charging the battery, and the transparent container keeps the battery's LED indicators visible.

Removing the original battery enclosure introduces electrical, mechanical and thermal risks. This is an experimental prototype, not a validated vehicle installation. Use an intact, protected battery pack for subsequent testing; avoid unattended operation of exposed battery electronics and secure the enclosure away from airbags and direct heat.

## Design objectives

Unlike the primary WarBronco platform, this device prioritizes portability, simplicity and low power consumption. Independent battery power enables extended stationary wireless surveys without running the vehicle. The compact footprint makes the device easy to remove or relocate.

## Initial testing

I ran the device overnight without apparent issues. It didn't catch fire, which was good enough for this particular iteration. However, an overnight run does not establish electrical or thermal safety. Runtime, capture performance and thermal behavior have not been quantified.

## Future improvements

- Rubber cable passthrough grommets
- Improved cable management and electronics mounting
- Intact, protected battery pack
- Improved thermal management and secure vehicle mounting
- Optional ignition-controlled vehicle power

I may redesign the enclosure to allow the device to power on and off with the Bronco. However, retaining independent battery power remains appealing for extended wardriving sessions. The final power architecture has not been selected.

## Final thoughts

Not every wardriving platform needs multiple wireless adapters, high-gain antennas or a dedicated Linux host. Sometimes an ESP32, a battery pack and a couple of plastic containers are enough to build a useful prototype.

**Function over form. At least for now.**
