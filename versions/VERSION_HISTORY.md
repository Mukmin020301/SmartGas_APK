# SmartGas APK Version Control & Build History

This repository maintains strict version tracking for all Consumer and Technician APK builds.

---

## 📂 Version Registry

### **v1.0 - Original Unpatched Release**
* **Location:** `versions/v1.0_Original_Unpatched/`
* **Files:**
  - `SmartGas_Consumer_v1.0_Original.apk`
  - `SmartGas_Technician_v1.0_Original.apk`
* **Status:** Archived / Deprecated
* **Notes:** Contains original build artifacts with expired JWT Bearer tokens and default page alignment.

---

### **v1.1 - Field Stable Release (Sent to Jesse / Envirofit)**
* **Location:** `versions/v1.1_Field_Stable_Jesse/`
* **Files:**
  - `SmartGas_Consumer_v1.1_Stable.apk` (also output as `SmartGas_Consumer_Updated.apk`)
  - `SmartGas_Technician_v1.1_Stable.apk` (also output as `SmartGas_Technician_Updated.apk`)
* **Status:** **ACTIVE / STABLE PRODUCTION RELEASE**
* **Features & Patches:**
  - Extended JWT Bearer API Token to 10-year validity (expires 2036).
  - 4KB Native Library (`libapp.so`) Page Alignment for Android 6 through Android 15 compatibility.
  - Dynamically patched PayGOPS `/leads` API query ordering for full conversion client visibility.
  - Functional manual top-up & token reconciliation workflow via Bluetooth with PairKey `123456`.

---

### **v1.2 - DirectPay Experimental Release (Internal Developer Test)**
* **Location:** `versions/v1.2_DirectPay_Experimental/`
* **Files:**
  - `SmartGas_Consumer_v1.2_DirectPay.apk`
* **Status:** Experimental / Internal Developer Testing
* **Features & Patches:**
  - Includes all v1.1 stability fixes.
  - Direct routing bypass on Option 1 (`PayGOPS`) for instant top-up screen navigation.

---

### **v1.3 - Technician Zero-Credit & Auto-Restore Feature**
* **Location:** `versions/v1.3_Technician_ZeroCredit/`
* **Files:**
  - `SmartGas_Technician_v1.3_ZeroCredit.apk` (also output as `SmartGas_Technician_Updated.apk`)
* **Status:** **ACTIVE / FIELD TESTING FEATURE**
* **Features & Patches:**
  - **Instant Out-of-Gas Simulation:** Integrated with firmware 4-tap / BLE command to instantly set display balance to `0.00` and actuate solenoid valve shutoff.
  - **State-Preserving Auto-Restore:** Toggle OFF / 4-tap restores cached balance from memory and reopens valve.
  - PayGOPS database credit and meter EEPROM records remain safe and unaffected.

---

## ⚡ Firmware Release History (SmartGas Meter - PIC18F25Q43)

### **Firmware Ver 3.4.5 - Comprehensive Calibration Persistence & Power Stability**
* **Release Date:** 14 August 2026
* **Binary:** `SmartGas_Firmware_v3.4.5.hex` / `SmartGas_Firmware_v3.4.5.production.hex` (77,712 bytes)
* **Compiler:** Microchip XC8 v2.46 (PIC18F25Q43, C99)
* **Locations:**
  - `d:\Users\ANG\Desktop\Mukmin\Smart Gas\firmware+board\SmartGas_Firmware_v3.4.5.hex`
  - `d:\FAT_Project\SmartGas\Firmware\SmartGas_Firmware_v3.4.5.hex`
* **Status:** **ACTIVE PRODUCTION RELEASE - FULLY VALIDATED**
* **Key Enhancements & Bug Fixes:**
  1. **HM-11 Bluetooth AT Notification Filter (`atNotificationFlush`):**
     - Neutralized UART collision where `OK+LOST` strings on disconnect triggered the single-byte `'L'` command (Load Defaults), completely eliminating unexpected calibration resets.
  2. **Sleep/Wake UART Line Noise Immunity:**
     - Disabled `U3RXIE` during sleep, enabled internal pin pull-ups, and added hardware/software FIFO flushes on wake.
  3. **EEPROM 24-Bit Addressing Pointer Fix:**
     - Corrected calibration EEPROM pointers to `uint24_t` for full physical PIC18F25Q43 EEPROM space (`0x380000+`).
  4. **High-Speed Non-Blocking EEPROM Access:**
     - Boot is silent and instant; interrupt latency reduced during hardware EEPROM writes.
  5. **Realistic Factory Default Calibration:**
     - `{20mV, 500mV}`, `{40mV, 1000mV}`, `{80mV, 1500mV}`, `{120mV, 2000mV}`, `{200mV, 4000mV}`, Flow Offset `2048mV`.
  6. **Zero-Credit Mock & Dual-Button Gestures:**
     - Full support for 4-tap testing and non-destructive gas shut-off simulation.

---

*Last Updated:* 2026-08-14 (9:08 PM)  
*Maintained by:* Mukmin / SmartGas Engineering

