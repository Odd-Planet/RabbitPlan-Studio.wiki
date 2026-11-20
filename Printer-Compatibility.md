<sub><code>◈ ODD PLANET</code> · <code>RABBITPLAN STUDIO</code> · <code>WIKI</code></sub>

# 🖨️ Printer Compatibility

Everything you need to know about which mini thermal printers work with **RabbitPlan Studio** (`V2.0.1`), how the printing engine handles paper width and resolution, and how to connect and test your printer on Windows.

<kbd>ON THIS PAGE</kbd> · [Introduction](#introduction) · [How Compatibility Works](#how-compatibility-works) · [Tested Printer Compatibility](#tested-printer-compatibility) · [Supported Paper Sizes](#supported-paper-sizes) · [Connecting Your Printer](#connecting-your-printer) · [Testing Your Printer](#testing-your-printer) · [Known Limitations](#known-limitations) · [Troubleshooting](#troubleshooting) · [Report Your Printer](#report-your-printer)

---

## <a id="introduction"></a>🐇 Introduction

RabbitPlan Studio is an offline-first Windows desktop application built for designing and printing cards, checklists, notes, images, and PDFs on **58 mm mini thermal printers**.

Because mini thermal printers use different communication protocols (direct Bluetooth Low Energy vs. standard Windows printer drivers), **not every 58 mm printer connects the same way**. RabbitPlan Studio provides:

- **Direct Bluetooth Low Energy (BLE) printing** built specifically for the **LX-D02** (using the Funny Print / Pocket Print MIT protocol core).
- **Windows System Print & PNG Export**, allowing you to send jobs to any thermal printer that has a working Windows driver, or export `203 DPI` PNGs for external print utilities.

> [!NOTE]
> Windows detecting a printer in Bluetooth or Devices settings does **not** automatically mean RabbitPlan Studio can print to it directly over BLE. Direct BLE printing is currently implemented only for the **LX-D02** protocol; other printers require a Windows printer driver.

---

## <a id="how-compatibility-works"></a>⚙️ How Compatibility Works

| Factor | How RabbitPlan Studio Handles It |
| :--- | :--- |
| **Direct BLE Protocol** | Built-in `lx-d02.js` engine communicates over Electron's Web Bluetooth API using `96`-byte raster packets at `density: 6`. |
| **Windows Printer Drivers** | `main.js` lists installed Windows printers (`getPrintersAsync`) and opens the native Windows Print Dialog with `@page` sizing and `margin: 0`. |
| **USB Connectivity** | Supported **only** through a Windows printer driver (via Windows Print Dialog) or by exporting a PNG and printing externally. |
| **Bluetooth Connectivity** | Direct BLE scanning and pairing (`select-bluetooth-device`) is built in for **LX-D02**. Other Bluetooth printers require a virtual COM/Windows printer driver. |
| **Resolution & Print Head** | Fixed **`203 DPI`** (`8 dots/mm`) targeting a **`384`-dot** print head (`~48 mm` printable width). |
| **Image & Text Rendering** | `automaticMonochrome()` converts cards to 1-bit black & white: sharp high-contrast thresholding for text/vectors and Floyd-Steinberg halftoning for photos. |
| **Coloured Thermal Paper** | Optional **Darker for coloured thermal paper** mode darkens photo midtones and strengthens faint text edges (does not change hardware heat). |

---

## <a id="tested-printer-compatibility"></a>🖨️ Tested Printer Compatibility

Compatibility labels used below:
- ✅ **Verified** — Tested in the RabbitPlan Studio codebase and/or automated test suite.
- 🟡 **Partially Tested** — Works via Windows driver or PNG export, but not direct BLE.
- 🧪 **Community Reported** — Reported working by users; not verified by ODD Planet.
- ⚪ **Untested** — No verified test results yet.
- ❌ **Incompatible** — Known not to work.

| Printer Model | Connection | Paper Width | Compatibility | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **LX-D02** | Bluetooth Low Energy (BLE) | 58 mm (`~48 mm` printable / `384 dots`) | ✅ **Verified** | Native in-app BLE support (`lx-d02.js`). Close **Funny Print** on your phone before connecting. |
| **Generic 58 mm Windows Thermal Printers** *(USB / Bluetooth with Windows Driver)* | Windows Print Dialog / PNG Export | 58 mm | ⚪ **Untested** | Requires a working Windows printer driver with `58 mm` (or `48 mm`) custom paper size and `0 mm` margins. |
| **Other Pocket / BLE Printers** *(Phomemo, PeriPage, Niimbot, etc.)* | Proprietary BLE | 57–58 mm | ⚪ **Untested** | Not supported via direct BLE unless they share the exact LX-D02 / Funny Print BLE protocol or provide a Windows driver. |

---

## <a id="supported-paper-sizes"></a>📏 Supported Paper Sizes

RabbitPlan Studio distinguishes between **physical roll width** and **actual printable width**:

- **Physical Roll Width:** Standard **58 mm** thermal paper rolls (including `57–58 mm` rolls).
- **Actual Printable Width:** **`~48 mm`** (**`384 dots`** at `203 DPI`). Most 58 mm mini thermal printers have a `384`-dot thermal head, leaving ~5 mm unprintable margin on each side.
- **Project Canvas Limits in RabbitPlan Studio:**
  - **Width:** `20 mm` to `58 mm` (`160 px` to `464 px` at `203 DPI`). Default is **`48 mm`** (`384 px`).
  - **Height:** `25 mm` to `500 mm` (`200 px` to `3,996 px` at `203 DPI`). Default is **`80 mm`** (`639 px`).
  - **Resize Anytime:** Drag the **`↕ DRAG TO RESIZE LENGTH`** handle at the bottom of the canvas to adjust card height without stretching existing objects.

---

## <a id="connecting-your-printer"></a>🔌 Connecting Your Printer

### Option A: Direct BLE Connection (LX-D02)

1. Turn on your **LX-D02** printer and ensure it has thermal paper loaded.
2. Enable **Bluetooth** on your Windows 10/11 PC.
3. **Close the Funny Print app** on your phone (if it is open, it may hold the BLE connection and block Windows).
4. In RabbitPlan Studio, click **`PRINT`** (top bar) → choose **Current card** or **Entire project** → click **`PREVIEW →`**.
5. Click **`PRINT / LX-D02 →`**. RabbitPlan Studio will scan for nearby BLE devices.
6. Select your **LX-D02** from the device list and confirm any Windows Bluetooth pairing prompt if asked.

![RabbitPlan Print Preview](https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/print-preview.png)
*The `PRINT PREVIEW` modal showing the `384`-dot 1-bit monochrome preview before sending to the LX-D02.*

### Option B: Windows Printer Driver (Other 58 mm Printers)

1. Install the manufacturer's **Windows printer driver** and connect your printer via USB or Bluetooth.
2. In Windows **Printers & scanners**, set the default paper size to `58 mm` (or `48 mm` printable width) with `0 mm` margins.
3. If your printer is not an LX-D02, use **Export PNG** (`EXPORT` button in the Studio) and print the `203 DPI` image using your printer's Windows driver or utility.

---

## <a id="testing-your-printer"></a>🧾 Testing Your Printer

RabbitPlan Studio does not have a separate "Test Print" button; instead, you can run a safe manual print test in under a minute:

1. **Create a small test card:** Open **New Project**, pick any simple template (e.g., `Title` or `Task`), and keep the default `48 × 80 mm` size.
2. **Open Print Preview:** Click **`PRINT`**, leave **Copies** at `1`, and click **`PREVIEW →`**.
3. **Inspect the 1-bit preview:** Check that text is sharp black-on-white and nothing is clipped at the left/right edges (`384` dots).
4. **Send 1 copy:** Click **`PRINT / LX-D02 →`**, select your printer, and watch the status bar (`Authenticating…` → `Sending: %` → `Printer reported job complete`).
5. **Check physical output:** Verify alignment, contrast, and paper feed. If printing on coloured thermal paper and text looks faint, enable **`Darker for coloured thermal paper`** in the print dialog.

---

## <a id="known-limitations"></a>⚠️ Known Limitations

- **Direct BLE is LX-D02 only:** Other BLE mini printers using different proprietary protocols will not authenticate or print via `PRINT / LX-D02 →`.
- **Browser / Dev mode has no BLE:** Direct Bluetooth printing requires the **installed Windows desktop app**; it is not available when running `index.html` in a regular web browser.
- **No automatic paper cutting:** Rolls do not cut automatically between cards or PDF pages. Use the **`SPACE BETWEEN CARDS / MM`** (`0–50 mm`) setting to leave room for manual tearing.
- **Maximum print length:** Single LX-D02 jobs are capped at `30,000 px` height for cards and `12,000 px` height for direct image/PDF prints.
- **Hardware heat is fixed:** The `"Darker for coloured thermal paper"` checkbox adjusts image/text contrast in software; it does not change the printer's physical thermal head temperature.

---

## <a id="troubleshooting"></a>🛠️ Troubleshooting

| Symptom | Likely Cause & Fix |
| :--- | :--- |
| **Printer not found in BLE scan** | Ensure Windows Bluetooth is ON, the printer is powered on, and **Funny Print** is closed on your phone. |
| **Authentication timed out** | Another device (usually a phone) is still connected to the printer. Restart the printer and try again. |
| **`Printer reports no paper`** | Reload the 58 mm thermal roll and close the cover firmly. |
| **`Printer reports overheating`** | Wait a few minutes for the thermal head to cool down before sending another batch. |
| **Faint print on coloured paper** | Check **`Darker for coloured thermal paper`** in the Print modal before clicking `PREVIEW →`. |

For more help, see the [Troubleshooting](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Troubleshooting) page.

---

## <a id="report-your-printer"></a>🤝 Report Your Printer

Have you tested RabbitPlan Studio with another 58 mm thermal printer? Help expand this compatibility list by opening an [Issue](https://github.com/Odd-Planet/RabbitPlan-Studio/issues) or [Discussion](https://github.com/Odd-Planet/RabbitPlan-Studio/discussions) with:

- **Printer brand and exact model**
- **Connection type** (USB / Bluetooth / BLE)
- **Windows version** (e.g., Windows 10 / Windows 11)
- **Driver name** (if using a Windows driver)
- **Paper width** (e.g., 58 mm)
- **Whether printing works** (and any scaling/margin quirks)
- **A sample output photo** (if possible)

---

<p align="center">
  <img src="https://github.com/user-attachments/assets/4d57fd00-21e1-4357-956c-05e9ffa9bc06" width="110" alt="RabbitPlan Studio">
</p>