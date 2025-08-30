# Installation Guide

This comprehensive guide covers all installation methods and scenarios for LyreBirdAudio.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Installation Methods](#installation-methods)
- [Platform-Specific Instructions](#platform-specific-instructions)
- [Post-Installation Steps](#post-installation-steps)
- [Verification](#verification)
- [Uninstallation](#uninstallation)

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
    systemd \
    mktemp \
    flock \
    coreutils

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
    systemd \
    coreutils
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
2. **MediaMTX Management** - Install/update MediaMTX server
3. **Stream Management** - Configure and control streams
4. **Configuration** - Device settings and mappings
5. **System Service** - Manage systemd service

### Method 2: Manual Installation

For users who prefer manual control over each step.

#### Step 1: Install MediaMTX
```bash
sudo ./install_mediamtx.sh install
```

This installs:
- MediaMTX binary to `/usr/local/bin/mediamtx`
- Configuration to `/etc/mediamtx/mediamtx.yml`
- Working directory at `/var/lib/mediamtx-ffmpeg`

#### Step 2: Configure USB Devices
```bash
# Map USB devices to persistent names
sudo ./usb-audio-mapper.sh

# Follow prompts to map each device
# Reboot after mapping to apply udev rules
```

#### Step 3: Set Up Service
```bash
# Install systemd service
sudo ./mediamtx-stream-manager.sh install

# Enable automatic startup
sudo systemctl enable mediamtx-audio

# Start service
sudo systemctl start mediamtx-audio
```

#### Step 4: Verify Installation
```bash
# Check service status
sudo systemctl status mediamtx-audio

# List active streams
curl http://localhost:9997/v3/paths/list | jq

# Test a stream
ffplay rtsp://localhost:8554/your-stream-name
```

### Method 3: Docker Installation

Docker support is planned for future releases. Currently, bare metal installation is recommended for best USB device compatibility.

## Platform-Specific Instructions

### Raspberry Pi

#### Raspberry Pi 4/5
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y ffmpeg curl wget tar jq alsa-utils usbutils

# Enable USB audio
echo "dtparam=audio=on" | sudo tee -a /boot/config.txt
echo "max_usb_current=1" | sudo tee -a /boot/config.txt

# Install LyreBirdAudio
git clone https://github.com/tomtom215/LyreBirdAudio.git
cd LyreBirdAudio
chmod +x *.sh
sudo ./lyrebird-wizard.sh

# Reboot to apply changes
sudo reboot
```

#### Raspberry Pi Zero 2 W
```bash
# Minimum configuration for single microphone
# Same as above but limit to one USB device
# Consider using powered USB hub
```

### Ubuntu/Debian

```bash
# Update package manager
sudo apt update

# Install dependencies
sudo apt install -y \
    ffmpeg curl wget tar jq \
    alsa-utils usbutils lsof \
    systemd-sysv

# Clone and install
git clone https://github.com/tomtom215/LyreBirdAudio.git
cd LyreBirdAudio
chmod +x *.sh
sudo ./lyrebird-wizard.sh
```

### RHEL/CentOS/Rocky Linux

```bash
# Enable EPEL repository for FFmpeg
sudo yum install -y epel-release
sudo yum config-manager --set-enabled powertools

# Install RPM Fusion for FFmpeg
sudo yum install -y https://download1.rpmfusion.org/free/el/rpmfusion-free-release-8.noarch.rpm

# Install dependencies
sudo yum install -y \
    ffmpeg curl wget tar jq \
    alsa-utils usbutils lsof

# Clone and install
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

# 7. Remove udev rules
sudo rm /etc/udev/rules.d/99-usb-soundcards.rules
sudo udevadm control --reload-rules

# 8. Remove logrotate configuration
sudo rm /etc/logrotate.d/lyrebird-audio
```

### Partial Removal (Keep Configuration)

```bash
# Stop service but keep configuration for reinstallation
sudo systemctl stop mediamtx-audio
sudo systemctl disable mediamtx-audio

# Keep /etc/mediamtx for later use
```

---

**Next:** [Configuration Reference](Configuration-Reference) | **Home:** [Return to Wiki Home](Home)