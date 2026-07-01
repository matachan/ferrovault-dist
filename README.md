# FerroVault — Downloads

Self-hosted photo vault. *Your photos, your hardware, your rules.*
Installers for each release are on the **[Releases](../../releases)** page.

> **Status:** Windows is available now. macOS and Linux builds are on the way.

## Install

### Windows
1. Download `FerroVault-Windows-Setup-<ver>.exe` from the latest release.
2. Run it. Windows SmartScreen may warn ("Windows protected your PC") because the
   installer is currently **unsigned** — click **More info → Run anyway**.
3. The installer sets up the FerroVault server (a Windows service), a system-tray
   app, and desktop shortcuts, then walks you through first-run setup (pick a
   storage folder + create your admin login).
4. When it's done, open the dashboard from the tray icon or at
   **http://localhost:5256** and sign in.

### macOS *(coming soon)*
Download the `.dmg`, drag FerroVault to Applications, and on first launch
**right-click the app → Open** (Gatekeeper blocks double-click for unsigned apps).

### Linux *(coming soon)*
```bash
mkdir -p ~/fv && tar xzf ferrovault-linux-<ver>-installer.tar.gz -C ~/fv && sudo bash ~/fv/install.sh
```

## Verify your download
Each release includes a `SHA256SUMS` file. Confirm your download matches:
- **Windows (PowerShell):** `Get-FileHash .\FerroVault-Windows-Setup-<ver>.exe -Algorithm SHA256`
- **macOS:** `shasum -a 256 FerroVault-*.dmg`
- **Linux:** `sha256sum -c SHA256SUMS`

Installers are currently **unsigned**, so verifying the SHA256 is how you confirm
you got the real file. Only download from this Releases page.

## Notes
- Once installed, **local-machine tasks** (browsing the server's folders, local
  import) work only from the machine running FerroVault — open the dashboard at
  `http://localhost:5256` *on the server PC* for those. Everything else works from
  any device on your network.
- Bug reports / feedback welcome — you're an early tester, and it helps.
