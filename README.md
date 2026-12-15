<a href="https://efecankara.dev/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/karsterr/karsterr/main/assets/eck-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/karsterr/karsterr/main/assets/eck-banner-light.png" />
    <img src="https://raw.githubusercontent.com/karsterr/karsterr/main/assets/eck-banner-dark.png" alt="[eck] — Efe Can Kara · AI/ML & Linux Systems Engineering" width="100%" />
  </picture>
</a>

# Efe Can Kara

**AI/ML & Systems Engineer** · Muğla, Türkiye *(Remote / Open to Relocation)*

[![Portfolio](https://img.shields.io/badge/Portfolio-efecankara.dev-285c70?style=flat-square&labelColor=111111&logo=cloudflare&logoColor=e2d9da)](https://efecankara.dev/)
[![Email](https://img.shields.io/badge/Email-contact%40efecankara.dev-769da0?style=flat-square&labelColor=111111&logo=gmail&logoColor=e2d9da)](mailto:contact@efecankara.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-krefecan-353535?style=flat-square&labelColor=111111&logo=linkedin&logoColor=e2d9da)](https://www.linkedin.com/in/krefecan)
[![Upwork](https://img.shields.io/badge/Upwork-krefecan-353535?style=flat-square&labelColor=111111&logo=upwork&logoColor=e2d9da)](https://www.upwork.com/freelancers/krefecan)
[![LeetCode](https://img.shields.io/badge/LeetCode-karaec-353535?style=flat-square&labelColor=111111&logo=leetcode&logoColor=e2d9da)](https://leetcode.com/u/karaec/)
[![YouTube](https://img.shields.io/badge/YouTube-%40eckdev-353535?style=flat-square&labelColor=111111&logo=youtube&logoColor=e2d9da)](https://www.youtube.com/@eckdev)

I build practical machine learning pipelines, data workflows, and self-hosted Linux systems — focusing on reproducibility, observability, and clean engineering over hype.

- **Focus:** Applied ML / Computer Vision / NLP, Python Backend & Data Pipelines, Linux Systems & Self-Hosted Infrastructure.
- **Independent Engineering:** Co-founder & AI Engineering at [**Babintech**](https://github.com/Babintech) *(independent engineering group)*.
- **Open Source & Community:** Merged contributor to [**ChrisTitusTech/linutil (PR #1376)**](https://github.com/ChrisTitusTech/linutil/pull/1376); volunteer at **Linux Users Association of Turkey (LKD)**; participant at **Deep Jam 2026**.

---

## Featured Projects

| Project | Stack | Highlights |
|---|---|---|
| [**qnx-aeb-guard**](https://github.com/karsterr/qnx-aeb-guard) · [Demo](https://youtu.be/SujrVpIxgfI) | `C99` `QNX 8.0 RTOS` `Edge AI` `QEMU-KVM` | 4-process QNX 8.0 microkernel automotive AEB safety supervisor (`SCHED_FIFO` prio 40 100 Hz Resource Manager, Asymmetric Delay-Aware CBF, Synergistic Reverse-Switching Simplex, C99 MLP) — **0 collisions across 14/14 live fault-injection trials**, `p50 = 3.98 µs` jitter under CPU stress, `0.5–0.6 ms` `SIGKILL` respawn, **8.5× higher AI utilization** vs Latching Simplex. |
| [**job-scout**](https://github.com/karsterr/job-scout) · [Demo](https://youtu.be/M6DZeqNjQFo) | `Python` `Gemini API` `SQLite` `systemd` `RPi 5` | Self-hosted HITL job discovery & semantic scoring pipeline scanning **54+ ATS & remote feeds** (6,300+ listings/run) with structured JSON scoring, live Google Sheets sync, `ntfy` push alerts, and Uptime Kuma heartbeats. |
| [**aquatrade-mlops**](https://github.com/karsterr/aquatrade-mlops) · [Demo](https://youtu.be/gz_Z0z23Kbw) | `Python` `DuckDB` `Scikit-learn` `pytest` `CI` | Monthly aquaculture trade ETL and leakage-free recursive time-series forecasting across 7 models, explicit `skipped_incomplete` data-readiness reporting, portable model registry, and **66 pytest tests**. |
| [**nuvix**](https://github.com/karsterr/nuvix) · [Demo](https://youtu.be/nBXJKyEL5D4) | `C# 12` `.NET NativeAOT` `Linux` `SysFS` | Zero-dependency Linux TUI/CLI GPU session manager for NVIDIA Optimus laptops using direct kernel `sysfs` inspection and atomic configuration writes. |
| [**turkish-university-sentiment-analysis**](https://github.com/karsterr/turkish-university-sentiment-analysis) · [Demo](https://youtu.be/tHzWgk9q39I) | `Python` `Scikit-learn` `Dual TF-IDF` `DuckDB` `Streamlit` | Leakage-free Turkish sentiment & aspect platform achieving **90.20% accuracy / 0.8629 macro F1** on a 100% real-tweet test split (`1,653` held-out tweets), real `.joblib` inference CLI, and **20 pytest tests**. |
| [**ai-geri-donusum-siniflandirma**](https://github.com/Babintech/ai-geri-donusum-siniflandirma) · [Demo](https://youtu.be/Q9PYTR-B6Wk) | `TensorFlow` `Keras` `MobileNetV2` `Streamlit` | 6-class recyclable waste image classifier (~93% accuracy) using transfer learning and fine-tuning under **Babintech**. |

---

## Core Toolkit

- **Languages:** Python, C99, SQL, C# (.NET NativeAOT), Bash
- **ML & Data:** TensorFlow, PyTorch, Scikit-learn, XGBoost, LightGBM, OpenCV, Pandas, DuckDB, SQLite, PostgreSQL
- **Systems & Infra:** GNU/Linux (Fedora, Ubuntu Server), QNX 8.0 RTOS, Docker / Docker Compose, `systemd`, Tailscale, UFW, Uptime Kuma, `ntfy`, GitHub Actions

---

## Currently Building & Deepening

- Strengthening core backend & CS fundamentals (**FastAPI**, REST APIs, databases, networking, daily algorithm practice).
- Operating a hardened **Raspberry Pi 5** homelab with least-privilege automation, self-hosted services, and automated health/thermal monitoring.
- Prototyping an indie narrative game for **Deep Jam 2026**.
