# Kill Stuck Thumbnail KIO Workers

## Problem
Thumbnail `kioworker` processes accumulate in a stopped state (`T`), consuming resources and potentially causing Dolphin/file manager slowdowns.

## Solution
Monitor and kill stuck thumbnail kioworkers when they exceed a threshold. Can be run as a cron job or systemd timer.

```bash
#!/bin/bash
# Kill stuck (stopped state 'T') thumbnail kioworkers to prevent accumulation
COUNT=$(ps -eo pid,stat,args | grep "kioworker.*thumbnail" | grep -v grep | awk '$2 ~ /T/' | wc -l)
if [ "$COUNT" -gt 10 ]; then
    pkill -9 -f "kioworker.*thumbnail"
    logger -t thumb-watchdog "Killed $COUNT stuck thumbnail kioworkers"
fi
```

*Originally documented ~Nov 2025.*
