# 📱 SmartGas APK Rebuild & Version Control Repository

[![Build Status](https://img.shields.io/badge/Status-Active%20Production-success)](https://github.com/Mukmin020301/SmartGas_APK)
[![Firmware Link](https://img.shields.io/badge/Firmware-v3.4.5-blue)](https://github.com/Mukmin020301/SmartGas_Firmware)
[![Platform](https://img.shields.io/badge/Platform-Android%206.0--15-orange)](https://developer.android.com)

This repository contains the full reverse-engineered, decompiled, patched, and rebuilt Android application packages (**Consumer App** and **Technician App**) for the **SmartGas Pay-As-You-Go (PAYGO) LPG Metering System**.

---

## 📌 Project Architecture & Highlights

* **Consumer App (`SmartGas_Consumer_Updated.apk`):**  
  Mobile client app for SmartGas end-users to check credit balance, top up gas via PayGOPS / DirectPay integration, and monitor usage statistics.
* **Technician App (`SmartGas_Technician_Updated.apk`):**  
  Field engineering tool used for Bluetooth calibration, meter registration, zero-credit mock testing, auto-restore verification, and initial valve setup.
* **System Firmware Alignment:**  
  Designed to work synchronously with **PIC18F25Q43 Firmware v3.4.5** (HM-11 Bluetooth AT notification filter, EEPROM 24-bit pointer fixes, and power-cycle persistence).

---

## 📂 Repository Structure

```
.
├── SmartGas_Consumer_Updated.apk      # Latest production build for Consumer App (v1.1 Stable)
├── SmartGas_Technician_Updated.apk    # Latest production build for Technician App (v1.3 ZeroCredit)
├── SmartGas Complete System Workflow Documentation.docx # Master system workflow specification
├── extracted_docx_text.txt             # Text extraction of complete system workflow
├── uber-apk-signer.jar                 # APK alignment & signature verification utility
├── versions/                           # Complete historical build archive & version logs
│   ├── VERSION_HISTORY.md             # Comprehensive changelog & build release registry
│   ├── v1.0_Original_Unpatched/       # Legacy unpatched original release builds
│   ├── v1.1_Field_Stable_Jesse/       # Stable field release sent to Envirofit
│   ├── v1.2_DirectPay_Experimental/   # Experimental direct payment flow build
│   └── v1.3_Technician_ZeroCredit/    # Technician zero-credit simulation build
├── extracted_apk/                      # Extracted source, resources & manifest (Technician App)
├── extracted_consumer_apk/             # Extracted source, resources & manifest (Consumer App)
└── archive/                            # Archived intermediate build artifacts
```

---

## 📜 Version History & Release Summary

For full detailed release notes, refer to [`versions/VERSION_HISTORY.md`](versions/VERSION_HISTORY.md).

| Version | Target App | Key Patches & Features | Status |
| :--- | :--- | :--- | :--- |
| **v1.0** | Consumer & Technician | Original baseline build artifacts | Archived / Deprecated |
| **v1.1** | Consumer & Technician | Extended JWT Bearer token to 10-year validity (exp. 2036), 4KB page alignment for Android 6–15, PayGOPS `/leads` API query fix | **Active Production** |
| **v1.2** | Consumer | DirectPay experimental routing for instant top-up screen navigation | Internal Testing |
| **v1.3** | Technician | Out-of-gas simulation (4-tap gesture / BLE command sets balance to 0.00 & shuts valve), state-preserving auto-restore | **Active Field Feature** |

---

## 🛠️ Build & Patching Methodology

1. **Native Page Alignment (4KB):**
   Patched native binary libraries (`libapp.so` inside `lib/arm64-v8a/` and `lib/armeabi-v7a/`) to strictly comply with 4KB page boundary requirements across modern Android 14/15 releases.
2. **API Token Lifetime Extension:**
   Replaced transient JWT Bearer authorization tokens with long-lived (10-year) signatures to prevent unexpected authentication lockouts in remote field deployments.
3. **Re-alignment & Re-signing:**
   All production APKs were processed using `zipalign` (4-byte boundary) and signed with `uber-apk-signer.jar` for target device security compliance.

---

## 👤 Maintainer

* **Developer / Engineer:** Abdul Mukmin
* **Email:** `mukmin020301@gmail.com`
* **GitHub Repository:** [Mukmin020301/SmartGas_APK](https://github.com/Mukmin020301/SmartGas_APK)
* **Related Project:** [SmartGas Firmware v3.4.5](https://github.com/Mukmin020301/SmartGas_Firmware)
