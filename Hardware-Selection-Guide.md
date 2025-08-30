<html><head></head><body><h1>Hardware Selection Guide</h1>
<p>Comprehensive guide for selecting hardware for your LyreBirdAudio deployment.</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="#quick-recommendations">Quick Recommendations</a></li>
<li><a href="#system-hardware">System Hardware</a></li>
<li><a href="#usb-microphones">USB Microphones</a></li>
<li><a href="#usb-hubs-and-power">USB Hubs and Power</a></li>
<li><a href="#network-infrastructure">Network Infrastructure</a></li>
<li><a href="#use-case-configurations">Use Case Configurations</a></li>
<li><a href="#budget-considerations">Budget Considerations</a></li>
</ul>
<h2>Quick Recommendations</h2>
<h3>By Number of Microphones</h3>

Microphones | Recommended Hardware | Budget Option | Notes
-- | -- | -- | --
1-2 | Raspberry Pi 4/5 (4GB+) | Raspberry Pi Zero 2 W | USB bandwidth sufficient
3-4 | Intel N100 Mini PC | Older generation Mini PC | Dedicated USB controller needed
5-8 | Intel N200/N305 Mini PC | Used desktop computer | Multiple USB controllers required
9-16 | Full desktop/server | Refurbished server | Consider professional audio interface


<h4>Network Sizing</h4>
<pre><code>Example: 8 microphones with Opus 128k
8 × 150 Kbps = 1.2 Mbps per client
10 clients = 12 Mbps total
Add 100% overhead = 24 Mbps recommended
</code></pre>
<h3>Network Equipment</h3>
<h4>Switches</h4>
<p><strong>For small deployments (1-10 streams):</strong></p>
<ul>
<li>Unmanaged gigabit switch sufficient</li>
<li>8-16 port models common</li>
</ul>
<p><strong>For medium deployments (10-50 streams):</strong></p>
<ul>
<li>Managed switch with VLAN support</li>
<li>QoS/Priority queuing capabilities</li>
<li>24-48 ports</li>
</ul>
<p><strong>For large deployments (50+ streams):</strong></p>
<ul>
<li>Enterprise switch with PoE+</li>
<li>Multicast support</li>
<li>Redundant power supplies</li>
<li>Stackable for expansion</li>
</ul>
<h4>Wireless Considerations</h4>
<p><strong>Not recommended for production</strong>, but if necessary:</p>
<ul>
<li>WiFi 6 (802.11ax) minimum</li>
<li>Dedicated SSID for streaming</li>
<li>5GHz band only</li>
<li>WPA3 Enterprise security</li>
</ul>
<h2>Use Case Configurations</h2>
<h3>Home Wildlife Monitoring</h3>
<p><strong>Components:</strong></p>
<ul>
<li>Single-board computer (Raspberry Pi 4 or similar)</li>
<li>1-2 USB microphones with windscreens</li>
<li>Weatherproof enclosure</li>
<li>Power over Ethernet for single cable solution</li>
<li>SD card for operating system</li>
</ul>
<p><strong>Setup:</strong></p>
<pre><code class="language-bash"># Optimize for outdoor use
DEVICE_OUTDOOR1_SAMPLE_RATE=44100
DEVICE_OUTDOOR1_CHANNELS=1
DEVICE_OUTDOOR1_CODEC=opus
DEVICE_OUTDOOR1_BITRATE=96k
DEVICE_OUTDOOR1_ALSA_BUFFER=200000  # Stable in wind
</code></pre>
<h3>Small Conference Room</h3>
<p><strong>Components:</strong></p>
<ul>
<li>Entry-level Mini PC (Intel N100 or similar)</li>
<li>2-4 Boundary microphones</li>
<li>Powered USB hub</li>
<li>Ceiling or table mounting</li>
<li>Gigabit network connection</li>
</ul>
<p><strong>Network Architecture:</strong></p>
<pre><code>Conference Room
├── Mini PC
├── USB Hub (powered)
│   ├── Front Mic
│   ├── Rear Mic
│   ├── Left Mic
│   └── Right Mic
└── Network (VLAN isolated)
</code></pre>
<h3>Multi-Room Office</h3>
<p><strong>Components per room:</strong></p>
<ul>
<li>Mini PC (Intel N100/N200)</li>
<li>2-4 Conference microphones</li>
<li>Managed PoE+ switch (central)</li>
<li>VLAN per room for isolation</li>
</ul>
<p><strong>Central Infrastructure:</strong></p>
<ul>
<li>Recording server (optional)</li>
<li>Centralized management</li>
<li>Backup/redundancy</li>
</ul>
<h3>Professional Recording Studio</h3>
<p><strong>Components:</strong></p>
<ul>
<li>Workstation-class PC
<ul>
<li>Multi-core CPU (8+ cores)</li>
<li>32GB+ RAM</li>
<li>Multiple USB controllers</li>
</ul>
</li>
<li>8-16 Professional USB microphones</li>
<li>Industrial powered USB hubs</li>
<li>10Gb network capability</li>
<li>UPS backup power</li>
</ul>
<h2>Budget Considerations</h2>
<h3>Cost Optimization Strategies</h3>
<h4>Buy Used/Refurbished</h4>
<ul>
<li>Previous generation mini PCs</li>
<li>Refurbished enterprise desktops</li>
<li>Older Raspberry Pi models</li>
</ul>
<h4>DIY Approach</h4>
<ul>
<li>Build your own Mini PC</li>
<li>Use existing hardware</li>
<li>Repurpose old computers</li>
</ul>
<h4>Bulk Purchasing</h4>
<ul>
<li>Educational discounts</li>
<li>Volume pricing</li>
<li>Group purchases</li>
</ul>
<h3>Total Cost of Ownership</h3>
<pre><code>Initial Hardware: $X
+ Power consumption (yearly): $X * 0.1
+ Maintenance/replacement (yearly): $X * 0.05
+ Network infrastructure: One-time
+ Software licenses: $0 (open source)
= Total 3-year cost
</code></pre>
<h2>Hardware Validation</h2>
<h3>Testing Your Hardware</h3>
<p>Before deployment, validate your hardware:</p>
<pre><code class="language-bash"># Check USB controllers
lsusb -t

# Check available USB bandwidth
cat /sys/bus/usb/devices/*/speed

# Test audio devices
arecord -l

# Check system resources
free -h
df -h

# Monitor during operation
top
iotop
</code></pre>
<h3>Performance Metrics to Monitor</h3>
<ul>
<li>CPU usage per stream: Target &lt; 10%</li>
<li>Memory usage per stream: Target &lt; 50MB</li>
<li>USB bandwidth utilization: Keep &lt; 80%</li>
<li>Network throughput: Monitor for consistency</li>
<li>Temperature: Ensure adequate cooling</li>
</ul>
<hr>
<p><strong>Next:</strong> <a>Use Case Examples</a> | <strong>Previous:</strong> <a>System Requirements</a></p></body></html># Hardware Selection Guide

Comprehensive guide for selecting hardware for your LyreBirdAudio deployment.

## Table of Contents
- [[Quick Recommendations](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#quick-recommendations)](#quick-recommendations)
- [[System Hardware](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#system-hardware)](#system-hardware)
- [[USB Microphones](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#usb-microphones)](#usb-microphones)
- [[USB Hubs and Power](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#usb-hubs-and-power)](#usb-hubs-and-power)
- [[Network Infrastructure](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#network-infrastructure)](#network-infrastructure)
- [[Use Case Configurations](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#use-case-configurations)](#use-case-configurations)
- [[Budget Considerations](https://github.com/tomtom215/LyreBirdAudio/wiki/_new#budget-considerations)](#budget-considerations)

## Quick Recommendations

### By Number of Microphones

| Microphones | Recommended Hardware | Budget Option | Notes |
|------------|---------------------|---------------|-------|
| 1-2 | Raspberry Pi 4/5 (4GB+) | Raspberry Pi Zero 2 W | USB bandwidth sufficient |
| 3-4 | Intel N100 Mini PC | Older generation Mini PC | Dedicated USB controller needed |
| 5-8 | Intel N200/N305 Mini PC | Used desktop computer | Multiple USB controllers required |
| 9-16 | Full desktop/server | Refurbished server | Consider professional audio interface |

### By Use Case

| Use Case | Hardware Type | Microphones | Network |
|----------|--------------|-------------|---------|
| Home/Hobby | Raspberry Pi 4 | 1-2 USB mics | Home WiFi/Ethernet |
| Small Office | Entry-level Mini PC | 2-4 conference mics | Gigabit Ethernet |
| Conference Rooms | Mid-range Mini PC | 4-6 boundary mics | Dedicated VLAN |
| Wildlife Monitoring | Weatherproof SBC | 1-2 outdoor mics | 4G/LTE or PoE |
| Professional Recording | Desktop workstation | 8+ studio mics | 10Gb Ethernet |

## System Hardware

### Raspberry Pi Options

#### Raspberry Pi 5 (8GB)
**Best for: 1-2 microphones, enthusiast projects**

**Specifications:**
- CPU: Quad-core ARM Cortex-A76 @ 2.4GHz
- RAM: 8GB LPDDR4X
- USB: 2x USB 3.0, 2x USB 2.0
- Network: Gigabit Ethernet, WiFi 6
- Power: 27W max (5V @ 5A)

**Pros:**
- Latest hardware with best performance
- USB 3.0 support
- Active cooling options
- Good community support

**Cons:**
- Higher power consumption
- More expensive than older models
- Limited to 2 microphones reliably

**Configuration Tips:**
```bash
# Enable maximum USB current
echo "max_usb_current=1" | sudo tee -a /boot/config.txt

# Overclock for better performance (optional)
echo "over_voltage=6" | sudo tee -a /boot/config.txt
echo "arm_freq=2800" | sudo tee -a /boot/config.txt
```

#### Raspberry Pi 4 Model B (4GB)
**Best for: 1-2 microphones, budget-conscious**

**Specifications:**
- CPU: Quad-core ARM Cortex-A72 @ 1.5GHz
- RAM: 4GB LPDDR4
- USB: 2x USB 3.0, 2x USB 2.0
- Network: Gigabit Ethernet, WiFi 5
- Power: 15W typical

**Pros:**
- Proven reliability
- Good price/performance
- Wide accessory ecosystem
- Lower power than Pi 5

**Cons:**
- USB bandwidth limitations
- Thermal throttling without cooling
- Maximum 2 microphones

#### Raspberry Pi Zero 2 W
**Best for: Single microphone, remote locations**

**Specifications:**
- CPU: Quad-core ARM Cortex-A53 @ 1GHz
- RAM: 512MB
- USB: 1x Micro USB OTG
- Network: WiFi only
- Power: 3W typical

**Pros:**
- Extremely low power
- Very compact
- Inexpensive

**Cons:**
- Single USB port (needs hub for multiple devices)
- Limited processing power
- WiFi only (no Ethernet)

### Mini PC Options

#### Intel N100 Based Systems
**Best for: 3-4 microphones, small offices**

**Specifications:**
- CPU: Intel N100 (4 cores @ 3.4GHz)
- RAM: 8-16GB DDR4/DDR5
- USB: Typically 4x USB 3.0
- Network: Gigabit Ethernet
- Power: 15-25W typical

**Pros:**
- Excellent price/performance
- Low power consumption
- Silent operation (passive cooling possible)
- x86 compatibility

**Cons:**
- Limited USB controllers (usually 1)
- No expansion slots

**Optimization:**
```bash
# CPU governor for consistent performance
echo "performance" | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Disable CPU throttling
systemctl disable thermald
```

#### Intel N200/N305 Systems
**Best for: 5-8 microphones, conference rooms**

**Specifications:**
- CPU: Intel N200 (4 cores) / N305 (8 cores)
- RAM: 16-32GB DDR5
- USB: 6+ USB ports
- Network: 2.5Gb Ethernet possible
- Power: 25-35W

**Pros:**
- More CPU cores
- Better multi-stream performance
- Often dual Ethernet
- More USB bandwidth

### Desktop/Server Options

#### Used/Refurbished Systems
**Best for: 4-8 microphones, budget deployments**

**What to look for:**
- Multiple USB controllers (check with `lsusb -t`)
- USB 3.0 support
- At least 8GB RAM
- Gigabit Ethernet
- Low idle power consumption

**Pros:**
- Inexpensive used market
- Reliable hardware
- Multiple USB controllers
- Easy to service

**Cons:**
- Higher power consumption
- Larger form factor
- May need USB 3.0 expansion card

#### Purpose-Built Server
**Best for: 16+ microphones, professional installations**

**Recommended specifications:**
- Modern multi-core CPU (8+ cores)
- 32GB+ RAM (ECC preferred)
- Multiple PCIe slots for USB expansion cards
- Redundant power supplies
- 10Gb network capability
- SSD for OS, HDD for recordings if needed

## USB Microphones

### Entry Level ($20-50)

**Typical specifications:**
- Frequency Response: 50Hz-15kHz typical
- Bit Depth: 16-bit
- Sample Rate: 44.1/48kHz
- Pattern: Usually cardioid

**Best for:**
- Testing and development
- Basic voice capture
- Budget deployments

**Configuration:**
```bash
DEVICE_GENERIC_SAMPLE_RATE=44100
DEVICE_GENERIC_CHANNELS=1
DEVICE_GENERIC_BITRATE=64k
```

### Mid-Range ($50-150)

**Typical specifications:**
- Frequency Response: 20Hz-20kHz
- Bit Depth: 16/24-bit
- Sample Rate: 48kHz
- Multiple pickup patterns available

**Best for:**
- Conference rooms
- Podcasting
- High-quality voice

**Configuration:**
```bash
DEVICE_CONFERENCE_SAMPLE_RATE=48000
DEVICE_CONFERENCE_CHANNELS=1
DEVICE_CONFERENCE_BITRATE=128k
DEVICE_CONFERENCE_FORMAT=s16le
```

### Professional ($150+)

**Typical specifications:**
- Frequency Response: 20Hz-20kHz
- Bit Depth: 24-bit
- Sample Rate: 48kHz or higher
- Professional-grade components

**Best for:**
- Studio recording
- Broadcasting
- Music capture
- Demanding applications

### Specialized Microphones

#### Boundary/Conference Microphones
**Best for:**
- Conference tables
- Meeting rooms
- 360° pickup

#### Outdoor/Wildlife Microphones
**Requirements:**
- Weatherproof housing
- Wind protection
- Extended cables
- Omnidirectional pattern preferred

## USB Hubs and Power

### Critical Considerations

#### Power Requirements
Each USB microphone typically draws:
- Idle: 50-100mA
- Active: 150-500mA

**Calculation Example:**
```
4 microphones × 500mA = 2000mA (2A) minimum
Add 50% safety margin = 3A recommended
```

### USB Hub Requirements

#### For 2-4 Microphones
- Powered hub with external adapter (12V/3A minimum)
- Per-port power: 900mA minimum
- Individual port switches (helpful for troubleshooting)
- USB 3.0 support

#### For 5-8 Microphones
- Industrial-grade powered hub
- 12V/4A or higher power adapter
- Mounting options
- Over-current protection

#### Professional Solutions
- Programmable power management
- Per-port current monitoring
- Remote management capabilities
- Redundant power input

### USB Layout Best Practices

```
System USB Controller 1
├── Hub 1 (Powered)
│   ├── Mic 1
│   └── Mic 2
└── Hub 2 (Powered)
    ├── Mic 3
    └── Mic 4

System USB Controller 2
├── Hub 3 (Powered)
│   ├── Mic 5
│   └── Mic 6
└── Direct Connection
    └── Mic 7 (High priority)
```

## Network Infrastructure

### Bandwidth Requirements

#### Per Stream Bandwidth
| Codec | Quality | Bandwidth |
|-------|---------|-----------|
| Opus | 64k | ~80 Kbps |
| Opus | 128k | ~150 Kbps |
| AAC | 128k | ~150 Kbps |
| MP3 | 192k | ~220 Kbps |
| PCM | 48kHz/16-bit | ~1.5 Mbps |

#### Network Sizing
```
Example: 8 microphones with Opus 128k
8 × 150 Kbps = 1.2 Mbps per client
10 clients = 12 Mbps total
Add 100% overhead = 24 Mbps recommended
```

### Network Equipment

#### Switches
**For small deployments (1-10 streams):**
- Unmanaged gigabit switch sufficient
- 8-16 port models common

**For medium deployments (10-50 streams):**
- Managed switch with VLAN support
- QoS/Priority queuing capabilities
- 24-48 ports

**For large deployments (50+ streams):**
- Enterprise switch with PoE+
- Multicast support
- Redundant power supplies
- Stackable for expansion

#### Wireless Considerations
**Not recommended for production**, but if necessary:
- WiFi 6 (802.11ax) minimum
- Dedicated SSID for streaming
- 5GHz band only
- WPA3 Enterprise security

## Use Case Configurations

### Home Wildlife Monitoring

**Components:**
- Single-board computer (Raspberry Pi 4 or similar)
- 1-2 USB microphones with windscreens
- Weatherproof enclosure
- Power over Ethernet for single cable solution
- SD card for operating system

**Setup:**
```bash
# Optimize for outdoor use
DEVICE_OUTDOOR1_SAMPLE_RATE=44100
DEVICE_OUTDOOR1_CHANNELS=1
DEVICE_OUTDOOR1_CODEC=opus
DEVICE_OUTDOOR1_BITRATE=96k
DEVICE_OUTDOOR1_ALSA_BUFFER=200000  # Stable in wind
```

### Small Conference Room

**Components:**
- Entry-level Mini PC (Intel N100 or similar)
- 2-4 Boundary microphones
- Powered USB hub
- Ceiling or table mounting
- Gigabit network connection

**Network Architecture:**
```
Conference Room
├── Mini PC
├── USB Hub (powered)
│   ├── Front Mic
│   ├── Rear Mic
│   ├── Left Mic
│   └── Right Mic
└── Network (VLAN isolated)
```

### Multi-Room Office

**Components per room:**
- Mini PC (Intel N100/N200)
- 2-4 Conference microphones
- Managed PoE+ switch (central)
- VLAN per room for isolation

**Central Infrastructure:**
- Recording server (optional)
- Centralized management
- Backup/redundancy

### Professional Recording Studio

**Components:**
- Workstation-class PC
  - Multi-core CPU (8+ cores)
  - 32GB+ RAM
  - Multiple USB controllers
- 8-16 Professional USB microphones
- Industrial powered USB hubs
- 10Gb network capability
- UPS backup power

## Budget Considerations

### Cost Optimization Strategies

#### Buy Used/Refurbished
- Previous generation mini PCs
- Refurbished enterprise desktops
- Older Raspberry Pi models

#### DIY Approach
- Build your own Mini PC
- Use existing hardware
- Repurpose old computers

#### Bulk Purchasing
- Educational discounts
- Volume pricing
- Group purchases

### Total Cost of Ownership

```
Initial Hardware: $X
+ Power consumption (yearly): $X * 0.1
+ Maintenance/replacement (yearly): $X * 0.05
+ Network infrastructure: One-time
+ Software licenses: $0 (open source)
= Total 3-year cost
```

## Hardware Validation

### Testing Your Hardware

Before deployment, validate your hardware:

```bash
# Check USB controllers
lsusb -t

# Check available USB bandwidth
cat /sys/bus/usb/devices/*/speed

# Test audio devices
arecord -l

# Check system resources
free -h
df -h

# Monitor during operation
top
iotop
```

### Performance Metrics to Monitor

- CPU usage per stream: Target < 10%
- Memory usage per stream: Target < 50MB
- USB bandwidth utilization: Keep < 80%
- Network throughput: Monitor for consistency
- Temperature: Ensure adequate cooling

---

**Next:** [Use Case Examples](Use-Case-Examples) | **Previous:** [System Requirements](System-Requirements)