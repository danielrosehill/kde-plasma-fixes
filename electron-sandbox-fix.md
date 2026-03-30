# Fix Electron App Sandbox Crashes on Linux

## Problem
Electron apps fail to launch with `signal=TRAP` or sandbox-related crashes on Ubuntu/KDE Wayland.

## Solution
Set a global environment variable instead of adding `--no-sandbox` to every app.

### ~/.pam_environment (GUI sessions)
```
ELECTRON_DISABLE_SANDBOX	DEFAULT=1
```

### ~/.bashrc (terminal sessions)
```bash
export ELECTRON_DISABLE_SANDBOX=1
```

### Apply immediately (current session)
```bash
export ELECTRON_DISABLE_SANDBOX=1
systemctl --user set-environment ELECTRON_DISABLE_SANDBOX=1
dbus-update-activation-environment ELECTRON_DISABLE_SANDBOX=1
```

Tested on Ubuntu 25.04/25.10, KDE Plasma on Wayland.

*Originally documented ~Dec 2025.*
