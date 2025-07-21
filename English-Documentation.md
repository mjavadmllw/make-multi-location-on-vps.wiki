

# Multi-Location Setup Guide for a Single VPS

This guide shows you how to configure multiple geographic locations on a single VPS using Warp+ and Psiphon.

## Features:
- Easy setup with systemd services
- Multiple country options (US, DE, DK, FR, SE, LT, IN, JP, NL, GB, FI, NO, ...)
- SOCKS5 proxy support
- Both Warp+ and Psiphon configurations

## Prerequisites

- A VPS server with root access
- Linux-based OS (preferably Ubuntu/Debian)
- Terminal access

## Warp+ Installation and Setup

### 1. Create directory and download Warp+

```bash
mkdir warp-plus
cd warp-plus
```

For AMD-based systems:
```bash
curl -L -o warp-plus.zip https://github.com/bepass-org/warp-plus/releases/download/v1.2.6/warp-plus_linux-amd64.zip
```

### 2. Install unzip and extract files

```bash
sudo apt install unzip
unzip warp-plus.zip
chmod +x warp-plus
```

### 3. Create Systemd service

Create the service file:
```bash
nano /etc/systemd/system/warp-plus.service
```

Add the following content:

```ini
[Unit]
Description=Run warp-plus on startup
After=network.target

[Service]
ExecStart=/root/warp-plus/warp-plus -4 --scan --cfon --country US --bind 127.0.0.1:9091
Restart=always
User=root
WorkingDirectory=/root/warp-plus/

[Install]
WantedBy=multi-user.target
```

### 4. Enable and start the service

```bash
systemctl enable warp-plus.service
systemctl start warp-plus.service
```

### 5. Test connection

```bash
curl --socks5 127.0.0.1:9091 https://ipinfo.io/json
```

> **Note:** You can change the location by replacing 'US' with other country codes like 'DE', 'DK', 'FR', 'FI', etc.

### Warp-only version (without Psiphon)

To use only Warp, you can create another service:

```ini
[Unit]
Description=Run warp-plus on startup
After=network.target

[Service]
ExecStart=/root/warp-plus/warp-plus -4 --scan --gool --bind 127.0.0.1:9092
Restart=always
User=root
WorkingDirectory=/root/warp-plus/

[Install]
WantedBy=multi-user.target
```

## Psiphon Installation and Setup

### 1. Download and run Psiphon installer

```bash
nano psiphon
```

Copy the script content from [this link](https://github.com/SpherionOS/PsiphonLinux/blob/main/plinstaller2) and paste it into the file.

Then execute:
```bash
sh psiphon
```

### 2. Create Systemd service for Psiphon

```bash
nano /etc/systemd/system/psiphon.service
```

Add the following content:

```ini
[Unit]
Description=Run psiphone on startup
After=network.target

[Service]
ExecStart=/usr/bin/psiphon
Restart=always
User=root
WorkingDirectory=/usr/bin/

[Install]
WantedBy=multi-user.target
```

### 3. Enable and start the service

```bash
systemctl enable psiphon.service
systemctl start psiphon.service
```

> **Note:** To change location in Psiphon, edit the config file:
> ```bash
> nano /etc/psiphon/psiphon.config
> ```
> and modify the country code.

## Final Configuration

After setup, the following ports will be available:
- `127.0.0.1:9091`: Warp + Psiphon
- `127.0.0.1:1081`: Psiphon only
- `127.0.0.1:9092`: Warp only

You can configure these ports as SOCKS5 outbound in your management panel.

## Useful Commands

### Service Management

```bash
systemctl enable [service name]    # Enable service
systemctl start [service name]     # Start service
systemctl stop [service name]      # Stop service
systemctl restart [service name]   # Restart service
systemctl status [service name]    # Check service status
systemctl disable [service name]   # Disable service
```

### System Monitoring

```bash
sudo ss -tulnp    # View open ports and related services
htop              # System resource monitoring
lscpu             # CPU information
```

## Useful Links

- [Warp+ GitHub repository](https://github.com/bepass-org/warp-plus)
- [Psiphon installer](https://github.com/SpherionOS/PsiphonLinux/blob/main/plinstaller2)

> **Note:** Connection speeds may not be optimal due to using free servers.

