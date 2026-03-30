# KDE Plasma Fixes

A collection of patches, fixes, and workarounds for KDE Plasma on Wayland (Ubuntu). These were gathered from gists and scripts written between late 2025 and early 2026 and **may no longer be needed** on current system versions. They're preserved here for reference.

**Part of the [Patches Index](https://github.com/danielrosehill/Patches-Repos-Index).**

## Fixes

| Fix | Description |
|-----|-------------|
| [Fix Plasma Panels Not Loading](fix-plasma-panels.md) | Restart plasmashell and rebuild KDE config cache when taskbar/panels are missing after boot |
| [Kill Stuck Thumbnail KIO Workers](fix-stuck-thumbnails.md) | Watchdog script to kill accumulated stopped-state thumbnail kioworker processes |
| [F13 Key Not Recognized on KDE Wayland](f13-key-kde-wayland.md) | Fix XKB mapping so F13 is bindable as a shortcut key in KDE |
| [Defer Boot Services](deferred-boot-services.md) | Speed up time-to-desktop by deferring Docker, Samba, PostgreSQL, etc. until after graphical.target |
| [Electron Sandbox Fix](electron-sandbox-fix.md) | Fix Electron app sandbox crashes by setting ELECTRON_DISABLE_SANDBOX globally |
