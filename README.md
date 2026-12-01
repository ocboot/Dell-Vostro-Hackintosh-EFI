# Dell Vostro — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Dell Vostro** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Dell Vostro 3267 3668** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Vostro-Hackintosh-EFI/releases/download/latest/Dell-Vostro-3267-3668-EFI.7z) · [Details](https://ocboot.com/dell-vostro-3267-3668-efi/) |
| **Dell Vostro 3470** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Vostro-Hackintosh-EFI/releases/download/latest/Dell-Vostro-3470-EFI.7z) · [Details](https://ocboot.com/dell-vostro-3470-efi/) |
| **Dell Vostro 3671 Inspiron 3471** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Vostro-Hackintosh-EFI/releases/download/latest/Dell-Vostro-3671-Inspiron-3471-EFI.7z) · [Details](https://ocboot.com/dell-vostro-3671-inspiron-3471-efi/) |
| **Dell Vostro 3681 3881** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Vostro-Hackintosh-EFI/releases/download/latest/Dell-Vostro-3681-3881-EFI.7z) · [Details](https://ocboot.com/dell-vostro-3681-3881-efi/) |
| **Dell Vostro 3800** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Vostro-Hackintosh-EFI/releases/download/latest/Dell-Vostro-3800-EFI.7z) · [Details](https://ocboot.com/dell-vostro-3800-efi/) |

## Model Notes & BIOS Settings

### Dell Vostro 3267 3668

Info: VGA does not work; HDMI works.

Info: iGPU HDMI output, known to work with 1080p monitors.

BIOS Settings: Disable Secure Boot in BIOS; other settings generally do not need changes.

iGPU HDMI installation.

Compatible models:

Vostro 3669, 3268, 3667, 3660

### Dell Vostro 3470

Notes: This unit has no Ethernet port, only an AX210 Wi-Fi card.

Compatible models: Vostro 3470 + Inspiron 3470

### Dell Vostro 3671 Inspiron 3471

Compatible models:

Inspiron 3471, Inspiron 3671, Vostro 3471, Vostro 3671

### Dell Vostro 3681 3881

Info: Installed with i3-10105 iGPU via HDMI (Monterey 12.5); 2023-11-1 added EFI support for Ventura 13.6 (i3-10400 config); 2025-02 updated EFI to support Sonoma 14.7.1 (i7-10700 config). Only HDMI cable is supported.

Notes: Audio codec is USB CMEDIA, which is unsupported (no audio); install using an HDMI cable.

Compatible models: Dell Vostro 3881/3888/3681

### Dell Vostro 3800

Notes: An HDMI-to-VGA cable can output display, though a direct HDMI cable is recommended; supports up to 2K (1080p recommended, 4K likely unsupported). Broadcom 43224AG supports Wi-Fi under Big Sur, but Bluetooth is unstable (may disappear after reboot); a BCM94360 wireless card is recommended.

Use a direct HDMI cable without adapters; updating to the latest BIOS version before installation is recommended.

Compatible models: Vostro 3800 + Vostro 3900, 3900G, 3902

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Dell-Vostro-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
