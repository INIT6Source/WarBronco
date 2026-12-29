# Power management

**Status — proposed and unvalidated.** The Bronco has a switched 12 V outlet and a factory 400 W inverter with a 120 V AC outlet. The inverter also makes an AC-powered mini PC a candidate for comparison.

## Loads and constraints

The StarTech 5G4AIBS-USB-HUB-NA has a 12 V, 3 A input and a 30 W downstream power budget. A Pi-only backup supply leaves the hub unprotected. The design goal is to keep both available until logging stops.

## December 2026 findings

| Candidate | Finding | Decision |
| --- | --- | --- |
| RoyPow C86J | Simultaneous 5 V and 12 V outputs, but no uninterrupted pass-through, automatic activation or external output control. | Ruled out as a standalone automatic UPS. |
| Geekworm X728 V2.5 | Requires a regulated 5 V, 4 A input and cannot directly supply the 12 V hub. The manufacturer advised against automotive use because of electrical and temperature risks. | Excluded from the vehicle design. |

## Acceptance criteria for a future system

1. Vehicle power starts the computer and peripherals without manual intervention.
2. Loss of vehicle power triggers backup operation and a shutdown signal without resetting the host or hub.
3. Logging stops, pending data stays local and the operating system shuts down cleanly. Network access is optional.
4. Backup output turns off after shutdown. Returning vehicle power starts a new session.
5. Document full-load behavior, shutdown time, restart behavior and any failures, including power returning during shutdown.

No controller or battery has been selected. Record observed results separately from manufacturer specifications.
