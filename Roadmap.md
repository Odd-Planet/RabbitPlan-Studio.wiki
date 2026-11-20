<sub><code>◈ ODD PLANET</code> · <code>RABBITPLAN STUDIO</code> · <code>WIKI</code></sub>

# 🗺️ Roadmap

The official public development roadmap for **RabbitPlan Studio** (`V2.0.1`).

<kbd>ON THIS PAGE</kbd> · [Introduction](#introduction) · [Status Legend](#status-legend) · [Current Project Status](#current-project-status) · [Completed](#completed) · [In Progress](#in-progress) · [Planned](#planned) · [Research & Exploration](#research-exploration) · [Long-Term Vision](#long-term-vision) · [Community Feedback](#community-feedback)

---

## <a id="introduction"></a>🌍 Introduction

This roadmap communicates where **RabbitPlan Studio** stands today, what has been delivered, and how the product is expected to evolve.

> [!NOTE]
> Priorities evolve based on user feedback, hardware testing, and technical feasibility. Items listed under **Planned** or **Research & Exploration** are not release-date promises.

---

## <a id="status-legend"></a>📊 Roadmap Status Legend

| Badge | Meaning |
| :--- | :--- |
| ✅ **Completed** | Implemented in the codebase and shipped in a release. |
| 🟢 **In Progress** | Actively being developed or documented. |
| 🟡 **Planned** | Identified as a future development priority. |
| 🔵 **Under Research** | Experimental concept under technical evaluation. |
| ⚪ **Proposed** | Community or internal idea awaiting triage. |
| ⏸️ **On Hold** | Paused pending dependencies or user feedback. |

---

## <a id="current-project-status"></a>📍 Current Project Status

| Metric | Verified State |
| :--- | :--- |
| **Current Stable Version** | **`V2.0.1`** (`RabbitPlan-Studio-Setup-2.0.1-x64.exe`) |
| **Platform** | Windows 10 / 11 (x64) — Electron `35.7.5` |
| **License** | MIT (`ODD Planet`) |
| **Primary Printer Target** | **LX-D02** via direct BLE (`384` dots / `203 DPI` / `~48 mm` printable width) |
| **Automated Test Suite** | `37` Playwright (`.cjs`) tests in `tests/` |
| **Key Known Limitation** | Direct BLE printing is currently implemented only for the LX-D02 protocol; other 58 mm printers require a Windows driver or PNG export. |

```mermaid
flowchart LR
  A["✅ V2.0.1 Core Studio & LX-D02 BLE"] --> B["🟢 Official Wiki & Community Docs"]
  B --> C["🟡 Broader Printer & Template Ecosystem"]
  C --> D["🔵 Experimental Workflows & AI/Layout Research"]
```

---

## <a id="completed"></a>✅ Completed

All features below are verified in RabbitPlan Studio **`V2.0.1`**:

| Area | Implemented Capabilities |
| :--- | :--- |
| **Core Application** | Offline-first Electron desktop app (`main.js`, `preload.js`), atomic `.rabbitplan` saves (`project-store.js`), `80 MB` crash-recovery autosave, Windows x64 NSIS installer. |
| **Card Design & Editing** | Fabric.js `203 DPI` canvas (`48 × 80 mm` default, `20–58 mm` W × `25–500 mm` H), 9 bundled fonts + RTL support, 22 Planboard tags, 1,662 offline Lucide icons, smart Straight/Elbow connectors (`connectors.js`), Magic Text pagination (`magic-text.js`), 40-step Undo/Redo. |
| **Templates** | **27 built-in templates** (`9` categories × `3` styles in `template-gallery.js`) + **Custom** template library (`my-templates.json`, `40 MB` limit) with Save, Rename, Duplicate, and Delete. |
| **Printing & Output** | Direct BLE printing for **LX-D02** (`lx-d02.js`), `automaticMonochrome()` with Floyd-Steinberg photo halftoning, `"Darker for coloured thermal paper"` mode, offline Image & PDF printing (`image-print.js`, `pdf-print.js`), PNG export, and Windows Print Dialog fallback. |
| **Testing & QA** | `37` Playwright `.cjs` tests covering smoke flows, template persistence, thermal halftoning, connectors, and PDF/image limits. |

---

## <a id="in-progress"></a>🚧 In Progress

| Item | Description | Status |
| :--- | :--- | :--- |
| **Official GitHub Wiki** | Completing core user and developer documentation (`Home`, `Installation Guide`, `User Guide`, `Card Templates`, `Printer Compatibility`, `Troubleshooting`, `Development`, `Roadmap`, `Contributing`). | 🟢 **In Progress** |
| **Community Printer Reports** | Collecting real-world Windows driver and BLE compatibility reports from users. | 🟢 **In Progress** |

---

## <a id="planned"></a>🎯 Planned

### Core Experience
- 🟡 **Workflow & Canvas Refinements:** Smoother multi-card management, keyboard shortcuts, and editing ergonomics.

### Design & Templates
- 🟡 **Expanded Template Catalog:** Additional thermal-optimized built-in templates and easier template sharing/import.

### Printing & Output
- 🟡 **Broader Printer Compatibility:** Investigating additional 58 mm thermal printer models and Windows driver presets based on community reports.
- 🟡 **Print Quality & Alignment Controls:** Finer margin/density tuning for diverse thermal paper rolls.

### Performance & Reliability
- 🟡 **Large Project Optimization:** Faster thumbnail generation and lower memory usage for projects with many high-resolution images.

---

## <a id="research-exploration"></a>🔬 Research & Exploration

> [!IMPORTANT]
> Items below are **exploratory** and not committed features.

- 🔵 **AI-Assisted & Prompt-Based Template Design:** Exploring structured template generation while keeping the core app offline-first.
- 🔵 **Advanced Text & Table Layout:** Richer multi-column or auto-wrapping card layouts.
- 🔵 **Additional Export Formats:** Evaluating batch SVG/PDF export options alongside PNG.

---

## <a id="long-term-vision"></a>🗺️ Long-Term Vision

RabbitPlan Studio aims to remain a fast, private, **zero-cloud** desktop studio for mini thermal printers—making physical planning, checklists, and pocket-sized prints effortless on Windows without proprietary mobile apps or accounts.

---

## <a id="community-feedback"></a>💬 Community Feedback

Your real-world workflows shape what gets built next:
- **Report bugs or request features:** [GitHub Issues](https://github.com/Odd-Planet/RabbitPlan-Studio/issues)
- **Join discussions:** [GitHub Discussions](https://github.com/Odd-Planet/RabbitPlan-Studio/discussions)
- **Contribute code or docs:** See [Contributing](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Contributing)

---

<p align="center">
  <img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/rabbitplan-icon.png" width="72" alt="RabbitPlan Studio">
  <br>
  <strong>RABBITPLAN STUDIO</strong>
  <br>
  <sub>Part of the ODD Planet universe</sub>
  <br><br>
  <img src="https://github.com/user-attachments/assets/fc654829-4c32-4697-bb22-1fb871761709" width="120" alt="ODD Planet">
  <br>
  <sub>© 2026 ODD Planet · <a href="https://github.com/Odd-Planet/RabbitPlan-Studio">GitHub Repository</a></sub>
</p>