# Xiaomi Poco X3 NFC (surya) Custom Kernel

[![Total Downloads](https://img.shields.io/github/downloads/Michikoextv2/CI-Supernova/total?style=for-the-badge&label=Total%20Downloads)](https://github.com/Michikoextv2/CI-Supernova/releases)
[![Total Views](https://gitviews.com/repo/Michikoextv2/CI-Supernova.svg?label=Total%20Views)](https://github.com/Michikoextv2/CI-Supernova)

This repository contains the custom kernel source code and releases for the Xiaomi Poco X3 NFC (device codename: surya). 

## Overview

This kernel is built with a focus on stability and efficiency while maintaining balanced performance. It is designed to work reliably across AOSP-based ROMs, MIUI, HyperOS, and other ported distributions.

## Supported Devices

| Device | Codename |
|---|---|
| Xiaomi POCO X3 NFC | `surya` |
| Xiaomi POCO X3 | `karna` |

## Kernel Variants

This project provides two distinct kernel variants built from different base sources to accommodate various ROM requirements:

* **SuperNova**
  * **Base:** Fork LineageOS Upstream
  * **Description:** Built upon the standard LineageOS kernel tree.

## ROM Compatibility

| ROM Type | Status |
|---|---|
| AOSP-based ROMs | Supported |
| MIUI | Supported |
| HyperOS | Supported |
| Ported ROMs | Supported |

## Flashing Instructions

1. Reboot the device into a custom recovery.
2. Flash the selected kernel `.zip` package (Supernova).
3. Reboot the system.

*Note: It is highly recommended to back up your current `boot` and `dtbo` partitions before flashing.*

## Credits and Acknowledgments

* [LineageOS Project](https://github.com/LineageOS) for the base source.
* All open-source contributors and testers.

