# Frequently Asked Questions (FAQ)

Common questions and answers about LyreBirdAudio.

## Table of Contents
- [General Questions](#general-questions)
- [Installation Questions](#installation-questions)
- [Configuration Questions](#configuration-questions)
- [Hardware Questions](#hardware-questions)
- [Troubleshooting Questions](#troubleshooting-questions)
- [Performance Questions](#performance-questions)
- [Network and Security Questions](#network-and-security-questions)
- [Development Questions](#development-questions)

## General Questions

### What is LyreBirdAudio?

LyreBirdAudio is a production-ready RTSP audio streaming suite that automatically detects USB microphones and creates individual RTSP streams for each device. It's designed for 24/7 operation with automatic recovery and professional-grade reliability.

### Why was it created?

The project started from a simple desire to listen to birds using a mini PC and USB microphones. It evolved into a comprehensive solution for streaming multiple USB audio devices simultaneously.

### What are the main features?

- Automatic USB microphone detection
- Individual RTSP stream per device
- 24/7 operation with auto-recovery
- Persistent device naming
- Web API for management
- Production-grade error handling
- Comprehensive logging
- Multiple codec support

### What operating systems are supported?

Linux distributions with systemd:
- Ubuntu 20.04 and later
- Debian 10 and later
- Raspberry Pi OS (Bullseye and later)
- RHEL/CentOS/Rocky Linux 8 and later
- Any systemd-based Linux distribution

### Is this free to use?

Yes, LyreBirdAudio is open source software. Check the repository for specific license terms.

## Installation Questions

### What are the system requirements?

**Minimum:**
- Linux with systemd
- 512MB RAM
- 100MB storage
- 1 USB port
- Network connection

**Recommended:**
- 2GB+ RAM
- 1GB+ storage
- USB 3.0 ports
- Gigabit Ethernet

### Do I need to compile anything?

No compilation required. The installer downloads pre-compiled MediaMTX binaries. All scripts are interpreted (Bash).

### Can I install without internet?

Partial installation is possible, but you'll need to:
1. Manually download MediaMTX binary
2. Transfer to target system
3. Run installer in offline mode

### How do I upgrade from v1.0.x to v1.1.0?

Version 1.1.0 is fully backward compatible. Simply:
```bash
sudo systemctl stop mediamtx-audio
git pull origin main
chmod +x *.sh
sudo systemctl start mediamtx-audio
```

## Configuration Questions

### How do I change audio quality settings?

Edit `/etc/mediamtx/audio-devices.conf`:
```bash
DEVICE_YOUR_DEVICE_SAMPLE_RATE=44100
DEVICE_YOUR_DEVICE_BITRATE=96k
DEVICE_YOUR_DEVICE_CODEC=opus
```

Then restart:
```bash
sudo systemctl restart mediamtx-audio
```

### What's the best codec to use?

- **Opus** (default) - Best for real-time streaming, low latency
- **AAC** - Universal compatibility, good quality
- **MP3** - Legacy device support
- **PCM** - Uncompressed, high bandwidth

### How do I set up friendly device names?

Use the USB mapper tool:
```bash
sudo ./usb-audio-mapper.sh
```
Follow the prompts and reboot after mapping.

### Can I record the streams?

Not built-in, but you can:
1. Use FFmpeg to record:
```bash
ffmpeg -i rtsp://localhost:8554/stream-name -c copy recording.mp4
```

2. Configure MediaMTX to record (edit mediamtx.yml):
```yaml
paths:
  stream-name:
    record: yes
    recordPath: /recordings/%path/%Y-%m-%d_%H-%M-%S.mp4
```

### How do I limit bandwidth usage?

Reduce quality settings:
```bash
DEVICE_NAME_SAMPLE_RATE=22050  # Lower sample rate
DEVICE_NAME_CHANNELS=1          # Mono instead of stereo
DEVICE_NAME_BITRATE=64k         # Lower bitrate
DEVICE_NAME_CODEC=opus          # Efficient codec
```

## Hardware Questions

### How many microphones can I use?

Depends on your hardware:
- **Raspberry Pi 4/5**: Maximum 2 (USB bandwidth limitation)
- **Intel N100 Mini PC**: 3-4 reliably
- **Desktop PC**: 8+ depending on USB controllers

### Do I need a powered USB hub?

Yes, for multiple microphones. Each microphone can draw 150-500mA. Bus-powered hubs cannot provide enough power for multiple devices.

### What USB microphones work?

Any standard USB audio class-compliant microphone works. This includes most consumer and professional USB microphones on the market.

### Can I use professional XLR microphones?

Yes, with a USB audio interface. The interface appears as a USB audio device to LyreBirdAudio.

### Why only 2 microphones on Raspberry Pi?

The Raspberry Pi has limited USB bandwidth shared across all ports. Two audio streams are the practical maximum for stable operation.

### Can I use USB webcam microphones?

Yes, if the webcam exposes its microphone as a standard USB audio device. Most modern webcams do.

## Troubleshooting Questions

### Why do my streams keep restarting?

Common causes:
1. **USB power issues** - Use powered hub
2. **Device compatibility** - Disable device testing:
```bash
sudo systemctl edit mediamtx-audio
# Add:
[Service]
Environment="DEVICE_TEST_ENABLED=false"
```
3. **Buffer underruns** - Increase buffer sizes

### Why are my stream names ugly?

Stream names are sanitized from device names. Use the USB mapper to set friendly names:
```bash
sudo ./usb-audio-mapper.sh
```

### How do I view the logs?

```bash
# Service logs
sudo journalctl -u mediamtx-audio -f

# Manager logs
tail -f /var/log/mediamtx-audio-manager.log

# FFmpeg logs
ls /var/lib/mediamtx-ffmpeg/*.log
```

### Streams work locally but not remotely?

Check firewall settings:
```bash
# Allow RTSP port
sudo ufw allow 8554
sudo ufw allow 9997
```

## Performance Questions

### How much CPU does each stream use?

Typically 5-10% per stream on modern hardware. Factors:
- Audio quality settings
- Codec complexity
- System architecture

### How much bandwidth does each stream use?

Depends on settings:
- Low quality (32kbps): ~4 KB/s
- Medium quality (64kbps): ~8 KB/s
- High quality (128kbps): ~16 KB/s
- Uncompressed (1.5Mbps): ~187 KB/s

### Can I run this on a VPS?

Not recommended. VPS typically don't have:
- USB ports for microphones
- Consistent CPU performance
- Low-latency audio processing

### How do I optimize for low latency?

```bash
# Reduce buffer sizes
DEVICE_NAME_ALSA_BUFFER=50000
DEVICE_NAME_ALSA_PERIOD=10000

# Use TCP transport
# In mediamtx.yml:
rtspTransports: [tcp]
```

## Network and Security Questions

### Is RTSP encrypted?

Standard RTSP is not encrypted. For security:
- Use VPN for remote access
- Implement firewall rules
- Consider RTSPS (planned feature)

### How do I password protect streams?

Edit `/etc/mediamtx/mediamtx.yml`:
```yaml
rtspAuthMethods: [basic]
paths:
  all:
    readUser: viewer
    readPass: secure_password
```

### Can I use this over the internet?

Yes, but consider:
- Security implications (use VPN)
- Bandwidth requirements
- Latency effects
- Port forwarding needs

### What ports need to be open?

- **8554**: RTSP (TCP and UDP)
- **9997**: API (TCP)
- **9998**: Metrics (TCP, optional)

## Development Questions

### How do I contribute?

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

### Where do I report bugs?

Report issues on GitHub:
https://github.com/tomtom215/LyreBirdAudio/issues

Include:
- System information
- Error messages
- Steps to reproduce
- Debug logs

### Can I use this commercially?

Check the LICENSE file in the repository for terms.

### How do I run in debug mode?

```bash
# Enable debug logging
sudo systemctl edit mediamtx-audio
# Add:
[Service]
Environment="DEBUG=true"

# Restart service
sudo systemctl restart mediamtx-audio
```

### How do I test without installing?

```bash
# Stop service
sudo systemctl stop mediamtx-audio

# Run manually for testing
sudo ./mediamtx-stream-manager.sh start

# Watch logs in another terminal
tail -f /var/log/mediamtx-audio-manager.log
```

### What's the v1.1.0 security fix about?

Version 1.1.0 fixed a critical security issue where eval was used for command execution. This has been replaced with array-based execution for safety. All users should upgrade immediately.

---

**Still have questions?** Check the [detailed documentation](Home) or [open an issue](https://github.com/tomtom215/LyreBirdAudio/issues/new).