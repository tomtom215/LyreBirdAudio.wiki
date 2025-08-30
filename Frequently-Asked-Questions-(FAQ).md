# Frequently Asked Questions (FAQ)

Common questions and answers about LyreBirdAudio.

## Table of Contents
- [[General Questions](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#general-questions)](#general-questions)
- [[Installation Questions](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#installation-questions)](#installation-questions)
- [[Configuration Questions](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#configuration-questions)](#configuration-questions)
- [[Hardware Questions](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#hardware-questions)](#hardware-questions)
- [[Troubleshooting Questions](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#troubleshooting-questions)](#troubleshooting-questions)
- [[Performance Questions](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#performance-questions)](#performance-questions)
- [[Network and Security Questions](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#network-and-security-questions)](#network-and-security-questions)
- [[Development Questions](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#development-questions)](#development-questions)

## General Questions

### What is LyreBirdAudio?

LyreBirdAudio is a production-ready RTSP audio streaming suite that automatically detects USB microphones and creates individual RTSP streams for each device. It's designed for 24/7 operation with automatic recovery and professional-grade reliability.

### Why was it created?

The project started from a simple desire to listen to birds using a mini PC and USB microphones. It evolved into a robust solution for anyone needing reliable multi-channel USB audio streaming.

### What can I use it for?

Common use cases include:
- Wildlife and nature monitoring
- Conference room audio systems
- Security and surveillance audio
- Multi-track recording setups
- Distributed audio monitoring
- Smart home audio integration
- Podcast and streaming setups

### Is it really free?

Yes! LyreBirdAudio is open source under the Apache 2.0 license. You can use it for personal or commercial purposes without any fees.

### What makes it different from other solutions?

- **Automatic device detection** - Plug and play USB audio
- **Production-ready** - Designed for 24/7 operation
- **Self-healing** - Automatic recovery from failures
- **User-friendly** - Interactive setup wizard
- **Lightweight** - Runs on Raspberry Pi
- **Professional features** - Multiple codecs, persistent naming, full systemd integration

## Installation Questions

### What operating systems are supported?

Any Linux distribution with systemd is supported. Tested on:
- Ubuntu 20.04, 22.04, 24.04
- Debian 10, 11, 12
- Raspberry Pi OS (32-bit and 64-bit)
- RHEL/CentOS/Rocky 8, 9
- Fedora 36+

### Do I need to be a Linux expert?

No! The interactive setup wizard guides you through the entire process. Basic command-line familiarity helps but isn't required.

### How long does installation take?

- Quick setup with wizard: 5-10 minutes
- Manual installation: 15-30 minutes
- Including device mapping: Add 5 minutes per device (requires reboot)

### Can I install without internet access?

Partial installation is possible, but you'll need internet to:
- Download MediaMTX binary
- Install required packages

You can download these on another machine and transfer them.

### Can I run it in Docker?

Yes, but with limitations:
- Requires `--privileged` flag for USB access
- Device hot-plugging may not work properly
- Not officially supported but community contributions welcome

### How do I upgrade from older versions?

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
- **PCM** - Uncompressed, high bandwidth (not recommended for network streaming)

### How do I set up friendly device names?

Use the USB mapper tool:
```bash
sudo ./usb-audio-mapper.sh
```
Follow the prompts and reboot after mapping each device.

### Can I record the streams?

Not built-in, but you can:
1. Use FFmpeg to record streams:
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

It depends on your hardware:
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

You haven't mapped your devices to friendly names. Run:
```bash
sudo ./usb-audio-mapper.sh
```

### How do I check if streams are working?

Several methods:
```bash
# Check status
sudo ./mediamtx-stream-manager.sh status

# Test playback
ffplay rtsp://localhost:8554/stream-name

# Check API
curl http://localhost:9997/v3/paths/list | jq
```

### What if the service won't start?

Check logs for details:
```bash
sudo journalctl -u mediamtx-audio -n 100
```

Common fixes:
```bash
# Clean up stale files
sudo rm -f /var/run/mediamtx*
sudo rm -f /var/lib/mediamtx-ffmpeg/*.pid

# Ensure audio group exists
sudo groupadd audio

# Check port conflicts
sudo lsof -i :8554
```

### How do I completely reset everything?

```bash
# Stop service
sudo systemctl stop mediamtx-audio

# Clean everything
sudo pkill -9 mediamtx ffmpeg
sudo rm -f /var/run/mediamtx*
sudo rm -rf /var/lib/mediamtx-ffmpeg/*

# Reset USB audio
sudo modprobe -r snd_usb_audio
sudo modprobe snd_usb_audio

# Restart
sudo systemctl start mediamtx-audio
```

## Performance Questions

### How much CPU does it use?

Typical usage per stream:
- Opus encoding: 5-10% of one core
- AAC encoding: 10-15% of one core
- PCM (no encoding): < 5% of one core

### How much RAM does it need?

- Base system: ~100MB
- Per stream: ~20-50MB
- 4 streams total: ~300MB

### How can I reduce CPU usage?

1. Use Opus codec (most efficient)
2. Lower sample rate and bitrate
3. Disable device testing
4. Use mono instead of stereo

### Can it handle 24/7 operation?

Yes! Built with production reliability:
- Automatic restart on failure
- Memory leak prevention
- Log rotation
- Resource limits
- Health monitoring

### What's the stream latency?

Typical end-to-end latency:
- Local network: 100-500ms
- Internet: 500-2000ms
- Tunable via buffer settings

## Network and Security Questions

### What ports need to be open?

- **8554** (TCP/UDP) - RTSP streaming
- **9997** (TCP) - MediaMTX API
- **9998** (TCP) - Metrics (optional)

### Is RTSP encrypted?

No, RTSP streams are unencrypted by default. For security:
- Use VPN for remote access
- Isolate on separate VLAN
- Implement firewall rules

### Can I add authentication?

Yes, edit `/etc/mediamtx/mediamtx.yml`:
```yaml
rtspAuth: yes
rtspAuthMethods: [basic, digest]
paths:
  all:
    readUser: viewer
    readPass: secure_password
```

### How do I access streams remotely?

1. Open firewall ports
2. Use your public IP or dynamic DNS
3. Access: `rtsp://your-ip:8554/stream-name`

**Security warning:** Use VPN for production deployments!

### Does it support HTTPS/WebRTC?

Not directly, but MediaMTX supports WebRTC. You can enable it in mediamtx.yml, though it's not configured by default in LyreBirdAudio.

### Can multiple clients connect to one stream?

Yes! MediaMTX handles multiple concurrent clients efficiently. The only limit is available bandwidth.

## Development Questions

### Can I contribute to the project?

Yes! Contributions are welcome:
- Report bugs via GitHub Issues
- Submit pull requests
- Share your configurations
- Write documentation
- Test on new hardware

### What's the technology stack?

- **Bash** - Core scripts
- **MediaMTX** - RTSP server (Go)
- **FFmpeg** - Audio encoding
- **ALSA** - Audio subsystem
- **systemd** - Service management
- **udev** - Device management

### How do I run in debug mode?

```bash
sudo systemctl edit mediamtx-audio
# Add:
[Service]
Environment="DEBUG=true"

# Then restart and watch logs:
sudo systemctl restart mediamtx-audio
sudo journalctl -u mediamtx-audio -f
```

### Where are the log files?

- Main log: `/var/log/mediamtx-audio-manager.log`
- MediaMTX: `/var/log/mediamtx.log`
- FFmpeg streams: `/var/lib/mediamtx-ffmpeg/*.log`
- System journal: `journalctl -u mediamtx-audio`

### How do I test changes?

```bash
# Stop service
sudo systemctl stop mediamtx-audio

# Run manually for testing
sudo ./mediamtx-stream-manager.sh start

# Watch logs in another terminal
tail -f /var/log/mediamtx-audio-manager.log
```

### What's the v1.1.0 security fix about?

Version 1.1.0 fixed a critical security issue where eval was used for command execution. This has been replaced with array-based execution for safety. All users should upgrade.

---

**Still have questions?** Check the [detailed documentation](Home) or [[open an issue](https://github.com/tomtom215/LyreBirdAudio/issues/new)](https://github.com/tomtom215/LyreBirdAudio/issues/new).