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

# Additional stability settings
Environment="STREAM_VALIDATION_ATTEMPTS=5"
Environment="STREAM_VALIDATION_DELAY=10"
</code></pre>
<h2>Systemd Service Configuration</h2>
<h3>Service File: <code>/etc/systemd/system/mediamtx-audio.service</code></h3>
<pre><code class="language-ini">[Unit]
Description=MediaMTX Audio Stream Manager
After=network.target sound.target
Wants=network-online.target
StartLimitIntervalSec=0

[Service]
Type=forking
User=root
Group=audio
WorkingDirectory=/etc/mediamtx
ExecStart=/usr/local/bin/mediamtx-stream-manager.sh start
ExecStop=/usr/local/bin/mediamtx-stream-manager.sh stop
ExecReload=/usr/local/bin/mediamtx-stream-manager.sh restart
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

# Resource limits
LimitNOFILE=65536
LimitNPROC=4096

# Security hardening (optional)
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/var/lib/mediamtx-ffmpeg /var/log

[Install]
WantedBy=multi-user.target
</code></pre>
<h3>Service Management Commands</h3>
<pre><code class="language-bash"># Start service
sudo systemctl start mediamtx-audio

# Stop service
sudo systemctl stop mediamtx-audio

# Restart service
sudo systemctl restart mediamtx-audio

# Check status
sudo systemctl status mediamtx-audio

# View logs
sudo journalctl -u mediamtx-audio -f

# Enable at boot
sudo systemctl enable mediamtx-audio

# Disable at boot
sudo systemctl disable mediamtx-audio
</code></pre>
<h2>USB Device Mapping</h2>
<h3>Udev Rules: <code>/etc/udev/rules.d/99-usb-soundcards.rules</code></h3>
<p>Created by <code>usb-audio-mapper.sh</code> to provide persistent device names:</p>
<pre><code class="language-bash"># Example udev rules
SUBSYSTEM=="sound", ACTION=="add|change", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0134", ATTR{id}="conference_mic_1"
SUBSYSTEM=="sound", ACTION=="add|change", ATTRS{idVendor}=="17a0", ATTRS{idProduct}=="0310", ATTR{id}="wildlife_mic"
</code></pre>
<h3>Creating Manual Mappings</h3>
<pre><code class="language-bash"># Find USB device information
lsusb -v | grep -E "(idVendor|idProduct|iProduct)"

# Create rule manually
echo 'SUBSYSTEM=="sound", ACTION=="add|change", ATTRS{idVendor}=="XXXX", ATTRS{idProduct}=="YYYY", ATTR{id}="device_name"' | \
  sudo tee -a /etc/udev/rules.d/99-usb-soundcards.rules

# Reload rules
sudo udevadm control --reload-rules
sudo udevadm trigger
</code></pre>
<h2>Advanced Configurations</h2>
<h3>Multiple USB Controllers</h3>
<p>For systems with multiple USB controllers, distribute microphones across controllers:</p>
<pre><code class="language-bash"># Check USB topology
lsusb -t

# Identify different controllers
ls /sys/bus/usb/devices/usb*

# Connect microphones to different root hubs
</code></pre>
<h3>Network Optimization</h3>
<pre><code class="language-yaml"># In mediamtx.yml for low latency
rtspTransports: [tcp]  # TCP only for reliability
readTimeout: 300s      # Shorter timeout
writeTimeout: 300s

# For high throughput
rtspTransports: [udp]  # UDP for performance
readBufferCount: 1024  # Larger buffers
</code></pre>
<h3>ALSA Optimization</h3>
<pre><code class="language-bash"># In audio-devices.conf
DEVICE_NAME_ALSA_BUFFER=200000  # Larger buffer for stability
DEVICE_NAME_ALSA_PERIOD=40000   # Larger period
DEVICE_NAME_THREAD_QUEUE=16384  # Larger queue
</code></pre>
<h3>CPU Affinity (Advanced)</h3>
<pre><code class="language-bash"># Pin FFmpeg processes to specific CPUs
# In service override:
[Service]
CPUAffinity=2-3  # Use CPU cores 2 and 3
</code></pre>
<hr>
<p><strong>Next:</strong> <a>USB Device Mapping</a> | <strong>Previous:</strong> <a>Installation Guide</a> | <strong>Home:</strong> <a>Return to Wiki Home</a></p></body></html># Configuration Reference

Complete reference for all LyreBirdAudio configuration options.

## Table of Contents
- [[Configuration Files](https://github.com/tomtom215/LyreBirdAudio/wiki/Configuration-Reference/_edit#configuration-files)](#configuration-files)
- [[Audio Device Configuration](https://github.com/tomtom215/LyreBirdAudio/wiki/Configuration-Reference/_edit#audio-device-configuration)](#audio-device-configuration)
- [[MediaMTX Configuration](https://github.com/tomtom215/LyreBirdAudio/wiki/Configuration-Reference/_edit#mediamtx-configuration)](#mediamtx-configuration)
- [[Environment Variables](https://github.com/tomtom215/LyreBirdAudio/wiki/Configuration-Reference/_edit#environment-variables)](#environment-variables)
- [[Systemd Service Configuration](https://github.com/tomtom215/LyreBirdAudio/wiki/Configuration-Reference/_edit#systemd-service-configuration)](#systemd-service-configuration)
- [[USB Device Mapping](https://github.com/tomtom215/LyreBirdAudio/wiki/Configuration-Reference/_edit#usb-device-mapping)](#usb-device-mapping)
- [[Advanced Configurations](https://github.com/tomtom215/LyreBirdAudio/wiki/Configuration-Reference/_edit#advanced-configurations)](#advanced-configurations)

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

### Per-Device Configuration Examples

#### High Quality Conference Room
```bash
DEVICE_CONFERENCE_MAIN_SAMPLE_RATE=48000
DEVICE_CONFERENCE_MAIN_CHANNELS=2
DEVICE_CONFERENCE_MAIN_FORMAT=s24le
DEVICE_CONFERENCE_MAIN_CODEC=opus
DEVICE_CONFERENCE_MAIN_BITRATE=256k
```

#### Low Bandwidth Wildlife Monitor
```bash
DEVICE_BIRDMIC_SAMPLE_RATE=22050
DEVICE_BIRDMIC_CHANNELS=1
DEVICE_BIRDMIC_FORMAT=s16le
DEVICE_BIRDMIC_CODEC=opus
DEVICE_BIRDMIC_BITRATE=32k
```

#### Recording Studio Quality
```bash
DEVICE_STUDIO_MIC_SAMPLE_RATE=96000
DEVICE_STUDIO_MIC_CHANNELS=2
DEVICE_STUDIO_MIC_FORMAT=s32le
DEVICE_STUDIO_MIC_CODEC=pcm
```

## MediaMTX Configuration

### Main Configuration File: `/etc/mediamtx/mediamtx.yml`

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

# Additional stability settings
Environment="STREAM_VALIDATION_ATTEMPTS=5"
Environment="STREAM_VALIDATION_DELAY=10"
```

## Systemd Service Configuration

### Service File: `/etc/systemd/system/mediamtx-audio.service`

```ini
[Unit]
Description=MediaMTX Audio Stream Manager
After=network.target sound.target
Wants=network-online.target
StartLimitIntervalSec=0

[Service]
Type=forking
User=root
Group=audio
WorkingDirectory=/etc/mediamtx
ExecStart=/usr/local/bin/mediamtx-stream-manager.sh start
ExecStop=/usr/local/bin/mediamtx-stream-manager.sh stop
ExecReload=/usr/local/bin/mediamtx-stream-manager.sh restart
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

# Resource limits
LimitNOFILE=65536
LimitNPROC=4096

# Security hardening (optional)
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/var/lib/mediamtx-ffmpeg /var/log

[Install]
WantedBy=multi-user.target
```

### Service Management Commands

```bash
# Start service
sudo systemctl start mediamtx-audio

# Stop service
sudo systemctl stop mediamtx-audio

# Restart service
sudo systemctl restart mediamtx-audio

# Check status
sudo systemctl status mediamtx-audio

# View logs
sudo journalctl -u mediamtx-audio -f

# Enable at boot
sudo systemctl enable mediamtx-audio

# Disable at boot
sudo systemctl disable mediamtx-audio
```

## USB Device Mapping

### Udev Rules: `/etc/udev/rules.d/99-usb-soundcards.rules`

Created by `usb-audio-mapper.sh` to provide persistent device names:

```bash
# Example udev rules
SUBSYSTEM=="sound", ACTION=="add|change", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0134", ATTR{id}="conference_mic_1"
SUBSYSTEM=="sound", ACTION=="add|change", ATTRS{idVendor}=="17a0", ATTRS{idProduct}=="0310", ATTR{id}="wildlife_mic"
```

### Creating Manual Mappings

```bash
# Find USB device information
lsusb -v | grep -E "(idVendor|idProduct|iProduct)"

# Create rule manually
echo 'SUBSYSTEM=="sound", ACTION=="add|change", ATTRS{idVendor}=="XXXX", ATTRS{idProduct}=="YYYY", ATTR{id}="device_name"' | \
  sudo tee -a /etc/udev/rules.d/99-usb-soundcards.rules

# Reload rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## Advanced Configurations

### Multiple USB Controllers

For systems with multiple USB controllers, distribute microphones across controllers:

```bash
# Check USB topology
lsusb -t

# Identify different controllers
ls /sys/bus/usb/devices/usb*

# Connect microphones to different root hubs
```

### Network Optimization

```yaml
# In mediamtx.yml for low latency
rtspTransports: [tcp]  # TCP only for reliability
readTimeout: 300s      # Shorter timeout
writeTimeout: 300s

# For high throughput
rtspTransports: [udp]  # UDP for performance
readBufferCount: 1024  # Larger buffers
```

### ALSA Optimization

```bash
# In audio-devices.conf
DEVICE_NAME_ALSA_BUFFER=200000  # Larger buffer for stability
DEVICE_NAME_ALSA_PERIOD=40000   # Larger period
DEVICE_NAME_THREAD_QUEUE=16384  # Larger queue
```

### CPU Affinity (Advanced)

```bash
# Pin FFmpeg processes to specific CPUs
# In service override:
[Service]
CPUAffinity=2-3  # Use CPU cores 2 and 3
```

---

**Next:** [USB Device Mapping](USB-Device-Mapping) | **Previous:** [Installation Guide](Installation-Guide) | **Home:** [Return to Wiki Home](Home)