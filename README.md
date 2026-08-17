# R36S V30 2603 DTB

Device Tree Blob (DTB) configuration for the **R36S V30 2603 (2025-11-18)**.

## Device

- **Model:** R36S
- **Hardware:** V30 2603
- **Date:** 2025-11-18
- **SoC:** Rockchip RK3326
- **Display:** 640 × 480
- **RAM:** 1 GB
- **PMIC:** RK817

## Background

This repository is based on the DTB files from:

**AeolusUX/R36S-DTB**  
https://github.com/AeolusUX/R36S-DTB

The original DTB works on many R36S variants, but it does not work
correctly with the **R36S V30 2603** hardware.

On this hardware revision, using the original DTB can result in:

- Gamepad / joypad not detected
- Analog stick not working
- Incorrect input configuration
- Other hardware compatibility issues

At the same time, some DTB configurations that correctly support the
V30 hardware may have problems with the gamepad configuration.

## Purpose

This repository was created to provide a modified DTB/DTS configuration
specifically for the **R36S V30 2603 (2025-11-18)**.

The configuration combines the required V30 hardware definitions with
the necessary gamepad / joypad input configuration.

The main goal is:

> **Keep the R36S V30 hardware working correctly while restoring
> gamepad and analog stick functionality.**

## ⚠️ Disclaimer

This DTB is intended specifically for **R36S V30 2603 (2025-11-18)**.

It may not be compatible with other R36S hardware revisions.

Always back up your original DTB before replacing it.

If the device fails to boot or hardware does not work correctly,
restore the original DTB.

## Credits

Original DTB source and reference:

**AeolusUX/R36S-DTB**  
https://github.com/AeolusUX/R36S-DTB

Thanks to **AeolusUX** and the R36S community for the original Device
Tree work.