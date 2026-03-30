# Speed Up Linux Boot by Deferring Services

## Problem
Services like Docker, Samba, and PostgreSQL block the boot process unnecessarily, adding minutes before reaching the desktop.

## Solution
Create systemd drop-in overrides that defer non-critical services to start after `graphical.target`.

### Batch Defer Multiple Services

```bash
for service in docker smbd snapper-boot nfs-server postgresql@; do
    sudo mkdir -p /etc/systemd/system/${service}.service.d
    sudo tee /etc/systemd/system/${service}.service.d/defer-boot.conf << 'EOF'
[Unit]
After=graphical.target
EOF
done
sudo systemctl daemon-reload
```

### Services Safe to Defer

| Service | Purpose |
|---------|---------|
| `docker.service` | Container runtime |
| `smbd.service` | Samba file sharing |
| `nfs-server.service` | NFS file sharing |
| `postgresql@.service` | Database server |
| `cups.service` | Printing |
| `snapper-boot.service` | Btrfs snapshots |

### Do NOT Defer
NetworkManager, dbus, systemd-logind, sddm/gdm, polkit.

### Results
Reduced time-to-desktop from ~2m45s to under 30s on a system with Docker, Samba, PostgreSQL, NFS.

*Originally documented ~Dec 2025.*
