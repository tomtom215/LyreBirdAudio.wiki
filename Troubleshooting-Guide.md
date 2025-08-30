# Troubleshooting Guide

Comprehensive troubleshooting guide for diagnosing and resolving LyreBirdAudio issues.

## Table of Contents
- [[Quick Diagnosis](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#quick-diagnosis)](#quick-diagnosis)
- [[Common Issues](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#common-issues)](#common-issues)
- [[USB Device Issues](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#usb-device-issues)](#usb-device-issues)
- [[Stream Problems](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#stream-problems)](#stream-problems)
- [[Audio Quality Issues](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#audio-quality-issues)](#audio-quality-issues)
- [[Service and System Issues](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#service-and-system-issues)](#service-and-system-issues)
- [[Network Issues](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#network-issues)](#network-issues)
- [[Performance Problems](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#performance-problems)](#performance-problems)
- [[Advanced Debugging](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#advanced-debugging)](#advanced-debugging)
- [[Emergency Recovery](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#emergency-recovery)](#emergency-recovery)

## Quick Diagnosis

### System Health Check Script
```bash
#!/bin/bash
# Quick health check
echo "=== LyreBirdAudio Health Check ==="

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

# Check USB devices
echo -n "USB Audio Devices: "
device_count=$(arecord -l 2>/dev/null | grep -c "^card")
echo "$device_count detected"

# Check ports
echo -n "RTSP Port 8554: "
if lsof -i :8554 >/dev/null 2>&1; then
    echo "Listening"
else
    echo "Not listening"
fi

# Check streams
echo -n "Active Streams: "
if command -v curl >/dev/null 2>&1; then
    stream_count=$(curl -s http://localhost:9997/v3/paths/list 2>/dev/null | jq '.items | length' 2>/dev/null || echo "0")
    echo "$stream_count"
else
    echo "Cannot check (curl not installed)"
fi

# Check logs for errors
echo -n "Recent Errors: "
error_count=$(journalctl -u mediamtx-audio --since "10 minutes ago" 2>/dev/null | grep -c ERROR || echo "0")
echo "$error_count in last 10 minutes"

echo "=== End Health Check ==="
```

### Using the Wizard Diagnostics
```bash
sudo ./lyrebird-wizard.sh
# Select: 6 (Troubleshooting)
# Select: 7 (Run Full Diagnostics)
```

## Common Issues

### Issue: No Streams Available

**Symptoms:**
- No RTSP URLs working
- API returns empty list
- FFmpeg processes not running

**Diagnosis:**
```bash
# Check if service is running
sudo systemctl status mediamtx-audio

# Check for USB devices
arecord -l

# Check for FFmpeg processes
ps aux | grep ffmpeg

# Check logs
sudo journalctl -u mediamtx-audio -n 50
```

**Solutions:**

1. **No USB devices detected:**
```bash
# Check USB connections
lsusb

# Load USB audio module
sudo modprobe snd_usb_audio

# Check for device files
ls -la /dev/snd/
```

2. **Service not running:**
```bash
# Start service
sudo systemctl start mediamtx-audio

# If fails, check why
sudo journalctl -u mediamtx-audio -n 100
```

3. **FFmpeg not starting:**
```bash
# Check wrapper scripts
ls -la /var/lib/mediamtx-ffmpeg/

# Check FFmpeg logs
tail -f /var/lib/mediamtx-ffmpeg/*.log

# Test FFmpeg manually
ffmpeg -f alsa -i hw:0,0 -t 5 test.wav
```

### Issue: Streams Keep Restarting

**Symptoms:**
- Streams work briefly then stop
- Constant reconnection messages
- High CPU usage

**Diagnosis:**
```bash
# Check restart frequency
grep "restart" /var/log/mediamtx-audio-manager.log | tail -20

# Check FFmpeg exit codes
grep "exit" /var/lib/mediamtx-ffmpeg/*.log

# Monitor in real-time
sudo ./mediamtx-stream-manager.sh monitor
```

**Solutions:**

1. **Device instability:**
```bash
# Disable device testing
sudo systemctl edit mediamtx-audio
# Add:
[Service]
Environment="DEVICE_TEST_ENABLED=false"

# Increase buffer sizes
# Edit /etc/mediamtx/audio-devices.conf
DEVICE_NAME_ALSA_BUFFER=200000
DEVICE_NAME_THREAD_QUEUE=16384
```

2. **USB power issues:**
```bash
# For Raspberry Pi, increase USB current
echo "max_usb_current=1" | sudo tee -a /boot/config.txt
sudo reboot

# Use powered USB hub
```

3. **Format incompatibility:**
```bash
# Force compatible format
# Edit /etc/mediamtx/audio-devices.conf
DEVICE_NAME_FORMAT=s16le
DEVICE_NAME_SAMPLE_RATE=44100
DEVICE_NAME_CHANNELS=1
```

### Issue: Poor Audio Quality

**Symptoms:**
- Crackling or popping sounds
- Dropouts or gaps
- Distorted audio

**Solutions:**

1. **Adjust buffer sizes:**
```bash
# Edit /etc/mediamtx/audio-devices.conf
DEVICE_NAME_ALSA_BUFFER=200000  # Increase for stability
DEVICE_NAME_ALSA_PERIOD=40000   # Increase period size
DEVICE_NAME_THREAD_QUEUE=32768  # Larger queue
```

2. **Lower sample rate:**
```bash
DEVICE_NAME_SAMPLE_RATE=44100  # or 22050 for low-end devices
```

3. **Change codec:**
```bash
DEVICE_NAME_CODEC=aac  # Try different codec
DEVICE_NAME_BITRATE=192k  # Increase bitrate
```

## USB Device Issues

### Device Not Detected

```bash
# Check kernel messages
dmesg | grep -i usb | tail -20

# Check ALSA detection
cat /proc/asound/cards

# List USB devices
lsusb -v | grep -A 10 -i audio

# Check permissions
ls -la /dev/snd/
```

**Solutions:**
```bash
# Reload USB modules
sudo modprobe -r snd_usb_audio
sudo modprobe snd_usb_audio

# Reset USB subsystem
sudo sh -c "echo 0 > /sys/bus/usb/devices/usb1/authorized"
sleep 2
sudo sh -c "echo 1 > /sys/bus/usb/devices/usb1/authorized"
```

### Device Naming Issues

**Problem:** Streams have ugly names like "usb_audio_device_usb_0d8c_0014"

**Solution:**
```bash
# Map device to friendly name
sudo ./usb-audio-mapper.sh

# Or manually create udev rule
sudo nano /etc/udev/rules.d/99-usb-soundcards.rules
# Add:
SUBSYSTEM=="sound", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0014", ATTR{id}="conference-mic"

# Reload and reboot
sudo udevadm control --reload-rules
sudo reboot
```

### Multiple Identical Devices

**Problem:** Can't distinguish between identical USB microphones

**Solution:**
```bash
# Use USB port-based mapping
sudo ./usb-audio-mapper.sh
# Choose option to include USB port in mapping

# Or manually with port path
SUBSYSTEM=="sound", KERNELS=="3-1.2", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0014", ATTR{id}="room-1-mic"
SUBSYSTEM=="sound", KERNELS=="3-1.3", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0014", ATTR{id}="room-2-mic"
```

## Stream Problems

### Stream Not Accessible

```bash
# Test stream directly
ffplay rtsp://localhost:8554/stream-name

# Check with curl
curl -v rtsp://localhost:8554/stream-name

# Check MediaMTX API
curl http://localhost:9997/v3/paths/get/stream-name | jq
```

### Stream Latency Issues

**Reduce latency:**
```bash
# Edit /etc/mediamtx/audio-devices.conf
DEVICE_NAME_ALSA_BUFFER=50000   # Smaller buffer
DEVICE_NAME_ALSA_PERIOD=10000   # Smaller period
DEVICE_NAME_CODEC=opus           # Low-latency codec

# For MediaMTX (mediamtx.yml)
readTimeout: 10s
writeTimeout: 10s
```

### No Audio in Stream

```bash
# Test device directly
arecord -D hw:0,0 -f S16_LE -r 48000 -c 2 -d 5 test.wav
aplay test.wav

# Check FFmpeg command
ps aux | grep ffmpeg
# Look for correct device in command

# Check volume levels
alsamixer
# Press F4 for capture, adjust levels
```

## Audio Quality Issues

### Crackling/Popping

**Causes and solutions:**

1. **USB bandwidth:**
```bash
# Reduce quality settings
DEVICE_NAME_SAMPLE_RATE=22050
DEVICE_NAME_CHANNELS=1
DEVICE_NAME_BITRATE=64k
```

2. **Buffer underruns:**
```bash
# Increase buffers
DEVICE_NAME_ALSA_BUFFER=500000
DEVICE_NAME_THREAD_QUEUE=65536
```

3. **CPU overload:**
```bash
# Check CPU usage
top -p $(pgrep -d, ffmpeg)

# Reduce CPU load
DEVICE_NAME_CODEC=pcm  # No encoding
# Or use hardware encoding if available
```

### Echo or Feedback

```bash
# Reduce microphone gain
alsamixer
# Press F4, reduce capture level

# Use noise cancellation
# Add to FFmpeg wrapper (advanced)
-af "anlmdn=s=7:p=0.002:r=0.002:m=15"
```

## Service and System Issues

### Service Won't Start

```bash
# Check for errors
sudo journalctl -u mediamtx-audio -n 100

# Common issues:

# 1. Port already in use
sudo lsof -i :8554
# Kill the process or change port

# 2. Missing audio group
sudo groupadd audio

# 3. Permission issues
sudo chown root:audio /var/lib/mediamtx-ffmpeg
sudo chmod 775 /var/lib/mediamtx-ffmpeg

# 4. Corrupted PID files
sudo rm -f /var/run/mediamtx*
sudo rm -f /var/lib/mediamtx-ffmpeg/*.pid
```

### Service Crashes

```bash
# Enable core dumps
ulimit -c unlimited

# Increase service limits
sudo systemctl edit mediamtx-audio
[Service]
LimitNOFILE=65536
LimitNPROC=4096
RestartSec=60
StartLimitBurst=10

# Check system resources
free -h
df -h
```

### System Resource Issues

```bash
# Check memory usage
ps aux | grep -E "(mediamtx|ffmpeg)" | awk '{sum+=$6} END {print sum/1024 " MB"}'

# Check file descriptors
ls /proc/$(pgrep mediamtx)/fd | wc -l

# Optimize memory usage
# Reduce thread queues and buffers
DEVICE_NAME_THREAD_QUEUE=4096
DEVICE_NAME_FIFO_SIZE=524288
```

## Network Issues

### Port Access Problems

```bash
# Check firewall
sudo ufw status
sudo iptables -L -n | grep 8554

# Allow ports
sudo ufw allow 8554/tcp
sudo ufw allow 8554/udp
sudo ufw allow 9997/tcp

# Test locally vs remotely
curl http://localhost:9997/v3/paths/list  # Should work
curl http://YOUR_IP:9997/v3/paths/list   # May be blocked
```

### Stream Connection Issues

```bash
# Test TCP vs UDP
ffplay -rtsp_transport tcp rtsp://localhost:8554/stream-name
ffplay -rtsp_transport udp rtsp://localhost:8554/stream-name

# Force TCP in MediaMTX
# Edit mediamtx.yml
rtspTransports: [tcp]  # Remove udp if causing issues
```

## Performance Problems

### High CPU Usage

```bash
# Identify CPU consumers
top -H -p $(pgrep -d, "mediamtx|ffmpeg")

# Optimization strategies:

# 1. Use more efficient codec
DEVICE_NAME_CODEC=opus
DEVICE_NAME_BITRATE=64k

# 2. Reduce sample rate
DEVICE_NAME_SAMPLE_RATE=22050

# 3. Disable unnecessary processing
Environment="DEVICE_TEST_ENABLED=false"

# 4. CPU affinity (advanced)
taskset -c 0-1 ffmpeg ...  # Limit to cores 0-1
```

### Memory Leaks

```bash
# Monitor memory over time
while true; do
    ps aux | grep mediamtx | grep -v grep | awk '{print $6}'
    sleep 60
done

# Enable memory limits
sudo systemctl edit mediamtx-audio
[Service]
MemoryMax=1G
MemorySwapMax=0
```

## Advanced Debugging

### Enable Debug Logging

```bash
# Via systemd
sudo systemctl edit mediamtx-audio
[Service]
Environment="DEBUG=true"

# Restart and watch logs
sudo systemctl restart mediamtx-audio
sudo journalctl -u mediamtx-audio -f
```

### Capture FFmpeg Commands

```bash
# Find exact FFmpeg command
ps aux | grep ffmpeg | grep -v grep

# Or from wrapper scripts
cat /var/lib/mediamtx-ffmpeg/*.sh

# Test command manually
# Copy the ffmpeg command and run it directly
```

### Analyze Core Dumps

```bash
# Enable core dumps
ulimit -c unlimited
echo "/tmp/core-%e-%p-%t" | sudo tee /proc/sys/kernel/core_pattern

# When crash occurs
gdb /usr/bin/ffmpeg /tmp/core-ffmpeg-*
(gdb) bt  # Backtrace
(gdb) info registers
```

### Network Packet Capture

```bash
# Capture RTSP traffic
sudo tcpdump -i any -w rtsp.pcap port 8554

# Analyze with Wireshark
wireshark rtsp.pcap
# Filter: rtsp or rtp
```

## Emergency Recovery

### Complete Reset

```bash
#!/bin/bash
# Emergency reset script
echo "Performing emergency reset..."

# Stop everything
sudo systemctl stop mediamtx-audio
sudo pkill -9 mediamtx ffmpeg

# Clean up files
sudo rm -f /var/run/mediamtx*
sudo rm -f /var/lib/mediamtx-ffmpeg/*
sudo rm -f /tmp/mediamtx*

# Reset ALSA
sudo alsactl init

# Reset USB
sudo modprobe -r snd_usb_audio
sleep 2
sudo modprobe snd_usb_audio

# Wait for devices
sleep 5

# Restart service
sudo systemctl start mediamtx-audio

echo "Reset complete"
```

### Backup Recovery

```bash
# List available backups
ls -la /etc/mediamtx/backup-*

# Restore configuration
sudo cp -r /etc/mediamtx/backup-20240101/* /etc/mediamtx/

# Restart
sudo systemctl restart mediamtx-audio
```

### Manual Stream Start

```bash
# If service won't start, run manually
sudo /usr/local/bin/mediamtx /etc/mediamtx/mediamtx.yml &

# Start FFmpeg manually for testing
ffmpeg -f alsa -i hw:0,0 -c:a opus -b:a 128k \
    -f rtsp rtsp://localhost:8554/test-stream
```

## Getting Help

### Collecting Debug Information

```bash
# Create debug bundle
mkdir ~/lyrebird-debug
cd ~/lyrebird-debug

# System info
uname -a > system.txt
lsb_release -a >> system.txt 2>/dev/null

# USB info
lsusb > usb.txt
arecord -l > audio-devices.txt

# Service status
systemctl status mediamtx-audio > service-status.txt

# Recent logs
journalctl -u mediamtx-audio --since "1 hour ago" > service-logs.txt

# Configuration
sudo cp /etc/mediamtx/*.conf .
sudo cp /etc/mediamtx/*.yml .

# Create archive
tar -czf ~/lyrebird-debug.tar.gz ~/lyrebird-debug/
```

### Reporting Issues

When reporting issues on GitHub, include:
1. Debug bundle (above)
2. Steps to reproduce
3. Expected vs actual behavior
4. Hardware details (USB devices, system specs)
5. Network topology (if relevant)

---

**Need immediate help?** Try the [[Emergency Recovery](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#emergency-recovery)](#emergency-recovery) steps or check the [FAQ](FAQ).