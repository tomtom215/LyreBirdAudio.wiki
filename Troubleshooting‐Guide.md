# Troubleshooting Guide

Comprehensive troubleshooting guide for LyreBirdAudio issues.

## Table of Contents
- [Quick Diagnostics](#quick-diagnostics)
- [Common Issues](#common-issues)
- [Service Issues](#service-issues)
- [Stream Issues](#stream-issues)
- [USB Device Issues](#usb-device-issues)
- [Network Issues](#network-issues)
- [Performance Issues](#performance-issues)
- [Audio Quality Issues](#audio-quality-issues)
- [Emergency Recovery](#emergency-recovery)
- [Debug Information Collection](#debug-information-collection)

## Quick Diagnostics

### Diagnostic Script

Save and run this diagnostic script for a quick system check:

```bash
#!/bin/bash
echo "=== LyreBirdAudio Diagnostics ==="
echo
echo "System Information:"
uname -a
echo

# Check service
echo -n "Service Status: "
if systemctl is-active --quiet mediamtx-audio; then
    echo "Running"
else
    echo "Not running"
fi

# Check MediaMTX
echo -n "MediaMTX Binary: "
if [ -x /usr/local/bin/mediamtx ]; then
    echo "Installed"
else
    echo "Missing"
fi

# Check ports
echo -n "RTSP Port 8554: "
if lsof -i :8554 >/dev/null 2>&1; then
    echo "Listening"
else
    echo "Not listening"
fi

echo -n "API Port 9997: "
if lsof -i :9997 >/dev/null 2>&1; then
    echo "Listening"
else
    echo "Not listening"
fi

# Check USB devices
echo
echo "USB Audio Devices:"
arecord -l 2>/dev/null | grep "^card" || echo "None found"

# Check running processes
echo
echo "Related Processes:"
ps aux | grep -E "(mediamtx|ffmpeg)" | grep -v grep || echo "None running"

# Check logs for errors
echo
echo "Recent Errors (last 10):"
journalctl -u mediamtx-audio --no-pager -n 10 | grep -i error || echo "No recent errors"
```

## Common Issues

### Issue: No Streams Available

**Symptoms:**
- `curl http://localhost:9997/v3/paths/list` returns empty
- No FFmpeg processes running

**Solutions:**
1. Check USB devices are connected:
```bash
arecord -l
lsusb | grep -i audio
```

2. Restart the service:
```bash
sudo systemctl restart mediamtx-audio
```

3. Check for errors in logs:
```bash
sudo journalctl -u mediamtx-audio -n 50
```

4. Manually test a device:
```bash
ffmpeg -f alsa -i hw:1,0 -f null -
```

### Issue: Streams Keep Restarting

**Symptoms:**
- Streams appear and disappear
- Log shows "stream ended" repeatedly

**Solutions:**
1. Disable device testing:
```bash
sudo systemctl edit mediamtx-audio
# Add:
[Service]
Environment="DEVICE_TEST_ENABLED=false"
```

2. Increase stabilization delays:
```bash
[Service]
Environment="USB_STABILIZATION_DELAY=15"
Environment="RESTART_STABILIZATION_DELAY=20"
```

3. Check USB power:
```bash
# Use powered USB hub
# Check power consumption
lsusb -v | grep MaxPower
```

### Issue: Cannot Access Streams

**Symptoms:**
- FFmpeg running but cannot connect
- "Connection refused" errors

**Solutions:**
1. Check firewall:
```bash
sudo ufw status
sudo iptables -L
```

2. Verify MediaMTX is running:
```bash
ps aux | grep mediamtx
sudo lsof -i :8554
```

3. Test locally first:
```bash
ffplay rtsp://localhost:8554/stream-name
```

## Service Issues

### Service Won't Start

**Check prerequisites:**
```bash
# Check audio group exists
getent group audio

# Check script permissions
ls -la /usr/local/bin/mediamtx-stream-manager.sh

# Check MediaMTX installation
/usr/local/bin/mediamtx --version
```

**Fix permissions:**
```bash
chmod +x /usr/local/bin/*.sh
chown root:root /usr/local/bin/*.sh
```

### Service Crashes Immediately

**Check logs:**
```bash
sudo journalctl -u mediamtx-audio -n 100
```

**Common causes:**
- Missing dependencies
- Port already in use
- Permission issues

**Solutions:**
```bash
# Check port conflicts
sudo lsof -i :8554
sudo lsof -i :9997

# Kill conflicting processes
sudo pkill mediamtx
sudo pkill ffmpeg

# Restart service
sudo systemctl restart mediamtx-audio
```

## Stream Issues

### Stream Has No Audio

**Test the device directly:**
```bash
# Record test audio
arecord -D plughw:1,0 -f cd test.wav -d 5

# Play back test
aplay test.wav
```

**Check ALSA configuration:**
```bash
cat /proc/asound/cards
amixer -c 1
```

### Stream Lag/Delay

**Reduce latency:**
```bash
# In /etc/mediamtx/audio-devices.conf
DEVICE_NAME_ALSA_BUFFER=50000
DEVICE_NAME_ALSA_PERIOD=10000
```

**Use TCP transport:**
```yaml
# In /etc/mediamtx/mediamtx.yml
rtspTransports: [tcp]
```

### Stream Drops/Disconnects

**Increase timeouts:**
```yaml
# In /etc/mediamtx/mediamtx.yml
readTimeout: 1200s
writeTimeout: 1200s
```

**Check network stability:**
```bash
ping -c 100 stream-client-ip
iperf3 -s  # On server
iperf3 -c server-ip  # On client
```

## USB Device Issues

### Device Not Detected

**Check USB connection:**
```bash
# List all USB devices
lsusb

# Check kernel messages
dmesg | tail -50

# Check audio devices
cat /proc/asound/cards
```

**Reset USB subsystem:**
```bash
# Find USB device
lsusb -t

# Reset specific USB device
echo -n "0000:00:14.0" > /sys/bus/pci/drivers/xhci_hcd/unbind
echo -n "0000:00:14.0" > /sys/bus/pci/drivers/xhci_hcd/bind
```

### Device Name Changes

**Create persistent mapping:**
```bash
sudo ./usb-audio-mapper.sh
# Follow prompts
# Reboot after mapping
```

**Verify mapping:**
```bash
cat /etc/udev/rules.d/99-usb-soundcards.rules
udevadm info -a -p $(udevadm info -q path -n /dev/snd/controlC1)
```

### USB Bandwidth Issues

**Check USB topology:**
```bash
lsusb -t
```

**Solutions:**
- Distribute devices across USB controllers
- Use USB 3.0 ports
- Reduce audio quality settings
- Use powered USB hub

## Network Issues

### Cannot Connect Remotely

**Check firewall:**
```bash
# Ubuntu/Debian
sudo ufw status
sudo ufw allow 8554

# RHEL/CentOS
sudo firewall-cmd --list-all
sudo firewall-cmd --add-port=8554/tcp --permanent
```

**Check binding address:**
```yaml
# In /etc/mediamtx/mediamtx.yml
rtspAddress: :8554  # Binds to all interfaces
# NOT rtspAddress: 127.0.0.1:8554
```

### High Network Usage

**Optimize settings:**
```bash
# Reduce quality in /etc/mediamtx/audio-devices.conf
DEVICE_NAME_BITRATE=64k
DEVICE_NAME_SAMPLE_RATE=22050
DEVICE_NAME_CHANNELS=1
```

**Enable compression:**
```yaml
# Use efficient codec
DEVICE_NAME_CODEC=opus
```

## Performance Issues

### High CPU Usage

**Check process usage:**
```bash
top -p $(pgrep -d, "ffmpeg|mediamtx")
htop
```

**Optimize settings:**
```bash
# Reduce processing load
DEVICE_NAME_SAMPLE_RATE=22050
DEVICE_NAME_CODEC=opus
DEVICE_NAME_BITRATE=64k
```

### Memory Leaks

**Monitor memory:**
```bash
# Watch memory usage
watch -n 1 'ps aux | grep -E "(mediamtx|ffmpeg)" | grep -v grep'

# Check for zombie processes
ps aux | grep defunct
```

**Restart periodically:**
```bash
# Add to crontab
0 3 * * * systemctl restart mediamtx-audio
```

## Audio Quality Issues

### Distorted Audio

**Check input levels:**
```bash
# Monitor levels
alsamixer -c 1
```

**Adjust capture settings:**
```bash
# Reduce input gain
amixer -c 1 sset Mic 50%
```

### Crackling/Popping

**Increase buffer sizes:**
```bash
DEVICE_NAME_ALSA_BUFFER=200000
DEVICE_NAME_ALSA_PERIOD=50000
DEVICE_NAME_THREAD_QUEUE=16384
```

**Check USB power:**
- Use powered hub
- Avoid USB extension cables
- Connect directly to computer

## Emergency Recovery

### Complete Reset

```bash
#!/bin/bash
# Emergency recovery script

echo "Stopping all services..."
sudo systemctl stop mediamtx-audio
sudo pkill -9 mediamtx
sudo pkill -9 ffmpeg

echo "Cleaning up..."
sudo rm -f /var/run/mediamtx-audio.pid
sudo rm -f /var/lib/mediamtx-ffmpeg/*.pid
sudo rm -f /tmp/mediamtx-stream-manager.lock

echo "Resetting USB devices..."
sudo modprobe -r snd_usb_audio
sleep 2
sudo modprobe snd_usb_audio

echo "Starting fresh..."
sudo systemctl start mediamtx-audio

echo "Recovery complete. Check status:"
sudo systemctl status mediamtx-audio
```

### Backup Configuration

```bash
# Backup all configuration
sudo tar -czf lyrebird-backup-$(date +%Y%m%d).tar.gz \
  /etc/mediamtx \
  /etc/udev/rules.d/99-usb-soundcards.rules \
  /etc/systemd/system/mediamtx-audio.service
```

### Restore Configuration

```bash
# Restore from backup
sudo tar -xzf lyrebird-backup-YYYYMMDD.tar.gz -C /
sudo systemctl daemon-reload
sudo udevadm control --reload-rules
sudo systemctl restart mediamtx-audio
```

## Debug Information Collection

### Generate Debug Bundle

```bash
#!/bin/bash
# Create debug information bundle

DEBUG_DIR=~/lyrebird-debug-$(date +%Y%m%d-%H%M%S)
mkdir -p $DEBUG_DIR

# System info
uname -a > $DEBUG_DIR/system.txt
lsb_release -a >> $DEBUG_DIR/system.txt 2>&1

# Service status
systemctl status mediamtx-audio > $DEBUG_DIR/service-status.txt 2>&1

# Logs
journalctl -u mediamtx-audio -n 1000 > $DEBUG_DIR/service-logs.txt
cp /var/log/mediamtx* $DEBUG_DIR/ 2>/dev/null

# USB devices
lsusb -v > $DEBUG_DIR/usb-devices.txt 2>&1
arecord -l > $DEBUG_DIR/audio-devices.txt 2>&1

# Processes
ps aux | grep -E "(mediamtx|ffmpeg)" > $DEBUG_DIR/processes.txt

# Network
ss -tlnp > $DEBUG_DIR/network.txt 2>&1

# Configuration
sudo cp -r /etc/mediamtx $DEBUG_DIR/
sudo cp /etc/udev/rules.d/99-usb-soundcards.rules $DEBUG_DIR/ 2>/dev/null

# Create archive
tar -czf $DEBUG_DIR.tar.gz -C ~ $(basename $DEBUG_DIR)
echo "Debug bundle created: $DEBUG_DIR.tar.gz"
```

### Reporting Issues

When reporting issues on GitHub, include:
1. Debug bundle (above)
2. Steps to reproduce
3. Expected vs actual behavior
4. Hardware details (USB devices, system specs)
5. Network topology (if relevant)

---

**Need immediate help?** Try the [Emergency Recovery](#emergency-recovery) steps or check the [FAQ](FAQ).