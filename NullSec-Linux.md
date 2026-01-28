# 🐧 NullSec Linux

<div align="center">

![NullSec Linux](https://img.shields.io/badge/NullSec_Linux-v5.0-00ff00?style=for-the-badge)
![Tools](https://img.shields.io/badge/135+-Tools-blue?style=for-the-badge)
![Editions](https://img.shields.io/badge/5-Editions-purple?style=for-the-badge)

**Complete Security-Focused Linux Distribution**

[GitHub](https://github.com/bad-antics/nullsec-linux) • [Download](#downloads) • [Documentation](#documentation)

</div>

---

## 📋 Overview

NullSec Linux is a comprehensive security-focused Linux distribution built for penetration testing, security research, and ethical hacking. It includes 135+ pre-installed tools across multiple security domains.

## �� Editions

| Edition | Focus | Use Case |
|---------|-------|----------|
| **Standard** | Full security suite | General pentesting |
| **Cloud** | AWS, GCP, Azure, K8s | Cloud security auditing |
| **AI/ML** | LLM red team, model audit | AI security research |
| **Hardware** | SDR, RFID, CAN, JTAG | Hardware hacking |
| **Automotive** | CAN, OBD-II, UDS | Vehicle security |

## 💻 Supported Architectures

- `AMD64` - Standard x86_64
- `ARM64` - Raspberry Pi, Apple Silicon
- `RISC-V` - Emerging architecture
- `Apple Silicon` - M1/M2/M3 Macs

## 🛠️ Included Tools

### Network Security
- Nmap, Masscan, Netcat
- Wireshark, tcpdump
- NullSec-NetSeer (custom)

### Web Security
- Burp Suite, OWASP ZAP
- SQLMap, XSSer
- NullSec-WebFuzz (custom)

### Reverse Engineering
- Ghidra, IDA Free
- radare2, Binary Ninja
- NullSec-BinGaze (custom)

### Password Cracking
- Hashcat, John the Ripper
- Hydra, Medusa
- NullSec-HashCrack (custom)

### Wireless
- Aircrack-ng, Kismet
- WiFi Pineapple tools
- NullSec-SDR (custom)

## 📥 Downloads

| Edition | Size | Link |
|---------|------|------|
| Standard | ~4GB | [Download](https://github.com/bad-antics/nullsec-linux/releases) |
| Cloud | ~3GB | [Download](https://github.com/bad-antics/nullsec-linux/releases) |
| AI/ML | ~8GB | [Download](https://github.com/bad-antics/nullsec-linux/releases) |

## 🚀 Quick Start

```bash
# Download ISO
wget https://github.com/bad-antics/nullsec-linux/releases/latest/download/nullsec-linux-standard-amd64.iso

# Verify checksum
sha256sum -c nullsec-linux-standard-amd64.iso.sha256

# Write to USB (replace /dev/sdX)
sudo dd if=nullsec-linux-standard-amd64.iso of=/dev/sdX bs=4M status=progress
```

## 📖 Documentation

- [[Installation Guide]]
- [[Post-Install Setup]]
- [[Tool Reference]]
- [[Building from Source]]

---

<div align="center">

[← Back to Home](Home)

</div>
