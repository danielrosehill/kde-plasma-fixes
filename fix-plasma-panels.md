# Fix KDE Plasma Panels Not Loading After Boot

## Problem
KDE Plasma panels/taskbar sometimes fail to load after boot, leaving you with no taskbar, system tray, or application menu.

## Solution
Kill and restart `plasmashell`, rebuilding the KDE config cache in between.

```bash
#!/bin/bash
# Fix KDE Plasma panels/menus not loading after boot
# Run this when taskbar/panels are missing

echo "Killing plasmashell..."
kill -9 $(pgrep plasmashell) 2>/dev/null
sleep 2

echo "Rebuilding KDE config cache..."
kbuildsycoca6 2>/dev/null

echo "Waiting for plasmashell to respawn..."
sleep 3

if pgrep plasmashell > /dev/null; then
    echo "plasmashell is running (PID: $(pgrep plasmashell))"
else
    echo "Starting plasmashell..."
    plasmashell --no-respawn &
    disown
    sleep 3
fi

echo "Done. Panels should be visible now."
```

*Originally documented ~Nov 2025.*
