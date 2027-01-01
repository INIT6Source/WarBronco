# Power management

The Bronco has a switched 12 V outlet and a factory 400 W inverter with a 120 V AC outlet. V4 will use the inverter to power the Raspberry Pi and powered USB hub. The inverter also makes an AC-powered mini PC a candidate for comparison.

## Loads and constraints

The StarTech 5G4AIBS-USB-HUB-NA has a 12 V, 3 A input and a 30 W downstream power budget. Use appropriate power supplies for the Pi and hub.

## Startup and shutdown

The Raspberry Pi boots when power is supplied. At the end of a wardriving run, while parked and before turning off vehicle power, connect to the Pi from a laptop over SSH and execute:

```sh
sudo shutdown -h now
```

Wait for the operating system to finish shutting down before removing power. Unplug the system when not in use. No battery backup, automatic battery cutover or UPS-based shutdown is planned for the Pi and hub. Unexpected power loss may interrupt logging or corrupt local files.

## Validation

Confirm startup, SSH access, clean shutdown, preservation of local logs and full-load power stability during V4 testing. These checks remain unvalidated.

Earlier backup power research is retained in Git history.
