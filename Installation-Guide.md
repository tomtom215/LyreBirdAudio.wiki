# Installation Guide

This comprehensive guide covers all installation methods and scenarios for LyreBirdAudio.

## Table of Contents
- [[Prerequisites](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#prerequisites)](#prerequisites)
- [[Installation Methods](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#installation-methods)](#installation-methods)
- [[Platform-Specific Instructions](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#platform-specific-instructions)](#platform-specific-instructions)
- [[Post-Installation Steps](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#post-installation-steps)](#post-installation-steps)
- [[Verification](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#verification)](#verification)
- [[Uninstallation](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#uninstallation)](#uninstallation)

## Prerequisites

### System Requirements

#### Minimum Requirements
- **OS**: Linux with systemd (Ubuntu 20.04+, Debian 10+, RHEL 8+, etc.)
- **Kernel**: 4.15 or newer (for USB audio support)
- **RAM**: 512MB minimum, 1GB recommended
- **Storage**: 100MB for software, 1GB+ for logs
- **CPU**: ARMv7 or x86_64 architecture

#### Required Packages
```bash
# Debian/Ubuntu
sudo apt-get update
sudo apt-get install -y \
    ffmpeg \
    curl \
    wget \
    tar \
    jq \
    alsa-utils \
    usbutils \
    lsof \
    pgrep \
    systemd

# RHEL/CentOS/Fedora
sudo yum install -y \
    ffmpeg \
    curl \
    wget \
    tar \
    jq \
    alsa-utils \
    usbutils \
    lsof \
    procps-ng \
    systemd
```

### User Permissions
- **Root access required** for installation
- **Audio group** must exist (critical for v1.1.0+)
```bash
# Check if audio group exists
getent group audio || sudo groupadd audio

# Add current user to audio group (optional)
sudo usermod -a -G audio $USER
```

### Network Requirements
- **Outbound HTTPS** for downloading MediaMTX
- **Inbound ports** (configure firewall):
  - 8554/tcp & udp: RTSP streaming
  - 9997/tcp: MediaMTX API
  - 9998/tcp: Metrics (optional)

## Installation Methods

### Method 1: Interactive Wizard (Recommended)

The setup wizard provides the easiest installation experience with automatic error recovery.

```bash
# Clone repository
git clone https://github.com/tomtom215/LyreBirdAudio.git
cd LyreBirdAudio

# Make scripts executable
chmod +x *.sh

# Launch wizard
sudo ./lyrebird-wizard.sh
```

#### Wizard Options
1. **Quick Setup** - Complete guided installation for new users
2. **MediaMTX Management** - Install, update, or uninstall MediaMTX
3. **Stream Management** - Control and monitor streams
4. **USB Device Management** - Map devices to friendly names
5. **Configuration & Backup** - Manage settings
6. **Troubleshooting** - Debug issues

#### Quick Setup Process
The wizard will:
1. Check system requirements
2. Install MediaMTX binary
3. Detect USB audio devices
4. Guide through device mapping (optional)
5. Configure stream manager
6. Create systemd service
7. Start audio streams
8. Verify operation

### Method 2: Script-Based Installation

For automated deployments or when the wizard isn't suitable.

```bash
# 1. Clone repository
git clone https://github.com/tomtom215/LyreBirdAudio.git
cd LyreBirdAudio
chmod +x *.sh

# 2. Install MediaMTX
sudo ./install_mediamtx.sh install

# 3. Map USB devices (optional but recommended)
sudo ./usb-audio-mapper.sh
# Follow prompts for each device
# IMPORTANT: Reboot after mapping each device

# 4. Install stream manager service
sudo ./mediamtx-stream-manager.sh install

# 5. Enable service for automatic startup
sudo systemctl enable mediamtx-audio

# 6. Start the service
sudo systemctl start mediamtx-audio

# 7. Check status
sudo ./mediamtx-stream-manager.sh status
```

### Method 3: Docker Installation

For containerized deployments (community contribution).

```dockerfile
# Dockerfile example
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    ffmpeg curl wget tar jq alsa-utils usbutils \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY . .
RUN chmod +x *.sh

# Install MediaMTX
RUN ./install_mediamtx.sh install

# Note: USB device access requires --privileged flag
CMD ["./mediamtx-stream-manager.sh", "start"]
```

```bash
# Build and run
docker build -t lyrebird-audio .
docker run --privileged -v /dev/bus/usb:/dev/bus/usb \
    -p 8554:8554 -p 9997:9997 \
    lyrebird-audio
```

## Platform-Specific Instructions

### Raspberry Pi

#### Raspberry Pi 4/5
```bash
# Enable USB audio support
sudo raspi-config
# Advanced Options → Audio → Force 3.5mm jack

# Increase USB current limit (for multiple devices)
echo "max_usb_current=1" | sudo tee -a /boot/config.txt

# Install prerequisites
sudo apt-get update
sudo apt-get install -y ffmpeg alsa-utils usbutils

# Clone and install
git clone https://github.com/tomtom215/LyreBirdAudio.git
cd LyreBirdAudio
chmod +x *.sh
sudo ./lyrebird-wizard.sh
```

**Important**: Maximum 2 USB microphones due to bandwidth limitations

#### Raspberry Pi Zero W
- Maximum 1 USB microphone
- Use USB OTG adapter
- Consider network bandwidth limitations

### Ubuntu Server

```bash
# Update system
sudo apt-get update && sudo apt-get upgrade -y

# Install prerequisites
sudo apt-get install -y \
    ffmpeg curl wget tar jq \
    alsa-utils usbutils lsof

# Disable PulseAudio if present (optional)
systemctl --user stop pulseaudio
systemctl --user disable pulseaudio

# Install LyreBirdAudio
git clone https://github.com/tomtom215/LyreBirdAudio.git
cd LyreBirdAudio
chmod +x *.sh
sudo ./lyrebird-wizard.sh
```

### Debian

```bash
# Enable non-free repositories for codecs
sudo sed -i 's/main/main contrib non-free/g' /etc/apt/sources.list

# Update and install
sudo apt-get update
sudo apt-get install -y ffmpeg curl wget tar jq alsa-utils usbutils

# Continue with standard installation
git clone https://github.com/tomtom215/LyreBirdAudio.git
cd LyreBirdAudio
chmod +x *.sh
sudo ./lyrebird-wizard.sh
```

### RHEL/CentOS/Rocky Linux

```bash
# Enable EPEL repository
sudo yum install -y epel-release

# Enable RPM Fusion for FFmpeg
sudo yum install -y https://download1.rpmfusion.org/free/el/rpmfusion-free-release-8.noarch.rpm

# Install prerequisites
sudo yum install -y ffmpeg curl wget tar jq alsa-utils usbutils

# Install LyreBirdAudio
git clone https://github.com/tomtom215/LyreBirdAudio.git
cd LyreBirdAudio
chmod +x *.sh
sudo ./lyrebird-wizard.sh
```

## Post-Installation Steps

### 1. Configure Environment Variables

For production deployments, set optimal environment variables:

```bash
sudo systemctl edit mediamtx-audio

# Add these lines:
[Service]
Environment="USB_STABILIZATION_DELAY=10"
Environment="RESTART_STABILIZATION_DELAY=15"
Environment="DEVICE_TEST_ENABLED=false"
Environment="STREAM_STARTUP_DELAY=10"
Environment="PARALLEL_STREAM_START=false"
```

### 2. Configure Firewall

```bash
# UFW (Ubuntu)
sudo ufw allow 8554/tcp
sudo ufw allow 8554/udp
sudo ufw allow 9997/tcp

# firewalld (RHEL/CentOS)
sudo firewall-cmd --permanent --add-port=8554/tcp
sudo firewall-cmd --permanent --add-port=8554/udp
sudo firewall-cmd --permanent --add-port=9997/tcp
sudo firewall-cmd --reload
```

### 3. Set Up Log Rotation

```bash
# Create logrotate configuration
sudo tee /etc/logrotate.d/lyrebird-audio << EOF
/var/log/mediamtx*.log
/var/lib/mediamtx-ffmpeg/*.log
{
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 644 root root
    sharedscripts
    postrotate
        systemctl reload mediamtx-audio 2>/dev/null || true
    endscript
}
EOF
```

### 4. Enable Automatic Startup

```bash
# Enable service
sudo systemctl enable mediamtx-audio

# Verify it's enabled
sudo systemctl is-enabled mediamtx-audio
```

## Verification

### Check Installation

```bash
# 1. Check MediaMTX binary
/usr/local/bin/mediamtx --version

# 2. Check service status
sudo systemctl status mediamtx-audio

# 3. Check running processes
ps aux | grep -E "(mediamtx|ffmpeg)"

# 4. Check listening ports
sudo lsof -i :8554
sudo lsof -i :9997

# 5. List active streams
curl http://localhost:9997/v3/paths/list | jq

# 6. Test a stream
ffplay rtsp://localhost:8554/[stream-name]
```

### Verify USB Devices

```bash
# List USB audio devices
arecord -l

# Check device mapping
cat /etc/udev/rules.d/99-usb-soundcards.rules

# Check device names in /proc
cat /proc/asound/cards
```

## Uninstallation

### Complete Removal

```bash
# 1. Stop and disable service
sudo systemctl stop mediamtx-audio
sudo systemctl disable mediamtx-audio

# 2. Remove service file
sudo rm /etc/systemd/system/mediamtx-audio.service
sudo systemctl daemon-reload

# 3. Uninstall MediaMTX
sudo ./install_mediamtx.sh uninstall

# 4. Remove configuration
sudo rm -rf /etc/mediamtx

# 5. Remove working directories
sudo rm -rf /var/lib/mediamtx-ffmpeg

# 6. Remove logs
sudo rm -f /var/log/mediamtx*

# 7. Remove USB device mappings
sudo rm -f /etc/udev/rules.d/99-usb-soundcards.rules
sudo udevadm control --reload-rules
```

### Partial Removal (Keep Configuration)

```bash
# Stop service but keep configuration
sudo systemctl stop mediamtx-audio
sudo systemctl disable mediamtx-audio

# Keep configuration files for later reinstallation
sudo cp -r /etc/mediamtx /etc/mediamtx.backup
```

## Troubleshooting Installation

### Common Issues

#### "audio group doesn't exist"
```bash
sudo groupadd audio
```

#### "Permission denied" errors
```bash
# Ensure running as root
sudo -i
# Or use sudo for each command
```

#### "MediaMTX binary not found"
```bash
# Reinstall MediaMTX
sudo ./install_mediamtx.sh install
```

#### "No USB audio devices detected"
```bash
# Check USB devices
lsusb
arecord -l

# Check kernel modules
lsmod | grep snd_usb_audio

# Load USB audio module if missing
sudo modprobe snd_usb_audio
```

#### Service fails to start
```bash
# Check logs
sudo journalctl -u mediamtx-audio -n 50

# Check for port conflicts
sudo lsof -i :8554

# Manual cleanup and restart
sudo pkill -9 mediamtx ffmpeg
sudo rm -f /var/run/mediamtx*
sudo systemctl start mediamtx-audio
```

## Next Steps

- [Configuration Reference](Configuration-Reference) - Configure audio settings
- [USB Device Mapping](USB-Device-Mapping) - Set up friendly device names
- [Stream Management](Stream-Management) - Control your streams
- [Performance Tuning](Performance-Tuning) - Optimize for production

---

**Need help?** Check the [Troubleshooting Guide](Troubleshooting-Guide) or [[open an issue](https://github.com/tomtom215/LyreBirdAudio/issues/new)](https://github.com/tomtom215/LyreBirdAudio/issues/new).