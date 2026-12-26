# ASUS VivoBook 16X Hackintosh (OpenCore)

![Version](https://img.shields.io/badge/Release-v2.0-orange?style=for-the-badge)
![macOS Version](https://img.shields.io/badge/macOS-Tahoe%20%7C%20Sonoma%20%7C%20Sequoia-black?style=for-the-badge&logo=apple)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-RTX%202050%20%2B%20Iris%20Xe%20%2B%20Native%20Wi--Fi%2FBT-success?style=for-the-badge)

OpenCore EFI configuration (**v2.0**) for the **ASUS VivoBook 16X (K3605ZF / K3605 / X1605 Series)** powered by the **12th Gen Intel Core i5-12500H (Alder Lake-P)** with **NVIDIA GeForce RTX 2050** acceleration, **Intel Iris Xe Graphics (80 EU)** via WhateverXe, and **native MediaTek MT7902 Wi-Fi & Bluetooth**.

---

## 🚀 What's New in v2.0

- **NVIDIA GeForce RTX 2050 Enabled:** Disabled `SSDT-dGPU-Off.aml` and configured the OpenCore stack for **NullMoth / Project 1401** GPU acceleration (`nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth`, `AMFIPass.kext` 1.4.1, and `NullMothSafe.efi` recovery tools in the boot picker).
- **Native Wi-Fi & Bluetooth:** Added `MT7902WiFi.kext` (v0.7.0) for native MediaTek MT7902 Wi-Fi and Bluetooth support.
- **iGPU Stack Upgrade:** Migrated from NootedGreen to `WhateverXe.kext` (v0.8.6) with `AMFIAnchor.kext` (v0.1.2) and `AMFIAnchorInjector.kext`.
- **Chromium Apps Working:** Chromium/Electron-based apps (such as **Discord** and **Spotify**) now work normally with graphics acceleration.
- **Improved Internal Microphone & Audio:** Added `TGLDmic.kext` (v0.5.2) with `-tgldmicadlsvc` for Intel SST DMIC and updated Realtek ALC256 layout to `alcid=66` (`AppleALC` + `SimpleHDA`).
- **Cleaner Input Stack:** Switched `VoodooInput.kext` to `VoodooI2C` and disabled redundant PS2 trackpad/mouse plugins.

---

## 💻 Hardware Specifications

| Component | Details |
| :--- | :--- |
| **Model** | ASUS VivoBook 16X (K3605ZF / K3605 / X1605 Series) |
| **Processor (CPU)** | Intel Core i5-12500H (12 Cores / 16 Threads: 4P + 8E) |
| **Dedicated Graphics (dGPU)** | NVIDIA GeForce RTX 2050 (Enabled — NullMoth / Project 1401 acceleration) |
| **Integrated Graphics (iGPU)** | Intel Iris Xe Graphics (80 EU) (`WhateverXe` 0.8.6 + `AMFIAnchor`) |
| **Display** | 16.0" 16:10 WUXGA (1920x1200) @ 120Hz (`N160JME-GL2`) |
| **RAM** | 24 GB DDR4 3200 MHz |
| **Wi-Fi & Bluetooth** | MediaTek MT7902 (`MT7902WiFi.kext` 0.7.0 — Native Wi-Fi & Bluetooth) |
| **Audio & Microphone** | Realtek ALC256 (`alcid=66` via `AppleALC` + `SimpleHDA`) & Intel SST DMIC (`TGLDmic`) |
| **Touchpad & Keyboard** | `AsusSMC` + `VoodooI2C` (`VoodooInput`) + `VoodooPS2Controller` |
| **SMBIOS** | `MacBookPro16,2` |

---

## 📊 What Works & Known Issues

### Working
- [x] **NVIDIA GeForce RTX 2050 & Intel Iris Xe Graphics Acceleration** (near-native macOS experience)
- [x] **Chromium-Based Applications** (Discord, Spotify, etc. working normally)
- [x] **Native Wi-Fi & Bluetooth** (`MT7902WiFi.kext`)
- [x] **120Hz Refresh Rate** on internal 16:10 display
- [x] **CPU Power Management & Turbo Boost** (Hybrid P+E cores via `CpuTopologyRebuild` & `CpuTscSync`)
- [x] **Internal Audio & Improved Internal Microphone** (`alcid=66` + `SimpleHDA` + `TGLDmic`)
- [x] **Brightness Keys & Display Backlight Control**
- [x] **Battery Status & Power Sensor Readings** (`AsusSMC`)
- [x] **Trackpad with Multi-touch Gestures** (`VoodooI2C`)
- [x] **USB Ports**
- [x] **Sleep & Wake**

### Known Issues / Not Working
- [ ] **Intermittent Wi-Fi on Boot:** Occasionally macOS boots without Wi-Fi initializing; rebooting resolves it.
- [ ] **iPhone Mirroring & AirDrop:** Continuity features (screen mirroring with iPhone and AirDrop) are not working yet.

---

## ⚠️ Important: Generate Your Own SMBIOS Serials!

All personal serial numbers have been stripped from this EFI to prevent Apple ID / iCloud / iMessage account blacklisting. **You must generate new serials before booting.**

### Steps:
1. Download **[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)**.
2. Select option `Generate SMBIOS` and choose model:
   ```text
   MacBookPro16,2
   ```
3. Open `EFI/OC/config.plist` using **ProperTree** or **OCAuxiliaryTools**.
4. Navigate to `PlatformInfo` ➔ `Generic` and fill in:
   - `SystemProductName`: `MacBookPro16,2`
   - `SystemSerialNumber`: (Your generated Serial Number)
   - `MLB`: (Your generated Board Serial Number)
   - `SystemUUID`: (Your generated UUID or run `uuidgen` in terminal)
   - `ROM`: (Your physical MAC address or 6 random bytes)
5. Save the file.

---

## 🔧 Configuration Notes

- **Region / Locale Boot Args:** `mt7902-cc=BR` (Wi-Fi regulatory country code) and `shda-lang=pt_BR` are pre-configured for Brazil / Portuguese. If you are outside Brazil, adjust them under `NVRAM` ➔ `Add` ➔ `7C436110-AB2A-4BBB-A880-FE41995C9F82` ➔ `boot-args`.
- **Fast Boot & Safe-Mode Tools:** `Misc` ➔ `Boot` ➔ `ShowPicker` is set to `false` by default for a faster boot. Hold `Esc` or `Option` during boot to bring up the OpenCore picker, and press `Space` to show auxiliary tools (`1401: Start once without NVIDIA driver`, `1401: Remove NVIDIA driver`, and `ResetNvram`). If you prefer seeing the boot menu every time, set `ShowPicker` to `true`.

---

## 🛠 BIOS Settings

### Recommended Settings:
- **Fast Boot:** Disabled
- **Secure Boot:** Disabled
- **VT-d:** Enabled (or Disabled if experiencing kernel panics)
- **VT-x / Intel Virtualization:** Enabled
- **SATA Mode:** AHCI
- **Graphics / DVMT Pre-Allocated:** 64MB or above (if accessible)

---

## 📁 Repository Structure

```text
├── EFI/
│   ├── BOOT/
│   │   └── BOOTX64.EFI               # OpenCore 1.0.8 bootstrap
│   └── OC/
│       ├── ACPI/                     # SSDTs (PLUG-ALT, EC-USBX, PNLF, USB-Reset, HPET, etc.)
│       ├── Drivers/                  # OpenRuntime, OpenCanopy, OpenHfsPlus, ResetNvramEntry
│       ├── Kexts/                    # WhateverXe, AMFIAnchor, AMFIPass, MT7902WiFi, TGLDmic, AsusSMC, VoodooI2C, etc.
│       ├── Resources/                # Audio, Font & GUI Themes
│       ├── Tools/                    # NullMothSafe.efi (NVIDIA driver safe-boot/removal tool)
│       ├── OpenCore.efi              # OpenCore 1.0.8
│       └── config.plist              # Main sanitized configuration (RTX 2050 + Iris Xe + Native Wi-Fi/BT)
└── README.md
```

---

## 👏 Credits & Acknowledgments

- **[Acidanthera](https://github.com/acidanthera)** for OpenCorePkg, Lilu, AppleALC, VirtualSMC, RestrictEvents, and documentation.
- **[b00t0x](https://github.com/b00t0x)** for WhateverXe and AMFIAnchor.
- **NullMoth / Project 1401** for NVIDIA RTX 2050 macOS graphics driver support and `NullMothSafe.efi`.
- **Dhinak G** for `AMFIPass.kext`.
- **Yusufcan Yavic** for `MT7902WiFi.kext`.
- **TGLDmic** for Intel SST DMIC microphone support (`TGLDmic.kext`).
- **[hieplpvip](https://github.com/hieplpvip/AsusSMC)** for AsusSMC.
- **[sgiammori / NootedGreen Team](https://github.com/sgiammori/NootedGreen)** for earlier Intel Iris Xe research.
- The Hackintosh community for continuous testing and feedback.
