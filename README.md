# The Chairman — Update Feed

This public repository hosts **releases** of **The Chairman · Gold Trading Agent**.

The desktop app checks this repo's **Releases** automatically and offers the update
in-app (new version, changelog, download size, progress bar). You do not need to
download anything here manually.

## Release convention
- **Tag** = version, e.g. `v1.2.0`
- **Title/body** = changelog shown inside the app
- **Assets**:
  - `TheChairman-Setup-x.y.z.exe` — the installer the app downloads and runs
  - `SHA256SUMS.txt` — checksums the app verifies before installing

The app installs an update only when the agent is **not** in a live trade
(no open positions); otherwise it downloads and waits until trading is idle.