# R6 HUD releases

Downloads of the R6 HUD Windows client. The source code is private; this repository holds release files only.

## Install

1. Download `R6-HUD-<version>.exe` from the newest release on the
   [Releases](https://github.com/vargamolnarbertalan/r6-hud-releases/releases) page. Nothing else is needed: no installer,
   no Node.js, no other downloads. It is one portable exe for Windows 10 or 11 (64-bit) and uses Microsoft Edge WebView2,
   which Windows 11 has built in.
2. Optional: check the download. The `.sha256` file next to it holds its checksum; in PowerShell,
   `Get-FileHash R6-HUD-<version>.exe` must print the same hash.
3. Double-click it. **The exe is not code-signed**, so the first time Windows SmartScreen may say
   "Windows protected your PC": click **More info**, then **Run anyway**. It asks once per downloaded file.
4. Sign in with the username and password you received.

## Update

The app says when a new version is out. Close R6 HUD, download the new exe and start it instead of the old one; your
settings stay (they live in `%APPDATA%\r6-hud`, not next to the exe). The old exe can be deleted.

`latest.json` names the newest version; the app reads it to say when an update is available.
