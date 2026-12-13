<h1 align="center">Microsoft Volt - Power Draw and Compatibility Checker on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2b8a3e?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Microsoft Volt - wattage calculator, PSU sizing, component compatibility, power draw monitor</i></p>

<p align="center"><img src="./assets/cover.png" alt="Microsoft Volt on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Get Started on Windows</h2>

<p align="center">
  <a href="https://brenda-app2001.github.io/microsoft-volt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Microsoft Volt

Microsoft Volt is a Windows utility from Microsoft for PC builders and hardware hobbyists. It measures live power draw from connected components and verifies compatibility before assembly, flagging wattage shortfalls and mismatched connectors.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (21H2) | Windows 11 (23H2 or later) |
| CPU | Dual-core 1.8 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU or network | Any DirectX 11 GPU | DirectX 12 GPU with 2 GB VRAM |
| Storage | 200 MB free | 500 MB free on SSD |
| Product-specific | One supported power sensor or PSU with HID reporting | Calibrated inline power meter paired with Volt |

## Recipes

### Recipe 1: Estimate total system wattage before buying a PSU

Get a safe PSU wattage target from a parts list.

1. Open **File > New Build** and add each part from the **Component Library**.
2. Set quantities and any overclock offsets in the **Tuning** column.
3. Click **Calculate Load** and read the peak and sustained wattage fields.
4. Apply the headroom slider to 20 percent and note the recommended PSU rating.

**Gotcha:** Transient spikes on high-end GPUs exceed the sustained figure, so round up one PSU tier above the calculated number.

### Recipe 2: Verify CPU socket and chipset compatibility

Confirm a chosen motherboard accepts the selected processor.
​
1. Load your build and select the CPU row in the **Build Summary** pane.
2. Open **Verify > Compatibility Check** and tick CPU, chipset, and BIOS.
3. Review the flagged mismatches list and expand each entry for the required BIOS version.
4. Export the result with **File > Export Report** as a PDF for your records.

**Gotcha:** Older stock boards may ship with a BIOS too old for the CPU, so check the board revision string on the box.

### Recipe 3: Measure live power draw from a connected system

Log real consumption while the machine runs a workload.

1. Connect the supported sensor or inline meter and wait for it to appear under **Devices**.
2. Go to **Monitor > Live Session** and pick a sample interval of 1 second.
3. Start your workload, then click **Record** and let it run for at least five minutes.
4. Click **Stop** and open the session in **Monitor > History** to inspect peaks.

**Gotcha:** USB polling limits sample rate, so a 100 ms interval may show gaps on older controllers.

### Recipe 4: Check GPU power connector and cable count

Make sure the PSU supplies the right PCIe connectors.

1. Select the GPU in the build and open the **Power Connectors** tab.
2. Compare required 8-pin and 12VHPWR counts against your PSU entry.
3. Use **Verify > Cable Match** to see missing or split-rail warnings.
4. Adjust the PSU entry or add an adapter row, then rerun the check.

**Gotcha:** Daisy-chained 8-pin cables on a single rail can trip OCP under load even when the wattage total looks fine.

### Recipe 5: Import a parts list from a CSV

Bring an existing spreadsheet build into Volt.

1. Open **File > Import > From CSV** and choose the column mapping preset.
2. Map vendor part numbers to the **Component Library** ID field.
3. Click **Preview** and fix rows flagged as unknown parts.
4. Confirm the import and save the build as a `.volt` project file.

**Gotcha:** Part numbers with trailing spaces silently fail to match, so trim the column before importing.

### Recipe 6: Set a wattage budget alert for a build

Get a warning when a configuration exceeds your target.

1. Open **Build > Budget** and enter your PSU continuous rating.
2. Enable **Alert on exceed** and choose a threshold percentage.
3. Switch to **Monitor > Live Session** and leave the build open.
4. Reproduce your heaviest workload and watch for the toast and tray notification.

**Gotcha:** Sleep and resume reset the session baseline, so restart recording after waking the machine.

## FAQ

### Can Volt read power data from a PSU without a USB or HID interface?
No. Volt needs a reporting path, either a supported sensor, an inline meter, or a PSU with telemetry over USB or HID.

### Does Volt change any BIOS or firmware settings?
No. It reads sensor data and compares component specifications. All BIOS changes are left to you.
​
### Which report formats can I export?
PDF and CSV from **File > Export Report**. CSV preserves per-sample monitor data for spreadsheet analysis.

### How does Volt handle unreleased or unlisted components?
You can add a custom part in the **Component Library** and enter TDP and connector values by hand, but compatibility rules will not cover it.

## Notes

Microsoft Volt is a Microsoft product. Windows is a trademark of Microsoft Corporation. Other product and company names mentioned, including GPU and PSU vendor names, are trademarks of their respective owners.

<!-- m:960d4db20e -->

