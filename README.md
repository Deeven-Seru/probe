# Probe File Manager

Fast, native file manager for Windows and macOS, built by **Deeven Seru**.

- **Windows**: Native Rust + GPUI (`probe.exe`, `directlook.exe`, `probe-shellguard.exe`, `probe-elevated.exe`, `probe_dialog.dll`)
- **macOS**: Native Swift + Rust core (`Probe.app`, `Probe-mac.dmg`)

## Releases

GitHub Actions builds and publishes:
- **Windows (x64 & ARM64)**: `probe-win-Setup.exe`, `probe-win-arm64-Setup.exe`, and portable `.zip` packages
- **macOS (Universal arm64 + x86_64)**: `Probe-mac.dmg` and `Probe-mac.app.zip`

> Note: Probe's desktop GUI targets Windows and macOS natively. There is no Linux desktop GUI target in this codebase.
