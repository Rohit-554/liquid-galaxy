# Ubuntu Migration Guide

This guide helps migrate Liquid Galaxy installations from Ubuntu 16.04 to newer Ubuntu versions (20.04, 22.04, 24.04 LTS).

## Key Changes

### Package Updates
- `squid3` → `squid`
- `lsb-core` + `lsb` → `lsb-release`
- `nvidia-361` → `nvidia-driver-470` (or latest)

### Init System Migration
- **Upstart** → **systemd**
- `initctl` commands → `systemctl` commands
- `/etc/init/*.conf` → `/etc/systemd/system/*.service`

### Service Management
- `service squid3 restart` → `systemctl restart squid`
- `service lightdm restart` → `systemctl restart lightdm`

## Migration Steps

### 1. Backup Current System
```bash
sudo cp -r /etc/init /etc/init.backup
sudo cp -r /var/spool/squid3 /var/spool/squid3.backup 2>/dev/null || true
```

### 2. Update Package Sources
```bash
sudo apt update
sudo apt upgrade -f
```

### 3. Install New Packages
```bash
# Remove old packages
sudo apt remove squid3 lsb-core lsb

# Install new packages
sudo apt install squid lsb-release
```

### 4. Migrate Configuration Files
```bash
# Copy squid3 config to squid
sudo cp /etc/squid3/squid.conf /etc/squid/squid.conf 2>/dev/null || true
sudo cp /etc/squid3/cachemgr.conf /etc/squid/cachemgr.conf 2>/dev/null || true

# Update cache directory
sudo mkdir -p /var/spool/squid
sudo mv /var/spool/squid3/* /var/spool/squid/ 2>/dev/null || true
sudo chown -R proxy:proxy /var/spool/squid
```

### 5. Install systemd Services
```bash
# Install new systemd services
sudo cp gnu_linux/etc/systemd/system/*.service /etc/systemd/system/
sudo cp gnu_linux/etc/systemd/system/*.target /etc/systemd/system/
sudo cp gnu_linux/usr/local/bin/liquid-galaxy-start /usr/local/bin/
sudo chmod +x /usr/local/bin/liquid-galaxy-start

# Enable services
sudo systemctl daemon-reload
sudo systemctl enable liquid-galaxy.service
```

### 6. Update Scripts
Run the updated installation script or manually update:
- Update all references to `squid3` → `squid`
- Update service commands to use `systemctl`
- Update file paths from `/var/spool/squid3` to `/var/spool/squid`

### 7. Test Migration
```bash
# Test squid service
sudo systemctl start squid
sudo systemctl status squid

# Test liquid galaxy service
sudo systemctl start liquid-galaxy.service
sudo systemctl status liquid-galaxy.service

# Check logs
journalctl -u liquid-galaxy.service
```

## Troubleshooting

### Squid Issues
If squid fails to start:
```bash
# Check configuration
sudo squid -k parse

# Check permissions
sudo chown -R proxy:proxy /var/spool/squid
sudo chmod -R 755 /var/spool/squid
```

### systemd Service Issues
```bash
# Check service status
sudo systemctl status liquid-galaxy.service

# View logs
journalctl -u liquid-galaxy.service -f

# Restart service
sudo systemctl restart liquid-galaxy.service
```

### Permission Issues
```bash
# Fix file permissions
sudo chown -R lg:lg /home/lg
sudo chmod +x /usr/local/bin/liquid-galaxy-start
```

## Rollback Procedure

If migration fails, to rollback:
```bash
# Restore old squid3 config
sudo mv /var/spool/squid3.backup /var/spool/squid3
sudo apt install squid3

# Disable new services
sudo systemctl disable liquid-galaxy.service
sudo systemctl stop liquid-galaxy.service

# Restore init scripts
sudo cp /etc/init.backup/* /etc/init/
```