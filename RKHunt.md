# 🔍 RKHunt

<div align="center">

![Signatures](https://img.shields.io/badge/200+-Signatures-e85aad?style=for-the-badge)
![Modules](https://img.shields.io/badge/13-Modules-1f6feb?style=for-the-badge)
![eBPF](https://img.shields.io/badge/eBPF-Detection-9e6a03?style=for-the-badge)

**Advanced Linux Rootkit Hunter**

[GitHub](https://github.com/bad-antics/nullsec-rkhunt)

</div>

---

## 📋 Overview

RKHunt is an advanced Linux rootkit detection tool with 200+ signatures, 13 detection modules, and eBPF-based real-time monitoring.

## 🎯 Detection Capabilities

### 🐛 LKM Rootkits (70+)
- reptile
- diamorphine
- suterusu
- adore-ng
- knark
- + 65 more

### 🕵️ APT Rootkits
- Turla (Penquin, Snake)
- Equation Group
- Drovorub (GRU)
- HiddenWasp
- Winnti

### 🔬 eBPF Malware
- ebpfkit
- bpfdoor
- pamspy
- boopkit
- TripleCross

### 💾 Bootkit Detection
- BlackLotus
- MoonBounce
- ESPecter
- CosmicStrand

## 🛠️ Modules

| Module | Purpose |
|--------|---------|
| lkm_scan | Loadable kernel module detection |
| syscall_check | System call table verification |
| proc_scan | /proc filesystem analysis |
| net_check | Hidden network connections |
| file_scan | Hidden file detection |
| ebpf_mon | eBPF program monitoring |
| mem_scan | Memory forensics |
| boot_check | Bootloader verification |

## 🚀 Usage

```bash
# Install
git clone https://github.com/bad-antics/nullsec-rkhunt.git
cd nullsec-rkhunt
make && sudo make install

# Run full scan
sudo rkhunt --full

# Quick scan
sudo rkhunt --quick

# eBPF monitoring
sudo rkhunt --ebpf-monitor
```

---

<div align="center">

[← Back to Home](Home)

</div>
