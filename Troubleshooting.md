# Troubleshooting

## Firefox says the add-on is corrupt

The Tabhaze package is valid — the problem is almost always how it is loaded.

1. Use `about:debugging#/runtime/this-firefox` →
   **“Load Temporary Add-on…”** → select **`manifest.json`**.
2. Do not double-click `manifest.json` — that only opens the JSON in a tab.
3. **Non-ASCII path.** If the folder is inside a path with non-English
   characters (for example `Документы`), copy it somewhere ASCII-only:

   ```bash
   cp -r extension ~/tabhaze-extension
   ```

   Then load `~/tabhaze-extension/manifest.json`.
4. Make sure Firefox is **142+**: `firefox --version`.
5. Restart Firefox and try again.

## The add-on disappeared after a restart

That is expected for temporary add-ons: Firefox removes them on shutdown.
Permanent installation requires a signed AMO build. Until then use
`about:debugging` or Firefox Developer Edition.

## “Helper is not installed” / Xray does not start

1. Re-run `install.bat` on Windows, or `python3 install.py` on macOS/Linux.
2. Check Python: `python --version` (3.10+).
3. Windows: make sure “Add to PATH” was ticked during Python installation.
4. Restart Firefox.
5. Settings → Diagnostics → “Check helper” and “Run diagnostics”.

Logs: **Console** in settings and
`~/.local/share/tabhaze/xray.log` (Linux) or
`%LOCALAPPDATA%\Tabhaze\xray.log` (Windows).

## Firefox refuses to install the add-on

Install the signed version from
https://addons.mozilla.org/firefox/addon/tabhaze/ — it stays permanently.
`about:debugging` and Firefox Developer Edition are only for development builds.

## High latency

- Latency is the real round-trip through the tunnel, not bandwidth.
- Try “Fastest (auto)” or another node.
- Compare with Happ for the same node; values should be close.
- If every node is dead, check Xray in Diagnostics.

## A site does not load in a VPN tab

- Make sure the node is alive (Ping).
- Check domain rules: a “block” rule may match before the profile.
- Read the error in the Console.

## WebRTC leak

Firefox does not proxy WebRTC. Diagnostics shows a public IP if it leaks. Disable
WebRTC: `about:config` → `media.peerconnection.enabled` = `false`.

## Uninstall

```bash
bash host/uninstall.sh
```

On Windows run `uninstall.bat`. Then remove the add-on in `about:addons`. Autostart is removed by the checkbox in
Diagnostics.
