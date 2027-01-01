# Installation and software notes

The existing host runs Debian Trixie (64-bit) on a Raspberry Pi 4B. This page documents the baseline. The V4 installation guide will follow physical fit and power tests.

## Before changing hardware

- Record the operating system, kernel, firmware, Kismet version and connected equipment.
- Back up local settings and confirm that the service account can write to its private log directory.
- Check GPSD status and verify that the recorded time is correct. Keep location data private.
- Review [power requirements](power-management.md) and [mounting constraints](hardware.md) before evaluating new hardware.

## Software baseline

The Pi uses GPSD locally on port 2947 and runs Kismet under a non-root service account. The intended output is WiGLE CSV with access point observations only. Review actual output and retention settings before each evaluation.

Consult the [Kismet configuration reference](https://www.kismetwireless.net/docs/readme/configuring/configfiles/) for the installed release. This repository does not distribute service files, credentials or raw logs.

## After installation

With the vehicle parked, check cable strain, controls, ventilation and access to the rear hatch. Record startup behavior and confirm that a manual SSH shutdown from a laptop before vehicle power is removed preserves local files. Unplug the system when not in use. Track remaining checks in the [roadmap](../ROADMAP.md).
