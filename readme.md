# ICheck — Network Quota & Bandwidth Monitor

<<<<<<< HEAD
![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![GUI](https://img.shields.io/badge/Toolkit-GTK%203.0-4A86CF?logo=gtk&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

**ICheck** is a lightweight, dark-themed desktop network quota monitor for Linux built with **Python 3** and **GTK+ 3 (PyGObject)**. Inspired by the clean, tabbed utility layout of `pavucontrol`, it reads kernel network interface statistics directly from `/proc/net/dev` to track real-time bandwidth rates, per-SSID data consumption, and automated 10-minute usage snapshots with minimal CPU and memory overhead.

---

## Key Features

* **Per-SSID Quota Tracking:** Automatically detects the active Wi-Fi SSID and network interface, maintaining separate data consumption profiles and quota limits for every hotspot.
* **Real-Time Bandwidth Telemetry:** Polls `/proc/net/dev` every second to calculate live RX/TX throughput (`KB/s` or `MB/s`) without relying on heavy background daemons.
* **10-Minute Interval Logger:** Tracks data consumed within a rolling 10-minute window (with a live countdown timer) and automatically commits snapshots to a persistent log table.
* **Visual Threshold Alerts:** Dynamic progress bar styling that transitions from normal (Blue) to warning at **80%** (Amber) and critical at **100%** (Red), accompanied by desktop notifications and audio alerts.
* **Crash-Safe Persistence:** Automatically saves cumulative byte counters to `~/.config/icheck_guard/` across reboots, interface changes, and SSID switches.

---

---

## Application Features & Screenshots

Here is a preview of the user interface from each main feature tab in the ICheck application:

### 1. Monitor Tab
Monitors real-time quota consumption, active network download/upload speed, dynamic progress bar, and the 10-minute interval countdown cycle.
![Monitor Tab](preview-monitor.png)

### 2. Configuration Tab
Flexibly configures daily or monthly quota limits using a SpinButton or quick-select preset buttons, and allows selecting the network interface to monitor.
![Configuration Tab](preview-configuration.png)

### 3. Usage Logs (10m) Tab
Presents an automated historical table of 10-minute data consumption intervals along with manual snapshot recording and log clearing features.
![Logs Tab](preview-log.png)

### 4. System Tab
Provides session management controls such as network redetection, emergency quota reset, and safe application exit buttons.
![System Tab](preview-system.png)

### 5. Windows & Tray Integration Preview
Displays how ICheck seamlessly integrates with the desktop environment, featuring real-time quota telemetry right next to the system tray and panel indicators.

![Windows Preview](preview-windows.png)

## System Dependencies & Library Installation

ICheck relies on native Linux system utilities and GTK+ 3 bindings for Python. Before running the application, install the required libraries according to your Linux distribution:
=======
![Platform](https://img.shields.io/badge/Platform-Linux%20Desktop-blue)
![Python](https://img.shields.io/badge/Python-3-3776AB)
![GUI](https://img.shields.io/badge/GUI-GTK%203%20(PyGObject)-4A86CF)
![License](https://img.shields.io/badge/License-MIT-green)

**ICheck** is a lightweight, dark-themed desktop network quota and bandwidth monitor for Linux built with **Python 3** and **GTK+ 3 (PyGObject)**. Inspired by the clean, tabbed utility layout of `pavucontrol`, it reads kernel network interface statistics directly from `/proc/net/dev` to track real-time bandwidth rates, per-SSID data consumption, active socket processes, hourly/daily usage patterns, and automated 10-minute usage snapshots with minimal memory overhead (~35–65 MB RAM).

## Key Features

* **Per-SSID Quota Tracking:** Automatically detects the active network interface and Wi-Fi SSID (via `ip` and `nmcli`), maintaining separate data consumption profiles, limits, logs, and app breakdowns for every hotspot.
* **Real-Time Bandwidth Telemetry:** Polls `/proc/net/dev` every second to calculate live RX/TX throughput (`KB/s` or `MB/s`) and cumulative usage without heavy background daemons.
* **App & Process Quota Breakdown (`App Usage`):** Maps active TCP/UDP sockets using `ss -tunp` and estimates per-process data share alongside live active/idle socket status.
* **Hourly & Daily Usage + Peak Hour Detection:** Records traffic into daily (`YYYY-MM-DD`) and hourly (`00`–`23`) buckets so you can see daily totals and pinpoint the exact hour with the highest data consumption.
* **10-Minute Interval Logger:** Tracks data consumed within a rolling 10-minute cycle (with a live countdown timer) and commits snapshots to a persistent log table, with support for manual snapshots.
* **Tiered Guard & Spike Alerts:** Provides progressive feedback at **50%** (early warning), **80%** (critical warning with Amber progress bar), and **100%** (quota reached with Red progress bar, desktop notification, and audio alert), plus detection for sudden bandwidth spikes (`>= 512 KB/s`).
* **Top-Panel System Tray & Persistence:** Displays live usage and percentage in the top panel via `AyatanaAppIndicator3` / `AppIndicator3` and stores state locally in `~/.config/icheck_guard/`.

## Application Tabs & Tray Integration

1. **Monitor Tab:** Shows the active SSID and network interface, live transfer speed, color-coded quota progress bar, today's usage + peak hour summary, guard status, and the 10-minute interval countdown tracker.
2. **Hourly & Daily Tab:** Summarizes daily consumption and the highest-usage hour slot, followed by a 24-hour intensity breakdown table and daily usage history.
3. **App Usage Tab:** Displays active socket processes detected via `ss -tunp`, estimated data usage per process, percentage share, and current socket status (`Active` / `Idle`).
4. **Configuration Tab:** Allows selecting the target network interface (`wlp2s0`, `wlan0`, `eth0`, USB tether interfaces, etc.) and setting quota limits (in MB) using a `SpinButton` or quick-select presets (`500 MB`, `1 GB`, `2 GB`, `5 GB`).
5. **Usage Logs (10m) Tab:** Presents a historical table of 10-minute consumption intervals (`Time Interval`, `SSID Profile`, `Interval Usage`, `Cumulative`), with manual snapshot triggers and log clearing controls.
6. **System Tab:** Provides controls to refresh network detection, reset the current quota session, hide the window to the background tray, or save state and exit.
7. **System Tray Integration:** Keeps real-time quota usage and percentage visible on the desktop panel with quick actions to show/hide the window, record a snapshot, reset the counter, or quit.

## System Dependencies & Library Installation

ICheck relies on native Linux utilities, `ss` (`iproute2`) for socket process inspection, and GTK+ 3 bindings for Python. Install the required packages for your distribution:
>>>>>>> 1ba4841 (Update readme.md)

### 1. Ubuntu / Debian / Linux Mint
```bash
sudo apt update
<<<<<<< HEAD
sudo apt install python3 python3-gi gir1.2-gtk-3.0 network-manager iproute2 libnotify-bin alsa-utils
```

### 2. Fedora / RHEL
```bash
sudo dnf install python3 python3-gobject gtk3 NetworkManager iproute libnotify alsa-utils
```

### 3. Arch Linux / Manjaro
```bash
sudo pacman -S python python-gobject gtk3 networkmanager iproute2 libnotify alsa-utils
```

> **Optional Font:** For the best visual appearance matching the stylesheet, install the **League Spartan** or **Ubuntu** font family on your system.

### Dependency Breakdown
| Package / Library | Purpose in ICheck |
| :--- | :--- |
| `python3-gi` & `gir1.2-gtk-3.0` | Renders the GTK+ 3 graphical user interface and CSS styling. |
| `network-manager` (`nmcli`) | Detects the currently connected Wi-Fi SSID name. |
| `iproute2` (`ip`) | Automatically identifies the active default network interface. |
| `libnotify-bin` (`notify-send`) | Sends critical desktop notifications when quota reaches 100%. |
| `alsa-utils` (`aplay`) | Plays system audio alerts when quota limits are exceeded. |

---

## Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/icheck-network-monitor.git](https://github.com/YOUR_USERNAME/icheck-network-monitor.git)
   cd icheck-network-monitor
   ```

2. **Grant execution permissions:**
   ```bash
   chmod +x icheck.py
   ```

3. **Run the application:**
   ```bash
   ./icheck.py
   # or
   python3 icheck.py
   ```

---

## Application Structure

* **Monitor Tab:** Displays active SSID, network interface, real-time transfer rate, visual quota progress bar, and the live 10-minute cycle tracker.
* **Configuration Tab:** Allows switching the monitored network interface (`wlp2s0`, `wlan0`, `eth0`, etc.) and configuring custom MB/GB quota limits with quick-select presets.
* **Usage Logs (10m) Tab:** Presents a historical table of 10-minute consumption intervals (`Time Interval`, `SSID Profile`, `Interval Usage`, and `Cumulative Usage`), with support for manual snapshot triggers.
* **System Tab:** Provides session management controls to refresh network detection, reset active quota counters to `0 KB`, or safely save state and exit.

---

## Configuration & Data Storage

All configuration files and historical logs are stored locally in plain text inside `~/.config/icheck_guard/`:

* `iface.txt` — Stores the user-selected network interface.
* `limit_<SSID>.txt` — Stores the configured quota threshold (in MB) for a specific SSID.
* `base_bytes_<SSID>.txt` & `accum_<SSID>.txt` — Tracks session byte offsets and cumulative usage.
* `log10m_<SSID>.txt` — Pipe-delimited (`|`) historical records of 10-minute usage snapshots.

---

## License

This project is open-source and available under the [MIT License](LICENSE).
=======
sudo apt install python3 python3-gi gir1.2-gtk-3.0 gir1.2-ayatanaappindicator3-0.1 network-manager iproute2 libnotify-bin alsa-utils
>>>>>>> 1ba4841 (Update readme.md)
