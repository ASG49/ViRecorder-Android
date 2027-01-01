# ViRecorder-Android

Android app for manual V-i (voltage/current) test point recording
with calibration support and multi-screen layout.

## Features
- Manual voltage/current test point recording
- **BMS Monitor** screen (formerly "Calibration") for meter offset correction, with
  hardware-accurate battery capacity tracking
- Power and temperature monitoring screen
- CSV export for analysis in BatteryCharts

## Requirements
- Android 5.0 (Lollipop) or later

## Installation
Download the APK from the [Releases](../../releases) page.
Enable "Install from unknown sources" in Android settings before installing.

## Screens
- **Main** — V-i data entry and recording; SOC curve is rescaled into a 5-95% band of the
  right axis with rounded inside tick marks, so a typical small SOC swing is actually visible
  instead of being squashed against a much wider current-axis scale
- **Power/Temp** — power and temperature monitoring
- **BMS Monitor** (formerly "Calibration") — meter calibration adjustments, plus a 4th header
  line showing the signed current-cycle battery capacity (green for charge, red for discharge)
  and a capacity curve overlaid on the V_B axis using the same 5-95% rescale technique

## Recent changes
- **Main chart colors and legend**: one legend entry per curve (no more duplicates running off
  the screen); charge curves/labels use cold colors (greens), discharge ones warm colors
  (orange/red); V_B (azure, as in BMS Monitor) and SOC (purple) keep one color
- **Current and power display**: the current and power readouts show the instantaneous value
  followed by its 30-second running average, e.g. `i -0.357 (-0.321) A` and
  `Pwr -1.35 (-1.25) W`. The averages restart at every charge/discharge direction change and
  appear 30 s after it
- **Time-to-5% regression (BMS Monitor)**: now works only on the current, continuous SOC
  cycle. Taps snap to the lower-left corners of the staircase, at least 5 points are required,
  "Total" is measured from the start of the current cycle, and the remaining time counts down live
- **Automatic BMS recording**: starting a V-i recording now also starts BMS Monitor recording
  (same BMS chart and `BMS_` file). BMS can still be started on its own with the CALIB button as a
  lower-power option; a BMS session you started yourself is not stopped when V-i recording stops
- **Saved-file viewer**: the time axis now matches the live chart (clean tick intervals and
  readable labels such as 3h, 6h, 9h instead of odd evenly spaced values)
- **New launcher icon**: blue background with a battery outline, green-up/red-down staircase
  curve and "V-i" label; shares its look with the BatteryLogger and BatteryCharts apps. The manifest
  now declares the icon (it was previously missing)
- **Accurate capacity calculation**: capacity tracking (both on the Main screen and in BMS
  Monitor) now integrates the phone's hardware fuel-gauge coulomb counter
  (`BATTERY_PROPERTY_CHARGE_COUNTER`) instead of `current x dt`, which could be biased by the
  polling itself keeping the CPU from idling and produced impossible cumulative totals on long
  sessions
- **BMS Monitor redesign**: renamed from "Calibration Mode," tightened layout, new capacity
  header line, capacity curve visualization with rounded inside tick marks and dashed gridlines
- **CSV output filenames** now use a `BMS_` prefix (previously `V_b-SOC_cal_`)
- **Security hardening**: dynamically registered broadcast receivers now explicitly declare
  `RECEIVER_NOT_EXPORTED`; the recording wake lock uses a bounded, periodically-renewed timeout
  instead of an indefinite hold, so a crashed/killed process can't drain the battery holding it
  forever
- **Versioning fix**: version numbers are now checked to avoid decimal-ordering ambiguity (e.g.
  a jump from x.9 rolls over to the next major number rather than becoming x.10, which would
  read as a smaller number than x.9)

## Version
Current release: v15.2

## License
MIT License
