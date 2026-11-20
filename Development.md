<sub><code>◈ ODD PLANET</code> · <code>RABBITPLAN STUDIO</code> · <code>WIKI</code></sub>

# 💻 Development

Official technical documentation for developers, contributors, and maintainers working on **RabbitPlan Studio** (`V2.0.1`).

<kbd>ON THIS PAGE</kbd> · [Introduction](#introduction) · [Development Environment](#development-environment) · [Getting the Source Code](#getting-the-source-code) · [Running Locally](#running-locally) · [Project Architecture](#project-architecture) · [Repository Structure](#repository-structure) · [Data Management](#data-management) · [Testing](#testing) · [Build & Packaging](#build-packaging) · [Development Workflow](#development-workflow) · [Debugging](#debugging) · [Security](#security) · [Contributing](#contributing) · [Roadmap](#roadmap)

---

## <a id="introduction"></a>🧑‍💻 Introduction

**RabbitPlan Studio** (`studio.kufquf.rabbitplan`) is an offline-first Windows desktop application for designing, organizing, and printing cards, checklists, notes, images, and PDFs on **58 mm mini thermal printers**.

- **Primary Technical Purpose:** Provide a local-first, zero-cloud Fabric.js card studio with direct Bluetooth Low Energy (BLE) printing for the **LX-D02** (`384`-dot / `203 DPI` print head) and native Windows Print Dialog fallback.
- **Audience:** Software engineers, UI/UX contributors, and technical collaborators who want to run the app from source, understand its Electron IPC + Fabric.js architecture, execute the Playwright test suite, or package Windows NSIS installers.

---

## <a id="development-environment"></a>🛠️ Development Environment

| Component | Requirement / Verified Version | Notes |
| :--- | :--- | :--- |
| **Operating System** | **Windows 10 / 11 (x64)** | Required for full Electron desktop runtime, Windows Bluetooth BLE pairing, and NSIS `.exe` packaging. |
| **Node.js & npm** | **Node.js LTS (18+ / 20+)** + `npm` | Used to install dependencies, run `electron .`, and execute `tests/*.cjs`. |
| **Electron** | `35.7.5` | Desktop shell (Chromium + Node.js). |
| **Electron Builder** | `26.0.12` | Packages the Windows x64 NSIS installer (`electron-builder --win nsis --x64`). |
| **Playwright** | `^1.54.2` | Runs the 37 automated `.cjs` browser/canvas/printing tests in `tests/`. |
| **Database** | **None (JSON-based)** | No SQLite, PostgreSQL, or external DB server required. |
| **Hardware (Optional)** | **LX-D02** thermal printer + Windows Bluetooth | Only needed for live physical BLE print testing. |

---

## <a id="getting-the-source-code"></a>📦 Getting the Source Code

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Odd-Planet/RabbitPlan-Studio.git
   cd RabbitPlan-Studio
   ```
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Environment variables / Config:** None required. RabbitPlan Studio has no `.env` file, no API keys, and no external backend services.

---

## <a id="running-locally"></a>🚀 Running the Application Locally

Start the Electron desktop app directly from source:

```bash
npm start
```

### What Happens on Startup
1. `npm start` executes `electron .` (entry point: `main.js`).
2. `main.js` creates a frameless `700×410` splash window (`splash.html`) and a hidden `1500×950` main `BrowserWindow` (`index.html`, `minWidth: 1024`, `minHeight: 700`).
3. Once `ready-to-show`, `did-finish-load`, and a `900 ms` minimum splash timer complete, `main.js` reveals the main window and closes `splash.html`.
4. On load, `app.js` checks `desktop.hasAutosave()` and `desktop.templatesRead()` via IPC.

### Common Startup Failures
- **Missing Electron binary:** If `electron .` fails to launch, remove `node_modules` and run `npm install` again.
- **Port/process conflicts:** RabbitPlan Studio does not bind any local HTTP/TCP ports; if an instance hangs, close lingering `electron.exe` processes in Task Manager.

---

## <a id="project-architecture"></a>🏗️ Project Architecture

RabbitPlan Studio follows Electron's **Main / Preload / Renderer** process isolation model (`contextIsolation: true`, `nodeIntegration: false`):

```mermaid
flowchart LR
  subgraph Main["Main Process (main.js)"]
    WIN["BrowserWindow + Splash"]
    IPC["IPC Handlers (open, save, png, print, templates)"]
    STORE["project-store.js (atomicSave)"]
    BLE["select-bluetooth-device & pairing"]
    WPRINT["webContents.print (Windows Print Dialog)"]
  end

  subgraph Preload["Preload Bridge (preload.js)"]
    BRIDGE["contextBridge: window.desktop"]
  end

  subgraph Renderer["Renderer Process (index.html)"]
    UI["app.js + style.css + editor-fixes.js"]
    CANVAS["Fabric.js Canvas (fabric.min.js)"]
    TPL["template-gallery.js (27 built-ins + Custom)"]
    TOOLS["connectors.js + magic-text.js + studio-assets.js"]
    PRINT["lx-d02.js + image-print.js + pdf-print.js"]
    VENDOR["vendor/funnyprint.js + vendor/pdfjs"]
  end

  Renderer <--> BRIDGE <--> Main
  PRINT --> VENDOR
  IPC --> STORE
```

### Key Architectural Responsibilities
- **Main Process (`main.js`):** Manages window lifecycle, unsaved-changes close guard (`project-dirty`), native Open/Save/PNG dialogs, atomic file writes (`project-store.js`), Windows printer enumeration (`getPrintersAsync`), native print dialog (`silent: false`, `margins: { marginType: 'none' }`), and Web Bluetooth device selection/pairing.
- **Preload (`preload.js`):** Exposes a strict `window.desktop` API (`open`, `save`, `png`, `printers`, `print`, `autosave`, `hasAutosave`, `recover`, `templatesRead`, `templatesWrite`, `bluetoothSelect`, `onBluetoothDevices`, `onBluetoothPair`, `bluetoothPairResponse`, `iconSearch`, `iconGet`).
- **Renderer (`app.js` + modules):**
  - **Canvas:** `fabric.min.js` at `203 DPI` (`8 dots/mm`). Default `48 × 80 mm` = `384 × 639 px`.
  - **Printing Engine (`lx-d02.js`):** Converts any canvas, image, or PDF page to a `384`-dot 1-bit monochrome raster (`automaticMonochrome()` with Floyd-Steinberg dithering for photos) and streams `96`-byte packets over BLE via `vendor/funnyprint.js` (`density: 6`).

---

## <a id="repository-structure"></a>📂 Repository Structure

```text
RabbitPlan-Studio/
├── main.js                # Electron main process, IPC, BLE chooser, Windows print
├── preload.js             # Secure contextBridge (window.desktop)
├── index.html             # Main Studio HTML shell & modal containers
├── splash.html            # Frameless startup splash screen
├── style.css              # Dark Studio UI styling
├── app.js                 # Core Fabric.js editor, project state, undo/redo, print modal
├── template-gallery.js    # 27 built-in templates (TEMPLATE_CATALOG) + Custom gallery
├── connectors.js          # Smart Straight/Elbow arrow connectors (updateConnectors)
├── editor-fixes.js        # Project-wide paper length drag-resize (25–500 mm)
├── magic-text.js          # Automatic text pagination into Sections/Poster cards
├── studio-assets.js       # 9 bundled fonts, 22 Planboard tags, 20 seed Lucide icons
├── icon-service.js        # Offline lucide-icons.json + online Iconify search
├── lx-d02.js              # 384-dot 1-bit monochrome engine + BLE printLXDevice()
├── image-print.js         # Direct offline image-to-LX-D02 workflow
├── pdf-print.js           # Local PDF.js rendering + readable text enlargement
├── project-store.js       # Atomic file writes (.tmp -> rename)
├── package.json           # Dependencies, scripts, and electron-builder NSIS config
├── vendor/
│   ├── funnyprint.js      # Pocket Print (MIT) BLE protocol core
│   └── pdfjs/             # Local PDF.js worker, cmaps, and standard_fonts
├── fonts/                 # 9 bundled TTF/OTF fonts (Vazirmatn, DejaVu, Fredoka, etc.)
└── tests/                 # 37 Playwright (.cjs) automated tests
```

---

## <a id="data-management"></a>🗄️ Data Management

RabbitPlan Studio **does not use SQLite or any SQL/NoSQL database**. All user and application data is stored as **local JSON files** with atomic writes (`project-store.js` writes to `<file>.tmp` and renames):

1. **Project Files (`.rabbitplan`):**
   - **Format:** JSON (`version: 1`, `name`, `width`, `height`, `cards[]` with `name`, `data` Fabric.js JSON, `thumb` PNG data URL).
   - **Location:** User-chosen path via native Save dialog.
2. **Autosave Recovery:**
   - **Location:** `%APPDATA%\rabbitplan-studio\rabbitplan-autosave.json`
   - **Limit:** `80 MB` max (`main.js`). Validated with `JSON.parse()` before atomic write.
3. **Custom Templates Library:**
   - **Location:** `%APPDATA%\rabbitplan-studio\my-templates.json`
   - **Limit:** `40 MB` max (`main.js`). Stores an array of `{ id, name, width, height, data, thumb }`.

> [!WARNING]
> **Never edit or delete `%APPDATA%\rabbitplan-studio\` during development** without backing it up first. Use separate test `.rabbitplan` files in a temporary folder when testing save/open flows.

---

## <a id="testing"></a>🧪 Testing

The `tests/` directory contains **37** standalone **Playwright** (`.cjs`) test scripts that launch Chromium against `file://index.html` with mocked `window.desktop` IPC bridges.

### Running Tests
```bash
node tests/smoke.cjs
node tests/template-gallery.cjs
node tests/template-persistence.cjs
node tests/thermal-quality.cjs
node tests/portrait-print.cjs
```

- **What is covered:** Project create/save/open roundtrips, 27 built-in + custom template persistence, `384`-dot monochrome/halftone rasterization, PDF/image limits, smart connectors, and paper resizing.
- **Linting / TypeScript:** There is no TypeScript compiler, ESLint, or Prettier configured in `package.json`.

---

## <a id="build-packaging"></a>📦 Build & Packaging

RabbitPlan Studio uses `electron-builder` (`26.0.12`) to produce a Windows x64 NSIS installer:

```bash
npm run build:win
```

- **Underlying command:** `electron-builder --win nsis --x64`
- **Output directory:** `release/`
- **Output artifact:** `release/RabbitPlan-Studio-Setup-2.0.1-x64.exe`
- **Key `package.json` `build` settings:**
  - `appId`: `studio.kufquf.rabbitplan`
  - `nsis.oneClick`: `false` (allows custom install directory)
  - `nsis.deleteAppDataOnUninstall`: `false` (preserves `%APPDATA%\rabbitplan-studio\` user data)
  - `version`: Controlled by `"version"` in `package.json` (`2.0.1`).

---

## <a id="development-workflow"></a>🔄 Development Workflow

```mermaid
flowchart LR
  A["git pull origin main"] --> B["git checkout -b fix/my-change"]
  B --> C["Edit source files"]
  C --> D["Run node tests/*.cjs"]
  D --> E["Test live with npm start"]
  E --> F["Review git diff & open PR"]
```

1. Sync `main` and create a focused branch.
2. Keep changes minimal and avoid adding unnecessary npm dependencies.
3. Run relevant `tests/*.cjs` scripts and verify the UI manually via `npm start`.
4. Review `git diff` and submit a Pull Request.

---

## <a id="debugging"></a>🐛 Debugging

- **Renderer Process (UI, Fabric.js, `lx-d02.js`):** Press **`Ctrl + Shift + I`** inside the running Electron window to open Chrome DevTools (Console, Elements, Network, Memory).
- **Main Process (`main.js`, IPC, Bluetooth):** Launch with `npm start` from a terminal; `console.log` and uncaught main-process errors print directly to stdout/stderr.
- **User-Facing Issues:** See **[Troubleshooting](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Troubleshooting)**.

---

## <a id="security"></a>🔐 Security

- **Electron Isolation:** Never disable `contextIsolation: true` or enable `nodeIntegration: true` in `main.js`. Keep all Node/FS access behind `preload.js` IPC handlers.
- **Offline-First:** Do not introduce telemetry, analytics, or external cloud dependencies.
- **User Data:** Never commit `%APPDATA%\rabbitplan-studio\` files, personal `.rabbitplan` projects, or logs containing private user content.

---

## <a id="contributing"></a>🤝 Contributing

- **Bug Reports & Feature Requests:** Open an issue on **[GitHub Issues](https://github.com/Odd-Planet/RabbitPlan-Studio/issues)**.
- **Pull Requests:** Keep PRs focused, include steps to test, and verify all relevant `tests/*.cjs` pass.
- See the **[Contributing](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Contributing)** Wiki page for full guidelines.

---

## <a id="roadmap"></a>🗺️ Development Roadmap

Active priorities and planned improvements are tracked on the **[Roadmap](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Roadmap)** Wiki page and **[GitHub Issues](https://github.com/Odd-Planet/RabbitPlan-Studio/issues)**.

---

## 📚 Related Documentation

- [🚀 Installation Guide](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Installation-Guide%F0%9F%9A%80)
- [📖 User Guide](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/User-Guide%F0%9F%93%96)
- [🖨️ Printer Compatibility](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Printer-Compatibility)
- [🛠️ Troubleshooting](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Troubleshooting)

---

---

<p align="center">
  <img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/rabbitplan-icon.png" width="72" alt="RabbitPlan Studio">
  <br>
  <strong>RABBITPLAN STUDIO</strong>
  <br>
  <sub>Part of the ODD Planet universe</sub>
  <br><br>
  <img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/oddplanet-logo.png" width="120" alt="ODD Planet">
  <br>
  <sub>© 2026 ODD Planet · <a href="https://github.com/Odd-Planet/RabbitPlan-Studio">GitHub Repository</a></sub>
</p>