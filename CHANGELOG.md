# Changelog

All notable changes to **DrZeroTrace SysInfo**.

## 1.8.1 — 2026-12-15
**Fixes**
- Start with Windows now always launches the version you started last. Previously it kept pointing to the version it was set up with.

## 1.8.0 — 2026-12-15
**Update check**
- The app checks once a day whether a newer version is available here on GitHub
- If so, a notice appears; click it to open the download page
- Settings: turn the check off or check now; shows the installed version
- Only the request to GitHub is sent, no data about your PC

## 1.7.0 — 2026-12-14
**Recording charts**
- New chart window for sensor recordings: open any recording and see it as time curves
- One panel per unit (temperature, power, load, clock) with its own scale
- Mouse wheel zooms, drag pans, double-click shows the full range
- Crosshair with a value box for every selected sensor at that moment
- Up to 7 sensors at once, each keeps its colour while selected
- Save the chart as PNG
- Open it from the Sensors page or the tray icon menu

**Improvements**
- Sensors now update reliably once per second (Windows readings moved to their own background thread). Tiles, overlay and tray icon react faster.

## 1.6.0 — 2026-12-14
**Tray icon and autostart**
- Tray icon shows the live CPU temperature as a number (white, amber from 75 °C, red from 88 °C)
- Tooltip with CPU temperature, load, power and battery
- Right-click menu: open, overlay, recording, chart, screenshot, exit
- Closing the window keeps the app running in the tray (can be turned off)
- Start with Windows: via Task Scheduler with admin rights (full sensors without a UAC prompt) or via the regular autostart

**Fixes**
- File properties now show "©" and umlauts correctly

## 1.5.0 — 2026-12-14
**Recording and alerts**
- Record all sensors to a CSV file (opens directly in Excel), with a summary of minimum, average and maximum
- Alerts for CPU, GPU and drive temperature, low battery and thermal throttling
- Own notification window that never steals focus; adjustable limits and sound
- Alerts only fire after 3 readings in a row and at most every 5 minutes

## 1.4.0 — 2026-12-14
**Every sensor, every device**
- Many new sensors from Windows itself, also without admin rights: CPU time shares, sleep states, interrupts, memory breakdown, thermal zones, per-disk activity, firmware battery data
- Network adapters as sensors with throughput and totals
- New page **All devices**: every device in the PC grouped by class, with vendor, driver version, driver date and status
- Search and a "problems only" filter

## 1.3.0 — 2026-12-14
**Benchmark comparison and mainboard details**
- Your benchmark result compared with 41 known desktop and laptop CPUs
- Rating such as "on par with …" and percentage of the reference value for your CPU
- Mainboard page: exact device name, product number, serial numbers, EC firmware, platform controllers and built-in components
- Device name in the title bar
- Single-thread test now always runs on the fast performance cores

## 1.2.0 — 2026-12-14
**Overlay**
- Small transparent overlay with CPU, GPU, RAM and battery values
- Toggle anywhere with **Ctrl + Shift + O**
- Click-through, no focus, configurable corner, opacity and font size
- The app now runs only once; a second start brings the open window to the front

## 1.1.0 — 2026-12-14
**RAM timings**
- Timings (CL-tRCD-tRP-tRAS and more) read directly from the module's SPD chip
- JEDEC table for every supported speed
- XMP and EXPO profiles, SPD details (manufacturer, date, voltages, checksum)

**Fixes**
- RAM and SSD temperature no longer show the sensor's limit value

## 1.0.0 — 2026-12-14
**First release**
- 11 sections: CPU, Mainboard, RAM, Graphics, Sensors, Drives, USB / Bluetooth, Network with VPN detection, System, Battery, Benchmark
- Live clock, load per thread, temperatures, power, fans and voltages
- Monitors with refresh rate, HDR and connection; SSD health via SMART
- USB devices with real link speed; Bluetooth devices with battery level
- System report as HTML, text or clipboard, optionally anonymised
- Single portable `.exe`, no installation and no .NET runtime required
