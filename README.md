<a href="https://efecankara.dev/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/karsterr/karsterr/main/assets/eck-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/karsterr/karsterr/main/assets/eck-banner-light.png" />
    <img src="https://raw.githubusercontent.com/karsterr/karsterr/main/assets/eck-banner-dark.png" alt="[eck] Efe Can Kara · AI/ML & Linux Systems Engineering" width="100%" />
  </picture>
</a>

# Efe Can Kara

**AI/ML & Systems Engineer** · Muğla, Türkiye · Remote or Open to Relocation

[![Portfolio](https://img.shields.io/badge/Portfolio-efecankara.dev-285c70?style=flat-square&labelColor=111111&logo=cloudflare&logoColor=e2d9da)](https://efecankara.dev/)
[![Email](https://img.shields.io/badge/Email-contact%40efecankara.dev-769da0?style=flat-square&labelColor=111111&logo=gmail&logoColor=e2d9da)](mailto:contact@efecankara.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-krefecan-353535?style=flat-square&labelColor=111111&logo=linkedin&logoColor=e2d9da)](https://www.linkedin.com/in/krefecan)
[![Upwork](https://img.shields.io/badge/Upwork-krefecan-353535?style=flat-square&labelColor=111111&logo=upwork&logoColor=e2d9da)](https://www.upwork.com/freelancers/krefecan)
[![YouTube](https://img.shields.io/badge/YouTube-%40eckdev-353535?style=flat-square&labelColor=111111&logo=youtube&logoColor=e2d9da)](https://www.youtube.com/@eckdev)

I build practical machine learning pipelines, data workflows, and self-hosted Linux systems with a focus on reproducibility, observability, and clean engineering.

- **Focus:** Applied ML, Computer Vision, NLP, Python Backend & Data Pipelines, Linux Systems & Self-Hosted Infrastructure.
- **Independent Engineering:** Co-founder and AI Engineering at [**Babintech**](https://github.com/Babintech), an independent engineering group.
- **Open Source & Community:** Merged contributor to [**dreamshiftdev/dreamshift**](https://github.com/dreamshiftdev/dreamshift) and [**ChrisTitusTech/linutil**](https://github.com/ChrisTitusTech/linutil), upstream bug reporter and code reviewer on [**majmichu1/UScreen**](https://github.com/majmichu1/UScreen), and volunteer at the **Linux Users Association of Turkey, LKD**.

---

## Featured Projects

| Project | Stack | Highlights |
|---|---|---|
| [**qnx-aeb-guard**](https://github.com/karsterr/qnx-aeb-guard) · [Demo](https://youtu.be/SujrVpIxgfI) | `C99` `QNX 8.0 RTOS` `Edge AI` `QEMU-KVM` | 4-process QNX 8.0 microkernel automotive AEB safety supervisor with `SCHED_FIFO` prio 40 100 Hz Resource Manager, Asymmetric Delay-Aware CBF, Synergistic Reverse-Switching Simplex, and C99 MLP: **0 collisions across 14/14 live fault-injection trials**, `p50 = 3.98 µs` jitter under CPU stress, `0.5-0.6 ms` `SIGKILL` respawn, **8.5x higher AI utilization** vs Latching Simplex. |
| [**job-scout**](https://github.com/karsterr/job-scout) · [Demo](https://youtu.be/M6DZeqNjQFo) | `Python` `Gemini API` `SQLite` `systemd` `RPi 5` | Self-hosted HITL job discovery and semantic scoring pipeline scanning **54+ ATS and remote feeds** at 6,300+ listings per run with structured JSON scoring, live Google Sheets sync, `ntfy` push alerts, and Uptime Kuma heartbeats. |
| [**aquatrade-mlops**](https://github.com/karsterr/aquatrade-mlops) · [Demo](https://youtu.be/gz_Z0z23Kbw) | `Python` `DuckDB` `Scikit-learn` `pytest` `CI` | Monthly aquaculture trade ETL and leakage-free recursive time-series forecasting across 7 models, explicit `skipped_incomplete` data-readiness reporting, portable model registry, and **66 pytest tests**. |
| [**nuvix**](https://github.com/karsterr/nuvix) · [Demo](https://youtu.be/nBXJKyEL5D4) | `C# 12` `.NET NativeAOT` `Linux` `SysFS` | Zero-dependency Linux TUI/CLI GPU session manager for NVIDIA Optimus laptops using direct kernel `sysfs` inspection and atomic configuration writes. |
| [**turkish-university-sentiment-analysis**](https://github.com/karsterr/turkish-university-sentiment-analysis) · [Demo](https://youtu.be/tHzWgk9q39I) | `Python` `Scikit-learn` `Dual TF-IDF` `DuckDB` `Streamlit` | Leakage-free Turkish sentiment and aspect platform achieving **90.20% accuracy and 0.8629 macro F1** on a 100% real-tweet test split of `1,653` held-out tweets, real `.joblib` inference CLI, and **20 pytest tests**. |
| [**ai-geri-donusum-siniflandirma**](https://github.com/Babintech/ai-geri-donusum-siniflandirma) · [Demo](https://youtu.be/Q9PYTR-B6Wk) | `TensorFlow` `Keras` `MobileNetV2` `Streamlit` | 6-class recyclable waste image classifier at roughly 93% accuracy using transfer learning and fine-tuning under **Babintech**. |

---

## Open Source Contributions

| Repository | Contributions | Summary |
|---|---|---|
| [**dreamshiftdev/dreamshift**](https://github.com/dreamshiftdev/dreamshift) | [PR #5937](https://github.com/dreamshiftdev/dreamshift/pull/5937), [PR #5921](https://github.com/dreamshiftdev/dreamshift/pull/5921), [PR #5499](https://github.com/dreamshiftdev/dreamshift/pull/5499) | Merged reliability fixes covering Node.js and Go `taskdesk-relay` final-write abort and takeover handling, `proxy-forward` default HTTP/HTTPS port parsing, and `leftovers` git worktree safety when orphan processes remain alive. |
| [**ChrisTitusTech/linutil**](https://github.com/ChrisTitusTech/linutil) | [PR #1425](https://github.com/ChrisTitusTech/linutil/pull/1425), [PR #1424](https://github.com/ChrisTitusTech/linutil/pull/1424), [PR #1376](https://github.com/ChrisTitusTech/linutil/pull/1376) | Merged POSIX shell fixes for Fedora DNF5 version detection and `config-manager` syntax, idempotent `configure-dnf.sh` updates, and `tealdeer` on apt-based distros. |
| [**majmichu1/UScreen**](https://github.com/majmichu1/UScreen) | [Issue #92](https://github.com/majmichu1/UScreen/issues/92), [PR #83](https://github.com/majmichu1/UScreen/pull/83) | Reported GUI `modprobe` error swallowing fixed upstream in release, and provided a C review on `evdi_helper` cursor latency skew and shutdown race adopted by the PR author. |

---

## Core Toolkit

- **Languages:** Python, C99, SQL, C# .NET NativeAOT, Bash, TypeScript, Go
- **ML & Data:** TensorFlow, PyTorch, Scikit-learn, XGBoost, LightGBM, OpenCV, Pandas, DuckDB, SQLite, PostgreSQL
- **Systems & Infra:** GNU/Linux on Fedora and Ubuntu Server, QNX 8.0 RTOS, Docker, Docker Compose, `systemd`, Tailscale, UFW, Uptime Kuma, `ntfy`, GitHub Actions

---

## Currently Building & Deepening

- Strengthening core backend and CS fundamentals across **FastAPI**, REST APIs, databases, networking, and algorithm practice.
- Contributing reliability fixes and technical reviews to open-source Linux and developer-tooling repositories.
- Operating a hardened **Raspberry Pi 5** homelab with least-privilege automation, self-hosted services, and automated health and thermal monitoring.
