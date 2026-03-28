---
layout: default
title: Privacy Policy
---

# Privacy Policy

**DataStore Explorer Plugin for JetBrains IDEs**
Plugin ID: `com.horizonloop.idea.plugin.datastoreexplorer`

**Effective Date:** March 27, 2026
**Last Updated:** March 27, 2026

[Home](index.html) | [Terms & Conditions](terms.html) | [License](license.html) | [Copyright](copyright.html) | [Third-Party Licenses](third-party-licenses.html)

---

## 1. Who We Are

This plugin is developed and maintained by HorizonLoop ("we", "us", "our").

- **Contact:** support@horizonloop.com
- **Plugin Marketplace:** [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/com.horizonloop.idea.plugin.datastoreexplorer)

This Privacy Policy explains what data the DataStore Explorer plugin collects, why, and how you can control it.

---

## 2. Our Privacy Commitment

**The DataStore Explorer plugin does not collect, transmit, or store any user data on external servers.**

The plugin operates entirely locally on your machine and communicates only with connected Android devices via the local ADB server (`localhost:5037`).

---

## 3. Data the Plugin Accesses

### 3.1 Data on Connected Devices (Local Access Only)

The plugin accesses the following data on connected Android devices via ADB. This data flows directly between your IDE and the device over USB or local network. **It is never sent to us or any third party.**

| Data | Purpose | How Accessed |
|---|---|---|
| Device serial number and model | Display in device selector | `adb devices -l` |
| List of installed packages | Identify debuggable apps | `adb exec-out pm list packages` |
| Running process list | Categorize apps as running/inactive | `adb exec-out ps` |
| DataStore files (`.pb`, `.preferences_pb`) | Display and edit file contents | `adb exec-out run-as <pkg> cat <file>` |
| SharedPreferences files (`.xml`) | Display and edit file contents | `adb exec-out run-as <pkg> cat <file>` |
| App labels | Display human-readable app names | `adb exec-out dumpsys package <pkg>` |

### 3.2 Data Stored in Your IDE (Local Only)

| Data | Purpose | Storage |
|---|---|---|
| Polling interval preference | Auto-monitor feature timing | IDE settings file (`DataStoreExplorerSettings.xml`) |

### 3.3 Data We Do NOT Collect

- No analytics or telemetry
- No crash reports
- No usage tracking
- No device identifiers sent externally
- No network requests to any external server
- No accounts, tokens, or login required

---

## 4. Network Communication

The plugin makes **zero network requests** to external servers. All communication is local:

| Connection | Destination | Purpose |
|---|---|---|
| ADB server | `localhost:5037` | Device tracking and command execution |
| ADB device | USB or local emulator | File read/write operations |

---

## 5. Data Processors

**None.** We do not use any third-party data processors because we do not collect any data.

- We do **not** sell your data to any third party.
- We do **not** share your data with any third party.
- We do **not** transmit any data from your machine.

---

## 6. Data Retention

The plugin does not retain any data externally. Locally:

| Data | Retention |
|---|---|
| IDE settings (polling interval) | Until you uninstall the plugin or reset settings |
| Device/file data | Held in memory during plugin session only; discarded on IDE close |

---

## 7. Your Rights

Since we do not collect any personal data, there is no data to access, export, or delete from our systems.

For locally stored IDE settings:
- **Delete:** Uninstall the plugin to remove all settings.
- **Modify:** Change settings at any time via Settings > Tools > DataStore Explorer.

### Under GDPR (EU/EEA/UK)

No personal data is processed by us. The plugin operates entirely on your local machine.

### Under CCPA (California)

No personal information is collected or sold.

---

## 8. Children's Privacy

This plugin is not directed at children under 16. The plugin does not collect any data from any users, including children.

---

## 9. Changes to This Policy

We may update this Privacy Policy if we change our data practices. When we do:

- The updated policy will be published at this URL and in the plugin repository.
- If we ever introduce data collection, a consent dialog will be presented in the plugin.
- The "Last Updated" date at the top will be revised.

---

## 10. Contact

For privacy inquiries or questions about this policy:

**Email:** support@horizonloop.com
