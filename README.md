# MSI GS — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **MSI GS** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **MSI GS30 2M Shadow MS-13F1** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GS-Hackintosh-EFI/releases/download/latest/MSI-GS30-2M-Shadow-MS-13F1-EFI.7z) · [Details](https://ocboot.com/msi-gs30-2m-shadow-ms-13f1-efi/) |
| **MSI GS40 6QE Phantom MS-14A1** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GS-Hackintosh-EFI/releases/download/latest/MSI-GS40-6QE-Phantom-MS-14A1-EFI.7z) · [Details](https://ocboot.com/msi-gs40-6qe-phantom-ms-14a1-efi/) |
| **MSI GS65 Stealth 9SE MS-16Q4** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GS-Hackintosh-EFI/releases/download/latest/MSI-GS65-Stealth-9SE-MS-16Q4-EFI.7z) · [Details](https://ocboot.com/msi-gs65-stealth-9se-ms-16q4-efi/) |
| **MSI GS66-Stealth-10SE 10SGS MS-16V1** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GS-Hackintosh-EFI/releases/download/latest/MSI-GS66-Stealth-10SE-10SGS-MS-16V1-EFI.7z) · [Details](https://ocboot.com/msi-gs66-stealth-10se-10sgs-ms-16v1-efi/) |
| **MSI GS73VR 6RF MS-17B1** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GS-Hackintosh-EFI/releases/download/latest/MSI-GS73VR-6RF-MS-17B1-EFI.7z) · [Details](https://ocboot.com/msi-gs73vr-6rf-ms-17b1-efi/) |

## Model Notes & BIOS Settings

### MSI GS40 6QE Phantom MS-14A1

Before booting macOS, you must change several BIOS settings (instructions are included in the EFI package). Working: iGPU, audio, Ethernet, Wi-Fi (Bluetooth untested), battery status, trackpad, brightness control, CPU power management, etc.

Instructions: press Space on the OpenCore picker, select `modGRUBShell`, and run:

1. Set DVMT to 128MB:
`setup_var_3 0x472 0x4`

2. Set DVMT Total Gfx Mem to MAX:
`setup_var_3 0x473 0x3`

3. Disable CFG Lock:
`setup_var_3 0x114 0x0`

All three steps are mandatory for this EFI.

Known Issues: Webcam does not work; external HDMI output is untested.

### MSI GS65 Stealth 9SE MS-16Q4

Important Notes:

In BIOS:
Advanced -> System Agent (SA) -> Graphics Configuration -> set DVMT to 64MB and DVMT Total to MAX
Under USB, set XHCI Hand-off to Enabled
Disable Fast Boot

144Hz display works; audio codec is ALC1220. If there is no sound after rebooting from Windows into macOS, shut down and cold-boot directly into macOS.

Verified working: trackpad, iGPU, audio, Ethernet, Wi-Fi, Bluetooth (scans slowly, but pairs with devices), USB-C port, battery (readout may be inaccurate), brightness control, and webcam. Sleep is untested. Overall ~90% functional.

### MSI GS73VR 6RF MS-17B1

17-inch large-screen laptop.

Battery status

Trackpad

Bluetooth

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/MSI-GS-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
