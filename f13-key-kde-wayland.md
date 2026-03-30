# F13 Key Not Recognized on KDE Plasma (Wayland)

## Problem
F13 key (sent via input-remapper from a macropad) was not being recognized by KDE for keyboard shortcuts, while F14-F18 worked fine.

## Environment
- Ubuntu 25.04, KDE Plasma on Wayland
- CH57x-based 6-button macropad with input-remapper

## Root Cause
In `/usr/share/X11/xkb/symbols/inet`, F13 is mapped to `XF86Tools`, which KDE doesn't recognize as a bindable shortcut key. F14-F18 map to `XF86Launch*` keys which work fine.

## Fix
Modify `/usr/share/X11/xkb/symbols/inet` line 193:

**Before:**
```
key <FK13>   {      [ XF86Tools         ]       };
```

**After:**
```
key <FK13>   {      [ F13               ]       };
```

Back up the file first. Note: this change is overwritten on `xkb-data` package updates.

*Originally documented ~Nov 2025.*
