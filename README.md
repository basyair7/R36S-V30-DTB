# R36S V30 DTB

Device Tree Blob (DTB) files and related Device Tree Source (DTS) modifications
for the **R36S V30 2603** handheld console.

This repository is intended to provide DTB/DTS files for R36S V30 hardware,
especially for systems where the standard R36S DTB causes problems with
the display, gamepad/joypad, or other hardware components.

---

## ⚠️ Disclaimer

> **USE AT YOUR OWN RISK**

A wrong DTB can cause hardware components to stop working correctly.

Possible symptoms include:

- Black screen
- Boot failure
- Boot loop
- Gamepad/joystick not detected
- Incorrect button mapping
- Incorrect LCD configuration
- Audio problems
- Battery information not detected
- SD card problems
- Other hardware-related issues

**Always make a backup of your original DTB before replacing it.**

If the device does not boot after changing the DTB, restore the original
DTB from the BOOT partition.

---

## 🎮 Device

Tested for:

- **R36S V30 (2603 2025-11-18)**
- Rockchip **RK3326**
- 640 × 480 LCD
- 1 GB RAM
- RK817 PMIC
- R36S-style gamepad / joystick

The files in this repository are primarily intended for **V30 hardware**.

They may **not** be compatible with every R36S revision.

---