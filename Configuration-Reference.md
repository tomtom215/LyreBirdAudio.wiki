<html><head></head><body><h1>Configuration Reference</h1>
<p>Complete reference for all LyreBirdAudio configuration options.</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="#configuration-files">Configuration Files</a></li>
<li><a href="#audio-device-configuration">Audio Device Configuration</a></li>
<li><a href="#mediamtx-configuration">MediaMTX Configuration</a></li>
<li><a href="#environment-variables">Environment Variables</a></li>
<li><a href="#systemd-service-configuration">Systemd Service Configuration</a></li>
<li><a href="#usb-device-mapping">USB Device Mapping</a></li>
<li><a href="#advanced-configurations">Advanced Configurations</a></li>
</ul>
<h2>Configuration Files</h2>
<p>LyreBirdAudio uses several configuration files:</p>

File | Purpose | Location
-- | -- | --
audio-devices.conf | Per-device audio settings | /etc/mediamtx/audio-devices.conf
mediamtx.yml | MediaMTX server configuration | /etc/mediamtx/mediamtx.yml
99-usb-soundcards.rules | USB device mapping rules | /etc/udev/rules.d/99-usb-soundcards.rules
mediamtx-audio.service | Systemd service definition | /etc/systemd/system/mediamtx-audio.service


<h3>Production Configuration Example</h3>
<pre><code class="language-bash">sudo systemctl edit mediamtx-audio

[Service]
# Optimal production settings
Environment="USB_STABILIZATION_DELAY=10"
Environment="RESTART_STABILIZATION_DELAY=15"
Environment="DEVICE_TEST_ENABLED=false"
Environment="STREAM_STARTUP_DELAY=10"
Environment="PARALLEL_STREAM_START=false"
Environment="ERROR_HANDLING_MODE=fail-safe"
Environment="DEBUG=false"

# Additional tuning
Environment="STREAM_VALIDATION_ATTEMPTS=5"
Environment="STREAM_VALIDATION_DELAY=3"
</code></pre>
<h2>Systemd Service Configuration</h2>
<h3>Service File: <code>/etc/systemd/system/mediamtx-audio.service</code></h3>
<h4>Default Configuration</h4>
<pre><code class="language-ini">[Unit]
Description=MediaMTX Audio Stream Manager
After=network.target sound.target
Wants=sound.target

[Service]
Type=forking
ExecStart=/path/to/mediamtx-stream-manager.sh start
ExecStop=/path/to/mediamtx-stream-manager.sh stop
ExecReload=/path/to/mediamtx-stream-manager.sh restart
PIDFile=/var/run/mediamtx-audio.pid
Restart=always
RestartSec=30
User=root
Group=audio

# Resource limits
LimitNOFILE=65536
LimitNPROC=4096

# Real-time priority
CPUSchedulingPolicy=rr
CPUSchedulingPriority=99

[Install]
WantedBy=multi-user.target
</code></pre>
<h4>Advanced Service Tuning</h4>
<pre><code class="language-ini">[Service]
# Memory limits (optional)
MemoryMax=2G
MemorySwapMax=0

# CPU limits (optional)
CPUQuota=200%  # Allow 2 CPU cores max

# IO priority
IOSchedulingClass=realtime
IOSchedulingPriority=0

# Security hardening (optional)
PrivateTmp=yes
ProtectSystem=strict
NoNewPrivileges=yes
ReadWritePaths=/etc/mediamtx /var/lib/mediamtx-ffmpeg /var/log

# Watchdog (optional)
WatchdogSec=60
</code></pre>
<h2>USB Device Mapping</h2>
<h3>udev Rules: <code>/etc/udev/rules.d/99-usb-soundcards.rules</code></h3>
<h4>Rule Format</h4>
<pre><code class="language-bash"># USB Sound Card: Device Name
SUBSYSTEM=="sound", ATTRS{idVendor}=="VVVV", ATTRS{idProduct}=="PPPP", ATTR{id}="friendly-name", SYMLINK+="sound/by-id/friendly-name"
</code></pre>
<h4>Example Rules</h4>
<pre><code class="language-bash"># Blue Yeti Microphone
SUBSYSTEM=="sound", ATTRS{idVendor}=="0b05", ATTRS{idProduct}=="1234", ATTR{id}="blue-yeti", SYMLINK+="sound/by-id/blue-yeti"

# Generic USB Audio Device
SUBSYSTEM=="sound", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0014", ATTR{id}="usb-audio-1", SYMLINK+="sound/by-id/usb-audio-1"

# With USB port path (for identical devices)
SUBSYSTEM=="sound", KERNELS=="3-1.2", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0014", ATTR{id}="room-1-mic", SYMLINK+="sound/by-id/room-1-mic"
</code></pre>
<h4>Applying Rules</h4>
<pre><code class="language-bash"># After editing rules file:
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=sound

# Or reboot for guaranteed application
sudo reboot
</code></pre>
<h2>Advanced Configurations</h2>
<h3>Multi-Room Setup</h3>
<pre><code class="language-bash"># Room-specific configurations
DEVICE_ROOM_101_MIC_SAMPLE_RATE=48000
DEVICE_ROOM_101_MIC_CODEC=opus
DEVICE_ROOM_101_MIC_BITRATE=96k

DEVICE_ROOM_102_MIC_SAMPLE_RATE=48000
DEVICE_ROOM_102_MIC_CODEC=opus
DEVICE_ROOM_102_MIC_BITRATE=96k

# Common settings via defaults
echo "DEFAULT_SAMPLE_RATE=48000" &gt;&gt; /etc/mediamtx/audio-devices.conf
echo "DEFAULT_CODEC=opus" &gt;&gt; /etc/mediamtx/audio-devices.conf
</code></pre>
<h3>High Availability Configuration</h3>
<pre><code class="language-bash"># Primary server
[Service]
Environment="HA_MODE=primary"
Environment="HA_PEER=192.168.1.102"
Environment="SYNC_INTERVAL=30"

# Secondary server
[Service]
Environment="HA_MODE=secondary"
Environment="HA_PEER=192.168.1.101"
Environment="SYNC_INTERVAL=30"
</code></pre>
<h3>Network Optimization</h3>
<pre><code class="language-yaml"># In mediamtx.yml for high-latency networks
rtspRTPRetransmissionBufferDuration: 500ms
rtspTCPSendTimeout: 10s
readBufferSize: 2097152  # 2MB

# For low-latency local networks
rtspRTPRetransmissionBufferDuration: 100ms
rtspTCPSendTimeout: 2s
readBufferSize: 524288   # 512KB
</code></pre>
<h3>Security Configuration</h3>
<pre><code class="language-yaml"># MediaMTX authentication
rtspAuth: yes
rtspAuthMethods: [digest]

paths:
  all:
    readUser: viewer
    readPass: secure_password
    publishUser: publisher
    publishPass: different_password
</code></pre>
<h2>Configuration Best Practices</h2>
<h3>1. Start with Defaults</h3>
<ul>
<li>Use default settings initially</li>
<li>Only customize when needed</li>
<li>Document all changes</li>
</ul>
<h3>2. Test Changes Incrementally</h3>
<pre><code class="language-bash"># Test configuration syntax
/usr/local/bin/mediamtx /etc/mediamtx/mediamtx.yml --test

# Test with one device first
sudo systemctl stop mediamtx-audio
# Edit configuration
sudo systemctl start mediamtx-audio
# Verify operation
</code></pre>
<h3>3. Monitor After Changes</h3>
<pre><code class="language-bash"># Watch logs during configuration changes
sudo journalctl -u mediamtx-audio -f

# Check stream health
curl http://localhost:9997/v3/paths/list | jq
</code></pre>
<h3>4. Backup Configurations</h3>
<pre><code class="language-bash"># Before making changes
sudo cp -r /etc/mediamtx /etc/mediamtx.backup-$(date +%Y%m%d)

# Using the wizard
sudo ./lyrebird-wizard.sh
# Select: Configuration &amp; Backup → Backup Configuration
</code></pre>
<hr>
<p><strong>Next</strong>: <a>Performance Tuning</a> | <strong>Previous</strong>: <a>Installation Guide</a></p></body></html># Configuration Reference

Complete reference for all LyreBirdAudio configuration options.

## Table of Contents
- [[Configuration Files](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#configuration-files)](#configuration-files)
- [[Audio Device Configuration](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#audio-device-configuration)](#audio-device-configuration)
- [[MediaMTX Configuration](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#mediamtx-configuration)](#mediamtx-configuration)
- [[Environment Variables](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#environment-variables)](#environment-variables)
- [[Systemd Service Configuration](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#systemd-service-configuration)](#systemd-service-configuration)
- [[USB Device Mapping](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#usb-device-mapping)](#usb-device-mapping)
- [[Advanced Configurations](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#advanced-configurations)](#advanced-configurations)

## Configuration Files

LyreBirdAudio uses several configuration files:

| File | Purpose | Location |
|------|---------|----------|
| `audio-devices.conf` | Per-device audio settings | `/etc/mediamtx/audio-devices.conf` |
| `mediamtx.yml` | MediaMTX server configuration | `/etc/mediamtx/mediamtx.yml` |
| `99-usb-soundcards.rules` | USB device mapping rules | `/etc/udev/rules.d/99-usb-soundcards.rules` |
| `mediamtx-audio.service` | Systemd service definition | `/etc/systemd/system/mediamtx-audio.service` |

## Audio Device Configuration

### Configuration File: `/etc/mediamtx/audio-devices.conf`

This file controls per-device audio settings. Each device can have custom parameters.

#### Format
```bash
# Format: DEVICE_<SANITIZED_NAME>_<PARAMETER>=value
# Device names are automatically sanitized (uppercase, alphanumeric + underscore)

# Example for a device with friendly name "conference-mic-1"
DEVICE_CONFERENCE_MIC_1_SAMPLE_RATE=48000
DEVICE_CONFERENCE_MIC_1_CHANNELS=2
DEVICE_CONFERENCE_MIC_1_FORMAT=s16le
DEVICE_CONFERENCE_MIC_1_CODEC=opus
DEVICE_CONFERENCE_MIC_1_BITRATE=128k
DEVICE_CONFERENCE_MIC_1_ALSA_BUFFER=100000
DEVICE_CONFERENCE_MIC_1_ALSA_PERIOD=20000
DEVICE_CONFERENCE_MIC_1_THREAD_QUEUE=8192
```

#### Available Parameters

| Parameter | Default | Description | Valid Values |
|-----------|---------|-------------|--------------|
| `SAMPLE_RATE` | 48000 | Audio sample rate in Hz | 8000, 16000, 22050, 44100, 48000, 96000 |
| `CHANNELS` | 2 | Number of audio channels | 1 (mono), 2 (stereo) |
| `FORMAT` | s16le | Audio sample format | s16le, s24le, s32le |
| `CODEC` | opus | Output codec | opus, aac, mp3, pcm |
| `BITRATE` | 128k | Encoding bitrate | 32k-320k (codec dependent) |
| `ALSA_BUFFER` | 100000 | ALSA buffer size (microseconds) | 10000-1000000 |
| `ALSA_PERIOD` | 20000 | ALSA period size (microseconds) | 1000-100000 |
| `THREAD_QUEUE` | 8192 | FFmpeg thread queue size | 512-65536 |
| `FIFO_SIZE` | 1048576 | FIFO buffer size (bytes) | 65536-10485760 |
| `ANALYZEDURATION` | 5000000 | Stream analysis duration (microseconds) | 100000-10000000 |
| `PROBESIZE` | 5000000 | Stream probe size (bytes) | 32768-50000000 |

### Codec-Specific Settings

#### Opus (Recommended)
```bash
DEVICE_NAME_CODEC=opus
DEVICE_NAME_BITRATE=128k          # Range: 6k-510k
# Additional opus-specific options (set via FFmpeg):
# - application: lowdelay (default), voip, audio
# - frame_duration: 20 (default, in ms)
# - packet_loss: 10 (expected packet loss percentage)
```

#### AAC
```bash
DEVICE_NAME_CODEC=aac
DEVICE_NAME_BITRATE=128k          # Range: 32k-320k
# AAC encoder: native FFmpeg AAC
# - aac_coder: twoloop (default), fast, anmr
```

#### MP3
```bash
DEVICE_NAME_CODEC=mp3
DEVICE_NAME_BITRATE=192k          # Range: 32k-320k
# Uses libmp3lame encoder
# - reservoir: 0 (disabled for lower latency)
```

#### PCM (Uncompressed)
```bash
DEVICE_NAME_CODEC=pcm
# No bitrate setting for PCM
# Warning: High bandwidth usage (~1.5 Mbps for stereo 48kHz)
```

### Device-Specific Examples

#### High-Quality Conference Microphone
```bash
# Blue Yeti or similar high-quality USB mic
DEVICE_BLUE_YETI_SAMPLE_RATE=48000
DEVICE_BLUE_YETI_CHANNELS=1        # Mono for voice
DEVICE_BLUE_YETI_FORMAT=s16le
DEVICE_BLUE_YETI_CODEC=opus
DEVICE_BLUE_YETI_BITRATE=96k       # Good quality for voice
DEVICE_BLUE_YETI_ALSA_BUFFER=50000 # Lower latency
```

#### Outdoor Wildlife Microphone
```bash
# Outdoor mic with environmental noise
DEVICE_OUTDOOR_MIC_SAMPLE_RATE=44100
DEVICE_OUTDOOR_MIC_CHANNELS=2      # Stereo for ambient
DEVICE_OUTDOOR_MIC_FORMAT=s16le
DEVICE_OUTDOOR_MIC_CODEC=opus
DEVICE_OUTDOOR_MIC_BITRATE=160k    # Higher for ambient detail
DEVICE_OUTDOOR_MIC_ALSA_BUFFER=200000  # More stable
```

#### Budget USB Microphone
```bash
# Generic USB microphone with limitations
DEVICE_GENERIC_USB_SAMPLE_RATE=22050   # Lower sample rate
DEVICE_GENERIC_USB_CHANNELS=1
DEVICE_GENERIC_USB_FORMAT=s16le
DEVICE_GENERIC_USB_CODEC=opus
DEVICE_GENERIC_USB_BITRATE=64k
DEVICE_GENERIC_USB_ALSA_BUFFER=200000  # Increase for stability
DEVICE_GENERIC_USB_THREAD_QUEUE=16384  # Larger queue
```

## MediaMTX Configuration

### Configuration File: `/etc/mediamtx/mediamtx.yml`

This file is auto-generated but can be customized for advanced setups.

#### Basic Structure
```yaml
# MediaMTX Configuration - Audio Streams
logLevel: info
readTimeout: 600s
writeTimeout: 600s

# API Configuration
api: yes
apiAddress: :9997

# Metrics
metrics: yes
metricsAddress: :9998

# RTSP Server
rtsp: yes
rtspAddress: :8554
rtspTransports: [tcp, udp]  # Both enabled in v1.1.0+

# Disable unused protocols
rtmp: no
hls: no
webrtc: no
srt: no

# Path configuration (auto-generated)
paths:
  conference-mic-1:
    source: publisher
    sourceProtocol: automatic
```

#### Advanced MediaMTX Settings

```yaml
# Performance tuning
readBufferCount: 512          # Increase for multiple streams
udpMaxPayloadSize: 1472       # Standard MTU minus headers

# Security (if needed)
rtspAuthMethods: [basic, digest]
apiAuth:
  user: admin
  pass: complex_password_here

# Recording (optional)
paths:
  conference-mic-1:
    record: yes
    recordPath: /recordings/%path/%Y-%m-%d_%H-%M-%S.mp4
    recordFormat: mp4
    recordSegmentDuration: 1h
```

## Environment Variables

Environment variables control runtime behavior of the stream manager.

### Setting Environment Variables

#### Method 1: Systemd Service Override (Recommended)
```bash
sudo systemctl edit mediamtx-audio

# Add in the editor:
[Service]
Environment="VARIABLE_NAME=value"
```

#### Method 2: Direct Service File Edit
```bash
sudo nano /etc/systemd/system/mediamtx-audio.service
# Add Environment lines in [Service] section
```

#### Method 3: System-wide
```bash
# Add to /etc/environment
echo "VARIABLE_NAME=value" | sudo tee -a /etc/environment
```

### Available Environment Variables

| Variable | Default | Description | Recommended Production Value |
|----------|---------|-------------|------------------------------|
| `USB_STABILIZATION_DELAY` | 5 | Seconds to wait for USB subsystem | 10 |
| `RESTART_STABILIZATION_DELAY` | 10 | Extra delay on service restart | 15 |
| `DEVICE_TEST_ENABLED` | true | Test device capabilities at startup | false |
| `DEVICE_TEST_TIMEOUT` | 3 | Device test timeout (seconds) | 3 |
| `STREAM_STARTUP_DELAY` | 10 | Delay between starting streams | 10 |
| `PARALLEL_STREAM_START` | false | Start all streams simultaneously | false |
| `ERROR_HANDLING_MODE` | fail-safe | Error handling strategy | fail-safe |
| `DEBUG` | false | Enable debug logging | false |
| `STREAM_VALIDATION_ATTEMPTS` | 3 | Stream health check attempts | 3 |
| `STREAM_VALIDATION_DELAY` | 5 | Delay between health checks | 5 |

### Production Configuration Example

```bash
sudo systemctl edit mediamtx-audio

[Service]
# Optimal production settings
Environment="USB_STABILIZATION_DELAY=10"
Environment="RESTART_STABILIZATION_DELAY=15"
Environment="DEVICE_TEST_ENABLED=false"
Environment="STREAM_STARTUP_DELAY=10"
Environment="PARALLEL_STREAM_START=false"
Environment="ERROR_HANDLING_MODE=fail-safe"
Environment="DEBUG=false"

# Additional tuning
Environment="STREAM_VALIDATION_ATTEMPTS=5"
Environment="STREAM_VALIDATION_DELAY=3"
```

## Systemd Service Configuration

### Service File: `/etc/systemd/system/mediamtx-audio.service`

#### Default Configuration
```ini
[Unit]
Description=MediaMTX Audio Stream Manager
After=network.target sound.target
Wants=sound.target

[Service]
Type=forking
ExecStart=/path/to/mediamtx-stream-manager.sh start
ExecStop=/path/to/mediamtx-stream-manager.sh stop
ExecReload=/path/to/mediamtx-stream-manager.sh restart
PIDFile=/var/run/mediamtx-audio.pid
Restart=always
RestartSec=30
User=root
Group=audio

# Resource limits
LimitNOFILE=65536
LimitNPROC=4096

# Real-time priority
CPUSchedulingPolicy=rr
CPUSchedulingPriority=99

[Install]
WantedBy=multi-user.target
```

#### Advanced Service Tuning

```ini
[Service]
# Memory limits (optional)
MemoryMax=2G
MemorySwapMax=0

# CPU limits (optional)
CPUQuota=200%  # Allow 2 CPU cores max

# IO priority
IOSchedulingClass=realtime
IOSchedulingPriority=0

# Security hardening (optional)
PrivateTmp=yes
ProtectSystem=strict
NoNewPrivileges=yes
ReadWritePaths=/etc/mediamtx /var/lib/mediamtx-ffmpeg /var/log

# Watchdog (optional)
WatchdogSec=60
```

## USB Device Mapping

### udev Rules: `/etc/udev/rules.d/99-usb-soundcards.rules`

#### Rule Format
```bash
# USB Sound Card: Device Name
SUBSYSTEM=="sound", ATTRS{idVendor}=="VVVV", ATTRS{idProduct}=="PPPP", ATTR{id}="friendly-name", SYMLINK+="sound/by-id/friendly-name"
```

#### Example Rules
```bash
# Blue Yeti Microphone
SUBSYSTEM=="sound", ATTRS{idVendor}=="0b05", ATTRS{idProduct}=="1234", ATTR{id}="blue-yeti", SYMLINK+="sound/by-id/blue-yeti"

# Generic USB Audio Device
SUBSYSTEM=="sound", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0014", ATTR{id}="usb-audio-1", SYMLINK+="sound/by-id/usb-audio-1"

# With USB port path (for identical devices)
SUBSYSTEM=="sound", KERNELS=="3-1.2", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0014", ATTR{id}="room-1-mic", SYMLINK+="sound/by-id/room-1-mic"
```

#### Applying Rules
```bash
# After editing rules file:
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=sound

# Or reboot for guaranteed application
sudo reboot
```

## Advanced Configurations

### Multi-Room Setup
```bash
# Room-specific configurations
DEVICE_ROOM_101_MIC_SAMPLE_RATE=48000
DEVICE_ROOM_101_MIC_CODEC=opus
DEVICE_ROOM_101_MIC_BITRATE=96k

DEVICE_ROOM_102_MIC_SAMPLE_RATE=48000
DEVICE_ROOM_102_MIC_CODEC=opus
DEVICE_ROOM_102_MIC_BITRATE=96k

# Common settings via defaults
echo "DEFAULT_SAMPLE_RATE=48000" >> /etc/mediamtx/audio-devices.conf
echo "DEFAULT_CODEC=opus" >> /etc/mediamtx/audio-devices.conf
```

### High Availability Configuration
```bash
# Primary server
[Service]
Environment="HA_MODE=primary"
Environment="HA_PEER=192.168.1.102"
Environment="SYNC_INTERVAL=30"

# Secondary server
[Service]
Environment="HA_MODE=secondary"
Environment="HA_PEER=192.168.1.101"
Environment="SYNC_INTERVAL=30"
```

### Network Optimization
```yaml
# In mediamtx.yml for high-latency networks
rtspRTPRetransmissionBufferDuration: 500ms
rtspTCPSendTimeout: 10s
readBufferSize: 2097152  # 2MB

# For low-latency local networks
rtspRTPRetransmissionBufferDuration: 100ms
rtspTCPSendTimeout: 2s
readBufferSize: 524288   # 512KB
```

### Security Configuration
```yaml
# MediaMTX authentication
rtspAuth: yes
rtspAuthMethods: [digest]

paths:
  all:
    readUser: viewer
    readPass: secure_password
    publishUser: publisher
    publishPass: different_password
```

## Configuration Best Practices

### 1. Start with Defaults
- Use default settings initially
- Only customize when needed
- Document all changes

### 2. Test Changes Incrementally
```bash
# Test configuration syntax
/usr/local/bin/mediamtx /etc/mediamtx/mediamtx.yml --test

# Test with one device first
sudo systemctl stop mediamtx-audio
# Edit configuration
sudo systemctl start mediamtx-audio
# Verify operation
```

### 3. Monitor After Changes
```bash
# Watch logs during configuration changes
sudo journalctl -u mediamtx-audio -f

# Check stream health
curl http://localhost:9997/v3/paths/list | jq
```

### 4. Backup Configurations
```bash
# Before making changes
sudo cp -r /etc/mediamtx /etc/mediamtx.backup-$(date +%Y%m%d)

# Using the wizard
sudo ./lyrebird-wizard.sh
# Select: Configuration & Backup → Backup Configuration
```

---

**Next**: [Performance Tuning](Performance-Tuning) | **Previous**: [Installation Guide](Installation-Guide)