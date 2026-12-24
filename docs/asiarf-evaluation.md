# Proposed AsiaRF hardware evaluation

Status: exploratory; product selection, hardware receipt and testing are pending. No sponsorship or compatibility is confirmed.

## Evaluation environment

- Raspberry Pi 4 Model B; Debian Trixie (64-bit), Linux 6.18.50 (verify at test time).
- USB 2.0/3.0, GPIO and Ethernet; Kismet.
- Existing MT7612U adapters are the comparison baseline.
- The Bronco's 400 W inverter and grounded 120 V AC outlet allow alternative hosts, including mini PCs with additional interfaces. Verify power budget, ignition behavior and graceful shutdown compatibility before changing hosts.

## Candidate hardware

Request engineering recommendations for one AsiaRF product initially, preferably MT7925 or MT7921AU-based, with USB 3.0, external antenna connections, native Linux drivers, reliable Kismet monitor mode, and 2.4/5 GHz support; 6 GHz is desirable. Confirm actual chipset, interface, firmware, regulatory channel coverage and antenna requirements with the vendor. Chipset family alone does not establish USB or tri-band support. OEM, development or unreleased hardware may be considered subject to availability and publication permissions. The goal is a potential upgrade path from MT7612U, not a committed replacement.

## Test plan

Conduct controlled wireless tests only on owned or authorized networks. Evaluate:

- Native Linux driver and firmware compatibility, monitor mode and Kismet integration.
- Supported bands, channel coverage, channel hopping reliability and passive discovery performance.
- Extended operational stability, power consumption and thermal behavior.
- USB connectivity and recovery following interruptions.
- Comparative performance against MT7612U adapters under matched test conditions where practical; record host, kernel, firmware, Kismet version, antenna configuration and test duration.

Use suitable antennas for each tested band; existing dual-band antennas are not assumed suitable for 6 GHz. Keep private network identifiers and captured data out of public documentation.

## Deliverables and timeline

Target approximately four weeks after receipt: initial integration, controlled tests, extended operation and documentation. Publish independent technical documentation covering hardware specifications, installation and configuration, methodology, comparative results, limitations and integration recommendations. Provide direct engineering feedback on driver, firmware and hardware issues. Optional dissemination includes a YouTube video, social media posts or a blog article. Confirm disclosure and publication terms before evaluating unreleased hardware.
