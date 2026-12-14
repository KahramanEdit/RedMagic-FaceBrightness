<div align="center">

# 💡 RedMagic FaceBrightness

> [!NOTE]
> This module requires the **MagicControl** module to be installed and the **Max Brightness** setting within it to be enabled in order to function properly.
>

**Forces maximum screen brightness during face unlock to improve low-light recognition speed and accuracy on RedMagic / Nubia devices**

[![Android](https://img.shields.io/badge/Android-16-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![Device](https://img.shields.io/badge/Device-RedMagic%2011%20Pro%20(NX809J)-FF6C37?style=for-the-badge&logo=qualcomm&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Status-Active%20%2F%20Working-brightgreen?style=for-the-badge)](#)
[![Stack](https://img.shields.io/badge/Stack-Magisk%20%2F%20KernelSU%20%2B%20Shell-blueviolet?style=for-the-badge)](#context)
[![Author](https://img.shields.io/badge/Author-Clenix%20%2F%20Kahraman-111827?style=for-the-badge)](https://github.com/KahramanEdit)

</div>

---

## 📌 Overview

**RedMagic FaceBrightness** is a lightweight system modification built for **RedMagic / Nubia** smartphones (tested on **RedMagic 11 Pro — NX809J, Android 16**).

It detects the exact moment face authentication starts on the lockscreen, temporarily forces display brightness to **100%** to act as an instant screen fill light for the under-display camera, and immediately restores your previous manual or adaptive brightness level once unlocked, timed out, or cancelled.

---

## 🎯 Why I Built This

RedMagic and Nubia devices use **Under-Display Cameras (UDC)** to achieve a true full-screen display without cutouts. While great for gaming and media, UDC sensors naturally let in significantly less light than traditional punch-hole cameras:

* **Low-light unlock failures:** In dim rooms or at night, face unlock repeatedly fails or stalls until manual PIN/fingerprint fallback is triggered.
* **No native fill-light boost:** Unlike some competing OEM skins, RedMagic OS does not temporarily raise panel brightness during facial recognition.
* **Manual brightness friction:** Keeping screen brightness cranked up manually just to make face unlock work drains battery and strains eyes in dark environments.

This project automates an **instant, zero-friction brightness boost** strictly for the duration of the face scan.

---

## ⚙️ How It Works (Architecture & Mechanism)

### 1. Biometric / Face Auth State Detection
The module monitors system biometric authentication lifecycle events (`FaceService` / `SystemUI` keyguard face recognition triggers) to detect when active facial scanning begins and ends.

### 2. Instant Brightness Override
The moment face authentication becomes active:
1. **Snapshot:** Captures the current screen brightness value and adaptive brightness mode state before modifying anything.
2. **Boost:** Overrides the display backlight / window brightness to maximum (`100%`), illuminating the user's face evenly through the OLED panel.

### 3. Clean State Restoration
As soon as face authentication concludes (successful unlock, recognition timeout, screen off, or user dismissal):
* Immediately reverts the display brightness back to the exact pre-scan level and restores adaptive brightness if it was previously enabled.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| **Instant Fill-Light Boost** | Forces maximum panel brightness the moment face recognition triggers on the lockscreen |
| **Exact Brightness Restore** | Snapshots and cleanly restores your prior manual or adaptive brightness level right after scanning |
| **UDC Low-Light Optimization** | Dramatically improves face unlock speed and reliability in dark or dimly lit environments |
| **Event-Driven & Lightweight** | Hooks directly into authentication lifecycle callbacks with zero background polling or battery drain |
| **Native Integration** | Works seamlessly with the stock RedMagic OS / MyOS lockscreen without third-party replacements |

---

## 🚀 Installation & Usage

### 1. Download & Install
1. Grab the latest `v1.0` release package from the [Releases](https://github.com) page.
2. Install the module/APK via **Magisk**, **KernelSU**, or directly on your rooted device.

### 2. Enable & Configure Scope
1. If using **LSPosed**, open LSPosed Manager and enable **RedMagic-FaceBrightness**.
2. Ensure **System Framework (`android`)** and **System UI (`com.android.systemui`)** are checked in the module scope.
3. Reboot your device to activate the hook/service.

### 3. Verify Face Unlock
1. Go to `Settings > Security & Privacy > Face Unlock` and ensure Face Unlock is enabled.
2. Lock your device in a dark room and wake the screen — brightness will briefly spike to `100%` during the scan and return to normal immediately after unlocking.

---

## 📂 Repository Structure

```text
RedMagic-FaceBrightness/
├── LICENSE                        # MIT License
└── README.md                      # Project documentation
```
*(Update tree above if adding source/module files directly to the repository)*

---

## 🛠️ Context

```text
Device:    RedMagic 11 Pro (NX809J) · Android 16
SoC:       Snapdragon 8 Elite Gen 5
Root:      Magisk / KernelSU + Zygisk + LSPosed
Toolchain: Termux ARM64 · OpenJDK 21 · aapt2 · d8 · apksigner
```

---

## ⚠️ Disclaimer & No Liability

**Use at your own risk.**
Developer accepts **NO responsibility** for bootloops, bricked devices, broken system UI, display wear, voided warranties, or any other consequences arising from the use of this repository or any released APKs/modules. Modifying system display and biometric services requires root privileges — always keep a working recovery or module disable method available.

This project is an independent open-source utility and is not affiliated with Nubia, RedMagic, ZTE, or Google.

**Author:** Clenix / Kahraman ([KahramanEdit](https://github.com/KahramanEdit))  
*Built on-device in Termux ARM64*
