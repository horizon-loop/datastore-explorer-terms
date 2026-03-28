---
layout: default
title: Terms & Conditions
---

# Terms & Conditions

**DataStore Explorer Plugin for JetBrains IDEs**
Plugin ID: `com.horizonloop.idea.plugin.datastoreexplorer`

**Effective Date:** March 27, 2026
**Last Updated:** March 27, 2026

[Home](index.html) | [Privacy Policy](privacy-policy.html) | [License](license.html) | [Copyright](copyright.html) | [Third-Party Licenses](third-party-licenses.html)

---

## 1. Acceptance

By installing, accessing, or using the DataStore Explorer plugin ("the Plugin"), you agree to be bound by these Terms & Conditions ("Terms"). If you do not agree, do not install or use the Plugin.

---

## 2. License Grant

We grant you a free, non-exclusive, non-transferable, revocable license to use the Plugin for personal and commercial purposes within JetBrains-based IDEs (Android Studio, IntelliJ IDEA, and others).

You may **not**:

- Reverse-engineer, decompile, or disassemble the Plugin.
- Redistribute, sublicense, or sell the Plugin outside the JetBrains Marketplace.
- Remove or alter any proprietary notices or labels.

---

## 3. Description of Service

The Plugin provides an interface for browsing, inspecting, editing, and managing AndroidX DataStore and SharedPreferences files on connected Android devices from within your IDE.

- The Plugin requires a connected Android device or emulator with USB debugging enabled.
- The Plugin communicates with connected devices via the Android Debug Bridge (ADB).
- The Plugin can read, write, and delete files in app-private storage using ADB's `run-as` command, which requires the target app to be debuggable.
- The Plugin is an independent project and is **not affiliated with, endorsed by, or sponsored by Google, Android, or JetBrains** unless explicitly stated otherwise.

---

## 4. User Obligations

You are responsible for:

- Ensuring you have authorization to access and modify data on connected devices.
- Understanding that editing or deleting DataStore and SharedPreferences files may affect app behavior, cause data loss, or crash the target application.
- Using the Plugin in compliance with all applicable laws and regulations.
- Securing physical access to connected devices.

---

## 5. Data Collection & Privacy

The Plugin operates entirely locally and does not collect, transmit, or store any user data on external servers.

For full details, see our [Privacy Policy](privacy-policy.html).

In summary:
- **All operations are local** — data flows between your IDE and the connected device via ADB.
- **No analytics, telemetry, or crash reporting** is collected.
- **No network requests** are made to any server other than the local ADB server on your machine.
- **No accounts or API tokens** are required.

---

## 6. Risk Acknowledgment

The Plugin provides direct read/write access to app-private storage on connected devices. By using the Plugin, you acknowledge that:

- **Writing to DataStore or SharedPreferences files** may corrupt app data if the file format is invalid.
- **Deleting files** may cause the target app to lose data or malfunction.
- **Modifying files while an app is running** may cause conflicts if the app simultaneously writes to the same file.
- The Plugin does not create backups before modifying or deleting files. You are responsible for backing up data before making changes.

---

## 7. Intellectual Property

All rights, title, and interest in the Plugin — including but not limited to code, design, icons, and documentation — remain with HorizonLoop.

Open-source components used by the Plugin are subject to their respective licenses.

---

## 8. Disclaimer of Warranties

THE PLUGIN IS PROVIDED "AS IS" AND "AS AVAILABLE" WITHOUT WARRANTIES OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT.

We do not warrant that:
- The Plugin will be uninterrupted, error-free, or secure.
- The Plugin will be compatible with all IDE versions, Android versions, or device configurations.
- Data displayed or written by the Plugin will be accurate or complete.

---

## 9. Limitation of Liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, IN NO EVENT SHALL HORIZONLOOP BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR PUNITIVE DAMAGES, INCLUDING BUT NOT LIMITED TO:

- Loss of data on connected devices.
- App crashes or malfunctions caused by file modifications.
- Corruption of DataStore or SharedPreferences files.
- Unauthorized access to device data due to your own security practices.

OUR TOTAL LIABILITY SHALL NOT EXCEED THE AMOUNT YOU PAID FOR THE PLUGIN (WHICH IS ZERO FOR THE FREE VERSION).

---

## 10. Termination

- You may terminate this agreement at any time by uninstalling the Plugin.
- We may terminate or suspend your access to the Plugin if you violate these Terms.
- The Plugin does not store any data externally. Uninstalling the Plugin removes all plugin-related settings from your IDE.

---

## 11. Governing Law

These Terms shall be governed by and construed in accordance with the laws of the jurisdiction in which HorizonLoop operates, without regard to conflict of law principles.

---

## 12. Changes to These Terms

We may update these Terms from time to time. Changes will be communicated through:
- Updated terms in the plugin repository and website.
- Plugin update notes on the JetBrains Marketplace.

Continued use of the Plugin after changes constitutes acceptance of the updated Terms.

---

## 13. Contact

For questions about these Terms:

**Email:** privacy@horizonloop.dev
