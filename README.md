# Honda MSX125 / Grom (2013–2015) — ECU Tuning Files

> XDF definitions, ROM dumps, and tuning resources for the K26 ECU found in the Honda MSX125 / Grom, model years 2013–2015.

![Honda MSX125](https://img.shields.io/badge/Honda-MSX125%20%2F%20Grom-red)
![Years](https://img.shields.io/badge/Years-2013--2015-blue)
![ECU](https://img.shields.io/badge/ECU-Keihin%20K26-lightgrey)
![Tool](https://img.shields.io/badge/Tool-TunerPro-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📋 Overview

This repository collects **XDF definition files** and reference **ROM (.bin) dumps** for tuning the ECU on the Honda MSX125 / Grom (2013–2015), which uses the Keihin **K26** ECU family. These files are meant to be used with [TunerPro](https://www.tunerpro.net/) to view and edit fuel, ignition, and limiter tables.

| Spec | Detail |
|---|---|
| Bike | Honda MSX125 / Grom |
| Years | 2013 – 2015 |
| ECU family | Keihin K26 |
| Known part numbers | `38770-K26-911`, `38770-K26-901`, others TBD |
| ROM size | 48KB (49,152 bytes) |
| Tuning software | [TunerPro](https://www.tunerpro.net/) / TunerPro RT |

---

## 📁 Repository Structure

```
honda-msx2013-2015/
├── xdf/
│   ├── 38770-K26-911.xdf        # XDF definition for K26-911
│   └── 38770-K26-901.xdf        # XDF definition for K26-901 (WIP)
├── bin/
│   ├── 38770-K26-911_stock.bin  # Stock ROM dump (reference)
│   └── ...
├── docs/
│   └── flashing-guide.md        # How to read/write your ECU
└── README.md
```

> 🚧 This repo is a work in progress — files are being added as they're reverse-engineered and verified.

---

## 🛠️ Tables Currently Mapped

| Table | Address | Description |
|---|---|---|
| TPS Breakpoints | `0x764A` | Throttle position axis (0–100%) |
| RPM Breakpoints | `0x7610` | Engine speed axis (0–12,000 RPM) |
| TPS vs RPM Fast-Idle | `0x767C` | Fuel injection duration during fast-idle |
| TPS vs RPM | `0x7C26` | Main fuel injection duration map |
| Ignition 1–6 | `0x81D0` | Primary ignition timing map |
| Ignition N | `0x84A5` | Ignition timing (neutral / idle) |
| Fuel Cut 1 / 2 | `0x20F1` / `0x54E5` | Rev limiter / fuel cut switches |

Flags such as **tip-over sensor**, **fast-idle valve**, **LTFT**, and **O2 feedback loop** are also mapped — see the XDF files for exact bit offsets.

---

## 🚀 Getting Started

### What you'll need
- [TunerPro](https://www.tunerpro.net/) (free)
- A way to read/write your ECU (e.g. a K-line USB cable + compatible flashing tool)
- Your bike's exact ECU part number (printed on the ECU casing)

### Steps
1. **Identify your ECU part number** — check the sticker on the ECU itself.
2. **Dump your stock ROM** using a compatible flashing tool. Keep this backup safe.
3. **Match the XDF** — open your `.bin` alongside the XDF file with the matching part number in TunerPro.
4. **Tune carefully** — make small changes, save often, and always keep your original dump.
5. **Flash back** once you're happy with your changes.

---

## ⚠️ Disclaimer

- Modifying your ECU can affect emissions compliance, engine reliability, and warranty coverage.
- **Always keep a backup of your original ROM** before making any changes.
- Disabling safety features (e.g. the tip-over sensor) removes a layer of protection in the event of a crash — do this at your own risk.
- These files are provided for educational and hobbyist purposes. Use them responsibly and at your own risk.

---

## 🤝 Contributing

Have a dump or XDF for a K26 variant not listed here (e.g. `K26-B13`, `K26-B42`, `K26-C31`, `K26-C12`, `K26-G11`)? Pull requests and issues are welcome — the more part numbers we map, the more complete this resource becomes for the community.

---

## 📚 Resources

- [TunerPro](https://www.tunerpro.net/) — free ECU tuning software
- [hondagrom.net](https://www.hondagrom.net/) — community forum with active tuning discussions
- [HondaECU tools on GitHub](https://github.com/aeaphichart/HondaECU-1) — ECU read/flash utilities

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
