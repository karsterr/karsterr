<a href="https://efecankara.dev/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xeck/0xeck/main/assets/eck-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/0xeck/0xeck/main/assets/eck-banner-light.png" />
    <img src="https://raw.githubusercontent.com/0xeck/0xeck/main/assets/eck-banner-dark.png" alt="[eck] Efe Can Kara · AI/ML & Linux Systems Engineering" width="100%" />
  </picture>
</a>

# Efe Can Kara

**AI/ML & Systems Engineer** · Muğla, Türkiye · Remote or Open to Relocation

[![Portfolio](https://img.shields.io/badge/Portfolio-efecankara.dev-285c70?style=flat-square&labelColor=111111&logo=cloudflare&logoColor=e2d9da)](https://efecankara.dev/)
[![Email](https://img.shields.io/badge/Email-contact%40efecankara.dev-769da0?style=flat-square&labelColor=111111&logo=gmail&logoColor=e2d9da)](mailto:contact@efecankara.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-krefecan-353535?style=flat-square&labelColor=111111&logo=linkedin&logoColor=e2d9da)](https://www.linkedin.com/in/krefecan)
[![GitLab](https://img.shields.io/badge/GitLab-0xeck-353535?style=flat-square&labelColor=111111&logo=gitlab&logoColor=e2d9da)](https://gitlab.com/0xeck)
[![Upwork](https://img.shields.io/badge/Upwork-krefecan-353535?style=flat-square&labelColor=111111&logo=upwork&logoColor=e2d9da)](https://www.upwork.com/freelancers/krefecan)
[![YouTube](https://img.shields.io/badge/YouTube-%40eckdev-353535?style=flat-square&labelColor=111111&logo=youtube&logoColor=e2d9da)](https://www.youtube.com/@eckdev)

I build reproducible machine learning pipelines, data workflows, and self-hosted Linux systems with a focus on measurable validation, observability, and clean engineering.

- **Focus:** Applied ML, Computer Vision, NLP, Python Backend & Data Pipelines, Linux Kernel/Systems & Self-Hosted Infrastructure.
- **Independent Engineering:** Co-founder and AI Engineering at [**Babintech**](https://github.com/Babintech), an independent engineering group.
- **Open Source & Community:** Merged contributor to [**dreamshiftdev/dreamshift**](https://github.com/dreamshiftdev/dreamshift), [**ChrisTitusTech/linutil**](https://github.com/ChrisTitusTech/linutil), [**yusufipk/dikte**](https://github.com/yusufipk/dikte), [**jmeiracorbal/mnemo**](https://github.com/jmeiracorbal/mnemo), and [**metrico/gigapipe**](https://github.com/metrico/gigapipe); Linux `platform-driver-x86` (`acer-wmi`) upstream contributor; reviewer on [**majmichu1/UScreen**](https://github.com/majmichu1/UScreen); volunteer at the **Linux Users Association of Turkey (LKD)**.

---

## Featured Projects

| Project | Stack | Highlights |
|---|---|---|
| [**qnx-aeb-guard**](https://github.com/0xeck/qnx-aeb-guard) · [Demo](https://youtu.be/SujrVpIxgfI) | `C99` `QNX 8.0 RTOS` `Edge AI` `QEMU-KVM` | 4-process QNX 8.0 microkernel automotive AEB safety supervisor (`SCHED_FIFO` 100 Hz Resource Manager, Asymmetric Delay-Aware CBF, Synergistic Reverse-Switching Simplex, pure C99 MLP): **0 collisions across 14/14 live fault-injection trials**, `p50 = 3.98 µs` jitter, `0.50 ms` `SIGKILL` respawn, **8.5x AI utilization** vs Latching Simplex. |
| [**nitro-linux**](https://github.com/0xeck/nitro-linux) · [**nitro-kernel**](https://github.com/0xeck/nitro-kernel) | `C++20` `Qt6` `Linux Kernel` `Fedora 45` | Native C++20/Qt6 KDE hardware control suite & 4-zone RGB WMI driver for Acer Nitro laptops, paired with a reproducible Zen 3 custom Linux kernel RPM pipeline (Secure Boot MOK, `akmod-nvidia`, DKMS, upstream `acer-wmi`). |
| [**job-scout**](https://github.com/0xeck/job-scout) · [Demo](https://youtu.be/M6DZeqNjQFo) | `Python` `Gemini API` `SQLite` `systemd` `RPi 5` | Self-hosted HITL job discovery and semantic scoring pipeline scanning **54+ ATS and remote feeds** (~6,300+ listings per run) with deterministic pre-filters, structured JSON scoring, Google Sheets sync, `ntfy` alerts, and Uptime Kuma heartbeats (**93 pytest tests**). |
| [**aquatrade-mlops**](https://github.com/0xeck/aquatrade-mlops) · [Demo](https://youtu.be/gz_Z0z23Kbw) | `Python` `DuckDB` `LightGBM` `XGBoost` `CI` | Monthly aquaculture trade ETL and leakage-free recursive time-series forecasting across 7 candidate models with split-conformal intervals, portable champion registry, and **78 pytest tests**. |
| [**TriageCalib.jl**](https://github.com/0xeck/TriageCalib.jl) | `Julia` `L-BFGS` `NLP` `Calibration` | Pure-Julia sparse NLP mental-health triage pipeline with L-BFGS solvers, temperature scaling calibration, and MATLAB post-mortem benchmark. |
| [**nuvix**](https://github.com/0xeck/nuvix) · [Demo](https://youtu.be/nBXJKyEL5D4) | `C#` `.NET 10 NativeAOT` `Linux` `SysFS` | Standalone zero-dependency Linux TUI/CLI GPU session manager for NVIDIA Optimus laptops using direct `/sys/bus/pci` inspection, atomic POSIX config replacement, transactional rollback, and **93 xUnit tests**. |
| [**turkish-university-sentiment-analysis**](https://github.com/0xeck/turkish-university-sentiment-analysis) · [Demo](https://youtu.be/tHzWgk9q39I) | `Python` `Scikit-learn` `Dual TF-IDF` `Streamlit` | Leakage-free Turkish sentiment and aspect platform achieving **90.20% accuracy and 0.8629 macro F1** on a 100% real-tweet test split (`1,653` held-out tweets), `.joblib` inference CLI, and **24 pytest tests**. |
| [**ai-geri-donusum-siniflandirma**](https://github.com/Babintech/ai-geri-donusum-siniflandirma) · [Demo](https://youtu.be/Q9PYTR-B6Wk) | `TensorFlow` `Keras` `MobileNetV2` `Streamlit` | 6-class recyclable waste image classifier (~93% accuracy) built on an MD5-deduplicated 2,605-image MIT Kaggle dataset under **Babintech** (**34 pytest tests**). |

---

## Open Source Contributions

| Repository | Contributions | Summary |
|---|---|---|
| [**dreamshiftdev/dreamshift**](https://github.com/dreamshiftdev/dreamshift) | [PR #5937](https://github.com/dreamshiftdev/dreamshift/pull/5937), [PR #5921](https://github.com/dreamshiftdev/dreamshift/pull/5921), [PR #5499](https://github.com/dreamshiftdev/dreamshift/pull/5499) | Merged reliability fixes across Node.js and Go `taskdesk-relay` final-write handling, `proxy-forward` default HTTP/HTTPS port parsing, and git worktree safety; maintainer-credited Linux Wayland testing on `#8551`. |
| [**ChrisTitusTech/linutil**](https://github.com/ChrisTitusTech/linutil) | [PR #1425](https://github.com/ChrisTitusTech/linutil/pull/1425), [PR #1424](https://github.com/ChrisTitusTech/linutil/pull/1424), [PR #1376](https://github.com/ChrisTitusTech/linutil/pull/1376) | Merged POSIX shell fixes for Fedora 45 / DNF5 version detection, `config-manager` syntax, idempotent `configure-dnf.sh` updates, and `tealdeer` on apt distros. |
| [**yusufipk/dikte**](https://github.com/yusufipk/dikte) | [PR #192](https://github.com/yusufipk/dikte/pull/192), [PR #191](https://github.com/yusufipk/dikte/pull/191) | Merged KDE `KGlobalAccel` live D-Bus global shortcut registration and stalled IPv6 to IPv4 fallback for model downloads. |
| [**jmeiracorbal/mnemo**](https://github.com/jmeiracorbal/mnemo) | [PR #140](https://github.com/jmeiracorbal/mnemo/pull/140) | Merged Go MCP request context propagation through controller and SQLite store operations. |
| [**metrico/gigapipe**](https://github.com/metrico/gigapipe) | [PR #1180](https://github.com/metrico/gigapipe/pull/1180) | Merged Go observability fix for upstream ClickHouse/Loki log ingestion pipeline. |
| **Linux Kernel (`platform-driver-x86`)** | `acer-wmi` Series 1 | Upstream ACPI WMI BMOF analysis, `hwmon`/PWM validation, and Acer Nitro AN515-45 patch submission via `b4` + `patatt`. |
| [**majmichu1/UScreen**](https://github.com/majmichu1/UScreen) | [Issue #92](https://github.com/majmichu1/UScreen/issues/92), [PR #83](https://github.com/majmichu1/UScreen/pull/83) | Reported GUI `modprobe` error swallowing fixed upstream and contributed two C `evdi_helper` latency/race review findings adopted by the PR author. |

---

## Core Toolkit

- **Languages:** Python, C99, C++20, C# (.NET 10 NativeAOT), Julia, Go, SQL, Bash, TypeScript
- **ML & Data:** PyTorch, TensorFlow, Scikit-learn, XGBoost, LightGBM, OpenCV, Pandas, DuckDB, SQLite, PostgreSQL
- **Systems & Infra:** GNU/Linux (Fedora, Debian/Ubuntu), QNX 8.0 RTOS, Qt6, Docker/Podman, `systemd`, Tailscale, Ansible, Uptime Kuma, `ntfy`, GitHub Actions

---

## Currently Building & Deepening

- Strengthening core CS, algorithms, and backend fundamentals (FastAPI, REST APIs, databases, networking).
- Shipping reliability fixes and technical reviews to open-source Linux, Go, and developer-tooling projects.
- Operating a hardened **Raspberry Pi 5** homelab (`pibox-iac`) with rootless automation, encrypted 3-2-1 backups (`restic` + `rclone`), and self-hosted monitoring.
