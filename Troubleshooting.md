<sub><code>◈ ODD PLANET</code> · <code>RABBITPLAN STUDIO</code> · <code>WIKI</code></sub>

# 🛠️ Troubleshooting

A practical guide to diagnosing and fixing common issues in **RabbitPlan Studio** (`V2.0.1`) on Windows — without losing your projects or needing developer help.

> [!TIP]
> Press **`Ctrl + F`** in your browser and search for the exact error message you see on screen (for example: `no paper`, `authentication`, `too long`, or `SmartScreen`).

<kbd>ON THIS PAGE</kbd> · [Introduction](#introduction) · [Installation & Startup](#installation-startup) · [Projects & Data](#projects-data) · [Cards & Editing](#cards-editing) · [Printing](#printing) · [Performance](#performance) · [Updates & Versions](#updates-versions) · [Security & Windows](#security-windows) · [Checklist](#checklist) · [Report a Bug](#report-a-bug) · [Related Guides](#related-guides)

---

## <a id="introduction"></a>🐇 Introduction

RabbitPlan Studio runs offline on Windows 10/11 and stores your projects locally on your computer. Most issues fall into one of three categories:
- **Configuration or environment issues** (e.g., Windows Bluetooth held by Funny Print, SmartScreen prompt, or missing Windows printer driver).
- **Known application limits** (e.g., 50-page / 25 MB PDF limit, 500 mm max card height, or LX-D02-only direct BLE).
- **Unexpected bugs** that should be reported on GitHub Issues.

---

## <a id="installation-startup"></a>🚀 Installation & Startup Problems

<details>
<summary><strong>Problem: Windows SmartScreen blocks the installer ("Windows protected your PC")</strong></summary>

- **Symptoms:** Double-clicking `RabbitPlan-Studio-Setup-2.0.1-x64.exe` shows a blue SmartScreen warning.
- **Possible causes:** The installer is not signed with a paid Microsoft Authenticode certificate, which triggers SmartScreen on newly downloaded `.exe` files.
- **Solution:**
  1. Verify you downloaded the installer from the official [GitHub Releases](https://github.com/Odd-Planet/RabbitPlan-Studio/releases/latest) page.
  2. Click