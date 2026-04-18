# 3p0ch | AI Combat Robot

**The first hobbyist-level AI-autonomous combat robot that learns from its losses**

[![Status](https://img.shields.io/badge/Status-Phase%201-yellow)]()
[![Version](https://img.shields.io/badge/Version-v0.1-blue)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-Live-success)](https://d3nny-sf.github.io/3p0ch/)
[![NHRL](https://img.shields.io/badge/League-NHRL-red)](https://nhrl.io/)

---

## 🤖 About

**3p0ch** (pronounced "Epoch") is a 3-pound beetleweight combat robot designed to learn from fight data using onboard AI.

- **Weight Class:** Beetleweight (3 lb / 1360g)
- **AI Compute:** NVIDIA Jetson Orin Nano 8GB
- **Storage:** MinIO AIStor for training data
- **Vision:** YOLOv8 real-time object detection
- **League:** NHRL (National Havoc Robot League)

**The robot learns from its losses.**

---

## 🔗 Quick Links

| Page | Description |
|---|---|
| 🏠 [Home](https://d3nny-sf.github.io/3p0ch/) | Overview, stats, tech stack |
| 🔧 [Tech](https://d3nny-sf.github.io/3p0ch/tech.html) | Specs, 4-phase roadmap, training pipeline |
| 🏗️ [Build](https://d3nny-sf.github.io/3p0ch/build.html) | Progress tracker, timeline, gallery |
| ⚔️ [Compete](https://d3nny-sf.github.io/3p0ch/compete.html) | Events, NHRL arena specs, fight log |

---

## 📅 Timeline

- **Feb 2026:** Project kickoff, CAD design, website launch ✓
- **Apr 2026:** Schedule re-baselined (Sacramento skipped due to GTC conflict)
- **Aug 2026:** Hardware arriving, assembly beginning
- **Sep 19-20, 2026:** NHRL September Tournament (Observational)
- **Q4 2026:** First Fight (debut competition)

---

## 🛠️ Tech Stack

**On-Robot:**
- NVIDIA Jetson Orin Nano 8GB
- YOLOv8 object detection
- 2S LiPo (7.4V, 450mAh)
- FrSky radio control

**Training:**
- MinIO AIStor (object storage)
- PyTorch deep learning
- NVIDIA Jetson AGX Thor (training workstation)

**Fabrication:**
- Bambu Lab P1S 3D printer
- Fusion 360 CAD design
- PETG-CF frame material

---

## 🗺️ Phase Roadmap

| Phase | Status | Focus |
|---|---|---|
| **01** — Manual Combat Bot | 🟡 In Progress | RC-piloted, collect training data |
| **02** — Vision + Tracking | ⚪ Planned | YOLOv8 onboard, opponent detection |
| **03** — Targeting Assist | ⚪ Planned | Hybrid RC + AI-assisted control |
| **04** — Full Autonomous | ⚪ Future | Closed-loop AI decision-making |

Each phase feeds training data back into the model. Every fight is an epoch.

---

## 👀 Follow the Build

- ⭐ **Star** this repo to follow milestones
- 👁️ **Watch** for release notifications (fight results, phase transitions)
- 💬 **Discord:** [NHRL Community](https://discord.gg/nhrl)
- 🌐 **Live site:** [d3nny-sf.github.io/3p0ch](https://d3nny-sf.github.io/3p0ch/)

---

## 🤝 Contributing

This is a solo hobbyist project in active development, so PRs are currently **closed**. However:

- 🐛 **Bug reports** on the website are welcome via [Issues](https://github.com/d3nny-sf/3p0ch/issues)
- 💡 **Ideas & feedback** welcome on Discord
- 🔬 **Fellow NHRL builders:** hit me up — always down to talk beetleweight strategy

---

## 🙏 Acknowledgements

Huge appreciation to the communities and tools making this possible:

- **[NHRL](https://nhrl.io/)** — running the best combat robotics league in the world
- **[NVIDIA](https://www.nvidia.com/)** — Jetson platform for edge AI inference
- **[MinIO](https://min.io/)** — AIStor for training data pipeline
- **[Ultralytics](https://ultralytics.com/)** — YOLOv8 object detection
- **[Bambu Lab](https://bambulab.com/)** — P1S printer for rapid iteration
- **[Autodesk](https://www.autodesk.com/products/fusion-360/)** — Fusion 360 CAD
- **The NHRL Discord community** — for the wisdom, war stories, and encouragement

---

## ⚖️ Legal

**3p0ch is a sport combat robot for NHRL-sanctioned competition only.**

NOT affiliated with military, defense, or weapons development.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

Copyright (c) 2026 3p0ch Project.

---

**© 2026 3p0ch • Training... One Epoch at a Time**

<!-- Last updated: 2026-04-17 -->
