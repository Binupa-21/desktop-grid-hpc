# Lab Hardware & Setup Notes

## 2026-12-14 — Bare-Metal Idle Logger & RTX 2060 GPU Setup (`admin-Nitro-N50-600-21`)

### 1. Idle Logger Verification & Background Service
- Tested `tools/idle-logger/idle_logger.py` on bare-metal Ubuntu 24.04 (`python3-evdev`, `python3-psutil`).
- Confirmed hardware interrupt detection via `/dev/input`: `idle_seconds` climbed `4 -> 34` and reset immediately to `0` on physical mouse/keyboard input.
- Deployed `idle_logger.service` via `systemd` (`/usr/local/sbin/idle_logger.py`), enabled on boot.
- Verified post-reboot auto-start and low footprint: **14.1–14.2 MB RAM** (16.0 MB peak), negligible CPU, logging 60s intervals to `/var/log/idle_admin-Nitro-N50-600-21.csv`.
- **Package Maintenance Note:** `sudo apt --fix-broken install` removed pre-existing broken `packettracer` (`8.2.2`, unmet Ubuntu 22.04 dependency `libgl1-mesa-glx`) to unblock `apt`.

### 2. NVIDIA RTX 2060 Driver & Docker GPU Passthrough
- Verified `SecureBoot disabled` via `mokutil`.
- Installed recommended `nvidia-driver-595-open` (Driver `595.112.07`, CUDA `13.2`) for `NVIDIA GeForce RTX 2060` (`6144 MiB` VRAM).
- Installed `nvidia-container-toolkit` (`1.20.2-1`) and configured Docker runtime (`/etc/docker/daemon.json`).
- Verified GPU passthrough inside `nvidia/cuda:12.6.0-base-ubuntu24.04` using `sudo docker run --rm --gpus all ... nvidia-smi`.