# DrZeroTrace SysInfo

**Everything inside your PC or laptop — live, in one window.**

DrZeroTrace SysInfo is a system information and hardware monitoring tool for Windows 10 and 11. It shows every component, every sensor and every device, with live values, history graphs, recordings and alerts. One portable `.exe`, no installation.

![CPU page](images/cpu.png)

## Download

**[⬇ Download the latest version](https://github.com/DrZeroTrace/SysInfo-Releases/releases/latest)** — `DrZeroTrace.SysInfo.exe`, Windows 10/11 64-bit

What's new: see the [changelog](CHANGELOG.md).

## Features

| Section | What you get |
|---|---|
| **CPU** | Name, codename, architecture, process node, caches, instruction sets, microcode; live clock and load per thread, temperature and power |
| **Mainboard** | Exact device name, BIOS with age check, chipset, Secure Boot, TPM, virtualization, memory integrity, platform controllers |
| **RAM** | Every slot, module details, dual/quad channel; **timings and XMP/EXPO profiles read directly from the SPD chip** |
| **Graphics** | GPU, VRAM, driver; monitors with resolution, refresh rate, HDR and connection — warns if a monitor runs below its maximum Hz |
| **Sensors** | Every temperature, voltage, power, clock, load and fan sensor, with history, min and max — plus hundreds of Windows counters |
| **Drives** | NVMe/SATA/USB, SMART health, lifetime, temperature, live read/write speed, partitions |
| **USB / Bluetooth** | Every device with icon, real USB link speed, USB-C detection, Bluetooth connection state and battery level |
| **Network** | Adapters, Wi-Fi band and signal, live traffic, router latency, **VPN detection** with tunnel IP and server, public IP on demand |
| **All devices** | Every device in the system with vendor, driver version, driver date and status; search and "problems only" filter |
| **System** | Windows edition and build, uptime, antivirus, firewall, BitLocker, activation, updates, power plan |
| **Battery** | Charge, charge/discharge power, design vs. current capacity, wear and cycle count |
| **Benchmark** | Single- and multi-thread test, stress test with throttling detection, comparison with 41 CPUs |

### More

- **Overlay** — small transparent window with live values, toggle anywhere with `Ctrl + Shift + O`
- **Tray icon** — CPU temperature as a number next to the clock, optional start with Windows
- **Recording** — write all sensors to CSV (opens in Excel), then view the curves with zoom and crosshair
- **Alerts** — CPU, GPU and drive temperature, low battery, thermal throttling
- **Reports** — HTML, text or clipboard, optionally without serial numbers, IP and MAC addresses

## Screenshots

| | |
|---|---|
| ![Sensors](images/sensors.png) | ![Graphics](images/graphics.png) |
| ![Benchmark](images/benchmark.png) | ![Recording chart](images/recording-chart.png) |

![Overlay](images/overlay.png)

## Installation

1. Download `DrZeroTrace.SysInfo.exe` from the [latest release](https://github.com/DrZeroTrace/SysInfo-Releases/releases/latest) and put it in any folder.
2. Double-click it. On the first start Windows SmartScreen may say *"Windows protected your PC"* because the file is new and not code-signed. Click **More info → Run anyway**.
3. Confirm the administrator prompt with **Yes**. Without admin rights the app still runs, but temperatures, voltages, fans, SMART and RAM timings are not available.
4. For CPU temperatures and RAM timings the app needs the signed open-source driver **PawnIO**. If it is missing, open **Sensoren** and click **PawnIO installieren** — the app installs it via winget and restarts.

**Requirements:** Windows 10 or 11, 64-bit. No .NET installation needed. The user interface is in German.

## Notes

- Some laptops do not expose fan speeds or mainboard sensors. No software can show what the hardware does not report.
- Settings, benchmark results and recordings stay on your PC. The app sends no data about your PC anywhere. It only asks GitHub once a day for the latest version (can be turned off in the settings), and looks up the public IP only when you press the button.

## Third-party components

DrZeroTrace SysInfo uses these open-source libraries:

- [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) — Mozilla Public License 2.0
- [BlackSharp.Hardware.Memory](https://www.nuget.org/packages/BlackSharp.Hardware.Memory) (dependency of LibreHardwareMonitor) — Mozilla Public License 2.0
- [PawnIO](https://pawnio.eu) driver — installed separately, under its own license
- .NET runtime — MIT License

---

© 2026 DrZeroTrace
