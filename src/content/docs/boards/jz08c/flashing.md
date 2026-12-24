---
title: "JZ08C Flashing Guide: OpenStick Debian via EDL"
description: "How to flash OpenStick Debian Linux onto JZ08C (JZ08C_V50, JZ08C_V51, H807pro) MSM8916 portable routers using EDL mode and the 1-Click Installer."
---

Community members report that the standard OpenStick 1-Click installer works well on the **JZ08C** with one critical caveat regarding how you enter EDL mode.

---

## Flashing OpenStick Debian

1. **Back Up Calibration Partitions First**:
   * Always keep a full backup of your factory partitions (`modemst1`, `modemst2`, `fsg`, `fsc`) before modifying software. See [Safety & Backups](/getting-started/backup-safety/).
2. **Reboot Directly to EDL**:
   * Do **not** use the standard Fastboot pathway.
   * Put the device into EDL mode via ADB while running the stock Android OS:
     ```bash
     adb reboot edl
     ```
   :::note[Why Skip Fastboot?]
   Community testing on `JZ08C_V50` (`H807pro`) found that the stock bootloader appears stripped down and lacked `fastboot oem reboot-edl`, alongside Windows Fastboot driver detection issues. Rebooting directly via `adb reboot edl` works reliably with the installer.
   :::
3. **Run the Installer**:
   * Launch the [OpenStick 1-Click Installer](/getting-started/firmware-downloads/) and select the **HM-MIFIB** board target.
4. **Display Status**:
   * Standard OpenStick Debian boots and runs reliably. A custom devicetree or LCD driver configuration using the [JZ08C SPI Color LCD pin mappings](/boards/jz08c/pinouts/) is required to initialize the framebuffer on the color screen.

---

## Recovery If Bricked

If the device no longer boots into Android/ADB, use the hardware EDL test pins to re-enter Qualcomm `9008` mode and restore your backup:
- On **`JZ08C_V51`**, the confirmed EDL pins are **`boot`** and **`ip8`** (see [JZ08C Pinouts](/boards/jz08c/pinouts/#edl-recovery-pins-9008-mode)).
