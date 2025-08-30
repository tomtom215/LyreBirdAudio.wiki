# Hardware Selection Guide

Comprehensive guide for selecting hardware for your LyreBirdAudio deployment.

## Table of Contents
- [Quick Recommendations](#quick-recommendations)
- [System Hardware](#system-hardware)
- [USB Microphones](#usb-microphones)
- [USB Hubs and Power](#usb-hubs-and-power)
- [Network Infrastructure](#network-infrastructure)
- [Use Case Configurations](#use-case-configurations)
- [Budget Considerations](#budget-considerations)
- [Hardware Validation](#hardware-validation)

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
| Home/Hobby | Single board computer | 1-2 USB mics | Home WiFi/Ethernet |
| Small Office | Entry-level Mini PC | 2-4 conference mics | Gigabit Ethernet |
| Conference Rooms | Mid-range Mini PC | 4-6 boundary mics | Dedicated VLAN |
| Wildlife Monitoring | Weatherproof SBC | 1-2 outdoor mics | 4G/LTE or PoE |
| Professional Recording | Desktop workstation | 8+ studio mics | 10Gb Ethernet |

## System Hardware

### Single Board Computers

#### Raspberry Pi 5 (8GB)
**Best for: 1-2 microphones, enthusiast projects**

**Specifications:**
- CPU: Quad-core ARM Cortex-A76 @ 2.4GHz
- RAM: 8GB LPDDR4X
- USB: 2x USB 3.0, 2x USB 2.0
- Network: Gigabit Ethernet, WiFi 6
- Power: 27W max (5V @ 5A)

**Pros:**
- Latest hardware with improved performance
- USB 3.0 support
- Active cooling options available
- Large community support

**Cons:**
- Higher power consumption than Pi 4
- More expensive than older models
- Limited to 2 microphones reliably

**Configuration Tips:**
```bash
# Enable maximum USB current
echo "max_usb_current=1" | sudo tee -a /boot/config.txt

# Optional: Overclock for better performance
echo "over_voltage=6" | sudo tee -a /boot/config.txt
echo "arm_freq=2800" | sudo tee -a /boot/config.txt
```

#### Raspberry Pi 4 Model B (4GB)
**Best for: 1-2 microphones, stable deployments**

**Specifications:**
- CPU: Quad-core ARM Cortex-A72 @ 1.5GHz
- RAM: 4GB LPDDR4
- USB: 2x USB 3.0, 2x USB 2.0
- Network: Gigabit Ethernet, WiFi 5
- Power: 15W typical

**Pros:**
- Proven reliability
- Lower power consumption
- Good price/performance ratio
- Mature software support

**Cons:**
- Older CPU architecture
- Needs cooling for 24/7 operation
- USB bandwidth shared between ports

### Mini PCs

#### Intel N100 Based Systems
**Best for: 3-4 microphones, small deployments**

**Typical Specifications:**
- CPU: Intel N100 (4 cores, up to 3.4GHz)
- RAM: 8-16GB DDR4/DDR5
- USB: 4-6 ports (mix of USB 2.0/3.0)
- Network: 2.5Gb Ethernet typical
- Power: 15-25W TDP

**Key Features to Look For:**
- Multiple USB controllers (check chipset specs)
- Passive or quiet cooling
- M.2 SSD support
- Dual network ports (optional)

**Performance Expectations:**
- Can handle 3-4 streams reliably
- Low power consumption
- Silent or near-silent operation

#### Intel N200/N305 Based Systems
**Best for: 5-8 microphones, professional deployments**

**Typical Specifications:**
- CPU: Intel N200/N305 (8 cores)
- RAM: 16-32GB DDR5
- USB: 6-8 ports across multiple controllers
- Network: 2.5Gb or 10Gb Ethernet
- Power: 15-35W TDP

**Selection Criteria:**
- Verify multiple USB root hubs
- Check for PCIe expansion slots
- Ensure adequate cooling
- Consider redundant power supplies

### Desktop Systems

**When to Choose Desktop:**
- Need for 8+ simultaneous streams
- Requirement for PCIe expansion cards
- Need for professional audio interfaces
- Redundancy requirements

**Minimum Specifications:**
- CPU: Intel i5 or AMD Ryzen 5 (6+ cores)
- RAM: 16GB minimum
- Storage: SSD for OS and logs
- USB: Multiple controllers via PCIe cards
- Network: Gigabit minimum

## USB Microphones

### Microphone Selection Criteria

#### Audio Quality Requirements
- **Sample Rate**: 44.1kHz or 48kHz standard
- **Bit Depth**: 16-bit minimum, 24-bit preferred
- **Frequency Response**: 20Hz-20kHz for full range
- **Signal-to-Noise Ratio**: >60dB for clear audio

#### USB Specifications
- **USB Audio Class**: UAC1 or UAC2 compliant
- **Power Draw**: <500mA for bus power
- **Cable Length**: <5m without repeater

#### Form Factors

**Desktop Microphones**
- Stand-mounted design
- Integrated controls
- Multiple pickup patterns
- Best for: Fixed installations

**Lavalier/Clip Microphones**
- Small form factor
- Omnidirectional pattern
- Lower power consumption
- Best for: Discrete monitoring

**Boundary Microphones**
- Flat profile design
- Wide pickup area
- Conference optimized
- Best for: Meeting rooms

**Measurement Microphones**
- Calibrated response
- Omnidirectional pattern
- Weather resistant options
- Best for: Environmental monitoring

### Microphone Configuration Examples

#### Conference Room Setup
```bash
# In /etc/mediamtx/audio-devices.conf
DEVICE_CONFERENCE_CENTER_SAMPLE_RATE=48000
DEVICE_CONFERENCE_CENTER_CHANNELS=2
DEVICE_CONFERENCE_CENTER_FORMAT=s16le
DEVICE_CONFERENCE_CENTER_CODEC=opus
DEVICE_CONFERENCE_CENTER_BITRATE=128k
```

#### Wildlife Monitoring
```bash
# Optimized for long-term outdoor use
DEVICE_OUTDOOR_MIC_SAMPLE_RATE=44100
DEVICE_OUTDOOR_MIC_CHANNELS=1
DEVICE_OUTDOOR_MIC_FORMAT=s16le
DEVICE_OUTDOOR_MIC_CODEC=opus
DEVICE_OUTDOOR_MIC_BITRATE=64k
```

## USB Hubs and Power

### Hub Requirements

#### Power Specifications
- **Powered Hub Required**: Each mic needs 150-500mA
- **Power Budget**: 500mA per port minimum
- **Total Power**: (Number of mics × 500mA) + 20% overhead

#### USB Standards
- **USB 3.0 Preferred**: Better bandwidth and power
- **Multiple Transaction Translators**: For USB 2.0 devices
- **Industrial Grade**: For 24/7 operation

### Power Calculations

```bash
# Example: 4 microphones
Per mic power: 300mA average
Total USB power: 4 × 300mA = 1200mA
With overhead: 1200mA × 1.2 = 1440mA
Hub requirement: 2A minimum @ 5V
```

### Hub Selection Guidelines

**For 1-4 Microphones:**
- 4-port powered hub
- 2A+ power adapter
- USB 3.0 compatible
- Metal construction preferred

**For 5-8 Microphones:**
- 7 or 10-port powered hub
- 4A+ power adapter
- Individual port switches (optional)
- Over-current protection

**For 9+ Microphones:**
- Multiple hubs on different controllers
- Or professional USB distribution system
- Consider rack-mount solutions
- Redundant power supplies

## Network Infrastructure

### Bandwidth Requirements

#### Per-Stream Bandwidth
```
Codec    | Quality | Bandwidth
---------|---------|----------
Opus     | Low     | 32 kbps
Opus     | Medium  | 64 kbps
Opus     | High    | 128 kbps
AAC      | Medium  | 96 kbps
AAC      | High    | 192 kbps
PCM      | Raw     | 1.5 Mbps
```

#### Network Calculation
```bash
# Example: 8 streams at high quality
Per stream: 128 kbps
Total bandwidth: 8 × 128 = 1024 kbps = 1 Mbps
With overhead (20%): 1.2 Mbps
With headroom (2x): 2.4 Mbps minimum
```

### Network Requirements by Scale

**Small (1-4 streams):**
- 100Mbps Ethernet sufficient
- Consumer router adequate
- WiFi possible but not recommended

**Medium (5-16 streams):**
- Gigabit Ethernet required
- Managed switch recommended
- Dedicated VLAN for audio
- QoS configuration helpful

**Large (17+ streams):**
- 10Gb backbone recommended
- Enterprise switching
- Multicast optimization
- Redundant paths

## Use Case Configurations

### Home Studio
```yaml
Hardware: Intel N100 Mini PC
Microphones: 2 × USB condenser mics
Network: Gigabit Ethernet
Storage: 256GB SSD
Configuration:
  - 48kHz/24-bit recording
  - Opus codec @ 256kbps
  - Low latency buffers
```

### Conference Room
```yaml
Hardware: Intel N200 Mini PC
Microphones: 4 × boundary microphones
Network: Dedicated VLAN
Storage: 512GB SSD
Configuration:
  - 48kHz/16-bit
  - Opus codec @ 128kbps
  - Echo cancellation enabled
```

### Wildlife Monitoring Station
```yaml
Hardware: Raspberry Pi 4 in weatherproof case
Microphones: 1 × outdoor measurement mic
Network: 4G LTE modem
Power: Solar panel + battery
Configuration:
  - 44.1kHz/16-bit
  - Opus codec @ 64kbps
  - Scheduled recording periods
```

## Budget Considerations

### Cost Per Stream

```
Component         | Budget  | Mid-Range | Professional
-----------------|---------|-----------|-------------
System           | $50     | $200      | $500+
Microphone       | $30     | $100      | $300+
USB Hub (shared) | $20     | $50       | $100+
Network (shared) | $10     | $30       | $100+
-----------------|---------|-----------|-------------
Total per stream | $110    | $380      | $1100+
```

### Total Cost of Ownership

```
Initial Hardware: $X
+ Power consumption (yearly): $X × 0.05
+ Maintenance/replacement (yearly): $X × 0.1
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

### Stress Testing

```bash
# Start all streams
sudo systemctl start mediamtx-audio

# Monitor for 24 hours
watch -n 60 'systemctl status mediamtx-audio'

# Check for errors
journalctl -u mediamtx-audio | grep -i error

# Verify stream stability
for i in {1..100}; do
  curl http://localhost:9997/v3/paths/list
  sleep 60
done
```

---

**Next:** [USB Device Mapping](USB-Device-Mapping) | **Previous:** [System Requirements](System-Requirements) | **Home:** [Return to Wiki Home](Home)