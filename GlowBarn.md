# 👻 GlowBarn

<div align="center">

![Rust](https://img.shields.io/badge/Rust-Performance-e85aad?style=for-the-badge)
![WebSocket](https://img.shields.io/badge/WebSocket-Realtime-00ff00?style=for-the-badge)
![RPi](https://img.shields.io/badge/RPi-Buildroot-9e6a03?style=for-the-badge)

**Paranormal Monitoring System**

[GlowBarn RS](https://github.com/bad-antics/glowbarn-rs) • [GlowBarn OS](https://github.com/bad-antics/glowbarn-os)

</div>

---

## �� Overview

GlowBarn is a high-performance paranormal event tracking system with multi-sensor support and custom Buildroot-based Linux OS for Raspberry Pi.

## ✨ Features

### 🎛️ Sensors
- EMF detection
- Temperature monitoring
- Barometric pressure
- UV light levels
- Motion detection
- Audio analysis

### 📡 Real-time Streaming
- WebSocket API
- Live dashboard
- Mobile app support
- Alerting system

### 🖥️ GlowBarn OS
- Custom Buildroot Linux
- Raspberry Pi optimized
- < 50MB footprint
- Auto-start services

## 🛠️ Components

| Component | Language | Purpose |
|-----------|----------|---------|
| glowbarn-rs | Rust | Core sensor daemon |
| glowbarn-api | Rust | WebSocket server |
| glowbarn-web | TypeScript | Web dashboard |
| glowbarn-os | Buildroot | Custom Linux OS |

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/bad-antics/glowbarn-rs.git

# Build
cargo build --release

# Run
./target/release/glowbarn
```

---

<div align="center">

[← Back to Home](Home)

</div>
