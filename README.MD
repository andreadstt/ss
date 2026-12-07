# Session Stealer

**Version:** 1.0.0  
**Date:** August 8, 2026  
**Language:** Python 3.11+

---

## Project Description

`session_stealer.py` is a Python script designed for **cybersecurity education**. The script collects session data from various browsers installed on Windows systems, packages the collected data into a ZIP file, and sends it to Discord (or saves it locally for testing purposes).

This project was developed as part of a university Cybersecurity course, with the following objectives:

- Understanding how session hijacking works.
- Learning browser data extraction techniques (cookies, localStorage, passwords).
- Understanding modern security challenges such as App-Bound Encryption.
- Studying stealth and evasion techniques.

> **Warning:** This script is intended strictly for educational purposes in controlled laboratory environments. Unauthorized use is illegal and unethical.

---

## Successfully Implemented Features

| No. | Feature | Status | Description |
|---|---|---|---|
| 1 | **Firefox Cookies** | Successful | Extracts all Firefox cookies (2,028 cookies across 647 domains) in a format ready for import into Cookie-Editor. |
| 2 | **Firefox Domain Summary** | Successful | Generates a domain summary based on the number of cookies to simplify target identification. |
| 3 | **Firefox LocalStorage** | Successful | Extracts all Firefox LocalStorage data from `storage.sqlite` or LevelDB. |
| 4 | **Firefox Saved Passwords (RAW)** | Successful | Collects `logins.json` and `key4.db` as backup files (still encrypted). |
| 5 | **Chrome/Edge RAW Files** | Successful | Collects raw files, including `Local State`, `Login Data`, and `Cookies`. |
| 6 | **Chrome/Edge Credit Cards** | Successful | Collects credit card data (RAW format if decryption fails). |
| 7 | **Chrome/Edge Autofill** | Successful | Extracts autofill data in plaintext format. |
| 8 | **Chrome/Edge LocalStorage** | Partial | Uses `plyvel` (if available) to read LevelDB data. |
| 9 | **System Information** | Successful | Collects computer name, username, OS, and IP address. |
| 10 | **ZIP Compression** | Successful | Packages all collected data into a single ZIP file. |
| 11 | **`--test` Flag** | Successful | Testing mode: saves data to a local folder instead of sending it to Discord. |
| 12 | **Send to Discord** | Successful | Sends the ZIP file to a Discord webhook in normal mode. |
| 13 | **Verbose Logging** | Successful | Displays detailed execution logs for debugging purposes. |
| 14 | **Stealth Mode** | Successful | Hides the console window (when building the executable). |

---

## Features Not Successfully Implemented

| No. | Feature | Status | Reason / Challenge |
|---|---|---|---|
| 1 | **Chrome/Edge Cookie Decryption** | Failed | **App-Bound Encryption** (Chrome v127+) prevents cookies from being decrypted without the Chrome binary. |
| 2 | **Chrome/Edge Password Decryption** | Failed | Faces the same App-Bound Encryption limitation. |
| 3 | **Chrome/Edge LocalStorage (Without plyvel)** | Failed | `plyvel` is difficult to install on Windows and is incompatible with Nuitka builds. |
| 4 | **Memory Injection** | Failed | The `ReadProcessMemory` approach failed due to a `ctypes.ArgumentError`. |
| 5 | **`browser_cookie3` for Chrome/Edge** | Failed | The `browser_cookie3` library (including version 0.19.1) does not support App-Bound Encryption. |
| 6 | **Edge Password Retrieval (Previously Working)** | Missing | Possibly because the passwords were deleted or a different browser profile was used. |

---

## Chrome/Edge Failure Analysis

### App-Bound Encryption (Chrome 127+)

Starting with Chrome version 127, Google introduced **App-Bound Encryption** to protect cookies and passwords. This adds an extra layer of encryption that binds the encryption key to the `chrome.exe` binary.

**Impact:**
- Cookies and passwords cannot be decrypted by other processes, including Python scripts.
- Even `CryptUnprotectData` (DPAPI) is insufficient because the encryption key is bound to `chrome.exe`.
- Data can only be decrypted by `chrome.exe` itself.

**Attempts Made:**

1. **AES-GCM + DPAPI Fallback** → Failed (v20 format is not supported).
2. **Memory Injection (`ReadProcessMemory`)** → Failed due to errors and instability.
3. **`browser_cookie3` version 0.19.1** → Failed (`Unable to get key`).
4. **Chrome DevTools Protocol (CDP)** → Requires Chrome to be launched with the `--remote-debugging-port` flag, which is not stealthy.

**Current Status:**
- RAW files (`Local State`, `Login Data`, `Cookies`) can be collected successfully.
- RAW data may be manually decrypted on another computer using older Chrome versions (<127) or third-party tools.

---

## Development Roadmap (Next Steps)

| Priority | Feature | Description |
|---|---|---|
| P1 | **Embed HackBrowserData** | Include `hack-browser-data.exe` as a resource in the executable. Run it in the background and collect its output. Supports App-Bound Encryption. |
| P1 | **Chrome DevTools Protocol (Stealth)** | Attempt to attach to a running Chrome instance without terminating it. Requires process injection techniques. |
| P2 | **Chrome Extension Payload** | Develop a Chrome extension that collects cookies and localStorage, then sends them to a server. |
| P2 | **Firefox Password Decryption** | Implement `logins.json` decryption using the `firefox-decrypt` library or a manual approach. |
| P3 | **Anti-VM / Anti-Sandbox** | Add VM detection (VMware, VirtualBox) to avoid analysis. |
| P3 | **Self-Delete** | Delete the executable from disk after the data has been transmitted. |

---

## Usage

### Requirements

- Python 3.11+
- Libraries: `requests`, `browser_cookie3`, `win32crypt`, `cryptography`, `plyvel` (optional)

### Library Installation

```bash
pip install requests browser_cookie3 pywin32 cryptography plyvel
