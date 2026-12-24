---
title: "JZ08C Troubleshooting: Fastboot, Color LCD & LEDs"
description: "Known quirks and community troubleshooting notes for JZ08C (JZ08C_V50, JZ08C_V51, H807pro) Qualcomm MSM8916 portable routers running OpenStick Debian."
---

Known quirks reported by community members when running OpenStick Debian on **JZ08C** boards:

---

## 1. Fastboot Route & `fastboot oem reboot-edl` Not Available

On `JZ08C_V50` (`H807pro`), community member *Marc Khuong* reported:
- Windows Fastboot driver detection failed to recognize the device.
- The stock bootloader did not support `fastboot oem reboot-edl`.

**Workaround**: Boot directly into EDL mode from stock Android using:

```bash
adb reboot edl
```

Then run the OpenStick 1-Click installer with the **HM-MIFIB** target (see [JZ08C Flashing Guide](/boards/jz08c/flashing/)).

---

## 2. Color SPI LCD Requires Custom Device Tree / Driver Config

Unlike `HM-MIFIB_V18`, the `JZ08C` routes its 1.44" color SPI display to **BLSP1 QUP4** (`spi@78b8000`) with different GPIOs (`GPIO 12`–`15`, `GPIO 116`, `GPIO 118`, backlight on `PM8916 MPP4`). Standard OpenStick Debian boots reliably, but the display will remain uninitialized until a matching devicetree / LCD driver configuration is applied.

See [JZ08C Pinouts](/boards/jz08c/pinouts/#spi-color-lcd-device-tree-wiring) for the full GPIO table and supported panel controllers (`ST7735S` `wx144` / `NV3023A` `jz05`).

---

## 3. Internal LEDs Remain On After Flashing

Community reports on `JZ08C_V50` (`H807pro`) note that the board has internal LEDs not visible from outside the case, and two of them stay lit after flashing OpenStick Debian.

---

## 4. Battery & Power Quirks

For general battery-powered MSM8916 MiFi quirks (such as USB-without-battery bootloops, `off-mode-charge` auto-boot, and `qpnp-bms` 0% calibration resets), see [HM-MIFIB Troubleshooting](/boards/hm-mifib/known-problems/).
