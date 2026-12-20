# Installation

Tabhaze has two parts:

1. **Firefox add-on** — the UI and per-tab country selection.
2. **Local helper** — downloads Xray, keeps local SOCKS ports and runs the
   connections. The add-on does not work without it.

## Requirements

- Firefox 142+ (Windows 10/11, macOS 12+, Linux).
- Python 3.10+.
- ~30 MB for Xray and network access for the first install.

## Windows

### 1. Python

Install Python 3.10+ from [python.org](https://www.python.org/downloads/windows/)
and tick **“Add python.exe to PATH”**. Check with `python --version`.

### 2. Helper

1. Download the latest `tabhaze-*.zip` from
   [Releases](https://github.com/Tochki/Tabhaze/releases).
2. Unpack it (for example to `C:\Users\You\Tabhaze`).
3. **Double-click `install.bat`.** It finds Python, downloads Xray, verifies
   SHA-256, registers the helper for Firefox/Chrome/Edge/Brave and runs a
   self-test. If SmartScreen appears: **More info → Run anyway**.
4. Prefer a window? Double-click `install-gui.bat` and press **Install**.
   Fallback in PowerShell: `python install.py`.

**No administrator rights needed.** The launcher calls the same Python that ran
the installer, so it works even if Python is not on PATH.

### 3. Add-on

**A — Firefox Add-ons (AMO).** Open
https://addons.mozilla.org/firefox/addon/tabhaze/ and press “Add to Firefox”.
On first install the add-on opens this page automatically.

**B — Temporary add-on (for development):**

1. Open `about:debugging#/runtime/this-firefox`.
2. **“Load Temporary Add-on…”**.
3. Select `extension/manifest.json`.
4. It lives until Firefox restarts.

> Release Firefox does not keep unsigned add-ons permanently.

### 4. First run

1. Tabhaze icon → **Settings**.
2. **Subscriptions and keys** → paste a subscription URL → **Save and refresh**.
3. Open the popup and pick a country or **Fastest (auto)**.

## Chrome / Edge / Brave

The same helper registers native messaging for Chromium browsers. After running
the installer, load the add-on:

1. `chrome://extensions` (or `edge://extensions`) → Developer mode.
2. **Load unpacked** → folder `extension-chrome`.
3. Open the popup → Settings → paste a subscription.

Chrome has no per-tab proxy API, so the country applies to the whole browser.
The Chrome build lives in `extension-chrome/`; it shares the helper.

## macOS

```bash
cd ~/Downloads/Tabhaze
python3 install.py
# GUI: python3 install_gui.py
```

If macOS blocks it, allow it in System Settings → Privacy & Security. Load the
add-on from AMO or `about:debugging`.

## Linux

```bash
cd ~/Downloads/Tabhaze
python3 install.py
```

Then AMO or `about:debugging`. Xray is bound to the active network interface
(e.g. `wlan0`) for stable routing.

## Xray autostart

```bash
python3 install.py --autostart
```

Or use **Settings → Diagnostics → “Start Xray when the system starts”**. The
helper itself is still started by Firefox on demand.

## Update

Download the new `tabhaze-*.zip` and run `python install.py` again. The old Xray
binary is backed up; settings and subscriptions are kept.

## Uninstall

```bash
python3 uninstall.py     # or host/uninstall.sh / host/uninstall.ps1
```

Then remove the add-on in `about:addons`.
