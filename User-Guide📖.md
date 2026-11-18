<sub><code>◈ ODD PLANET</code> · <code>RABBITPLAN STUDIO</code> · <code>WIKI</code></sub>

# 📖 User Guide

Welcome to **RabbitPlan Studio** — an offline-first Windows studio for designing, organizing, and printing planning cards, notes, PDFs, and images on **58 mm mini thermal printers**. This guide walks through every workspace feature from creating your first project to printing on thermal paper.

> [!NOTE]
> Haven't installed the app yet? Start with the **[Installation Guide](Installation-Guide)** first.

<p>
  <kbd>ON THIS PAGE</kbd>&nbsp;
  <a href="#getting-started"><strong>Getting Started</strong></a> ·
  <a href="#interface"><strong>Interface</strong></a> ·
  <a href="#projects">Projects</a> ·
  <a href="#templates">Templates</a> ·
  <a href="#cards">Cards</a> ·
  <a href="#editing"><strong>Editing</strong></a> ·
  <a href="#customization">Assets &amp; Icons</a> ·
  <a href="#magic-text">Magic Text</a> ·
  <a href="#pdf-and-images">PDF &amp; Images</a> ·
  <a href="#printing"><strong>Printing</strong></a> ·
  <a href="#saving">Saving</a> ·
  <a href="#tips">Shortcuts &amp; Tips</a>
</p>

---

## <a id="getting-started"></a>🐇 Getting Started

You can go from a blank workspace to a printed card in six steps:

1. **Launch RabbitPlan Studio** — The app opens directly to the **Home** screen (no account or internet connection required).
2. **Create a project** — Click **`＋ CREATE PROJECT`**, enter a project name, confirm your card width and height (default **`48 × 80 mm`**), select a starter template, and click **`CREATE PROJECT →`**.
3. **Edit your card** — Click any object on the canvas to adjust its text, font, size, alignment, position, or styling in the **Context Properties Bar**, or add new elements from the left **Tools** rail.
4. **Enhance or expand** — Use the right-hand panels to drop in **Planboard Tags**, browse or import **Icons**, manage **Layers**, or turn long notes into multi-card sets with **Magic Text**.
5. **Save locally** — Click **`SAVE`** (or press <kbd>Ctrl</kbd> + <kbd>S</kbd>) to save your work as a local `.rabbitplan` project file.
6. **Preview and print** — Click **`↗ PRINT`** to inspect the 384-dot monochrome thermal preview and print over Bluetooth, or click **`↓ PNG`** to export the current card as a PNG image.

> [!TIP]
> Need a quick print without starting a project? Use **`📄 PRINT PDF`** or **`▧ PRINT IMAGE`** directly from the Home screen.

---

## <a id="interface"></a>🏠 Understanding the Interface

**RabbitPlan Studio** is organized around a persistent top header and two main views: the **Home** screen and the **Studio** editor.

### Home Screen & Global Header

<p align="center">
  <img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/dashboard.png" alt="RabbitPlan Studio Home Screen and Project Dashboard" width="100%" /><br />
  <sub><em>Home screen with quick actions, global header controls, auto-save recovery, and recent local projects.</em></sub>
</p>

| Control | Location | What It Does |
| :--- | :--- | :--- |
| **`＋ CREATE PROJECT`** | Home | Opens the **New Project** dialog and Template Gallery |
| **`↗ OPEN PROJECT`** / **`OPEN PROJECT`** | Home & Header | Opens an existing `.rabbitplan` file from your computer |
| **`SAVE`** | Header | Saves the active project (<kbd>Ctrl</kbd> + <kbd>S</kbd>) |
| **`📄 PRINT PDF`** / **`📄 IMPORT PDF / PRINT`** | Home & Header | Opens a local PDF to print directly, or add pages as cards when a project is open |
| **`▧ PRINT IMAGE`** | Home | Opens a local `PNG`, `JPEG`, `WebP`, or `BMP` image for direct thermal printing |
| **`↺ RECOVER AUTO-SAVE`** | Home | Appears automatically when a local auto-save snapshot is available to restore |
| **`↗ PRINT`** | Header | Opens **Print Studio** for the currently open project |
| **`RECENT PROJECTS`** | Home | Displays up to **8** recently saved or opened local projects for one-click access |

### Studio Editor

<p align="center">
  <img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/card-editor.png" alt="RabbitPlan Studio Card Editor Workspace" width="100%" /><br />
  <sub><em>Studio workspace showing the Project Bar, left Tools rail, central Design Area, bottom Project Cards strip, and right Inspector panels.</em></sub>
</p>

The Studio workspace is divided into five functional areas:

1. **Project Bar *(top)*** — Return to the Home screen (`← HOME`), view the active project name, add cards (`＋ NEW CARD`), save reusable templates (`✳ SAVE TEMPLATE`), save a copy (`SAVE AS`), export a card image (`↓ PNG`), or number all cards (`# PAGE NUMBERS`).
2. **Tools Rail *(left)*** — Eight canvas tools for selecting objects and adding text, images, shapes, frames, step badges, arrows/connectors, and date/time stamps.
3. **Context Properties Bar *(above canvas)*** — Displays live editing controls tailored to whichever object is currently selected on the card.
4. **Design Area & Project Cards Strip *(center & bottom)*** — Your live card canvas rendered at `203 DPI` with its millimeter size badge, the **`↕ DRAG TO RESIZE LENGTH`** handle beneath the card, and the horizontal **`PROJECT CARDS`** thumbnail strip with **`DELETE CARD`**.
5. **Inspector Panels *(right)*** — Four tabbed panels: **`ASSETS`**, **`ICONS`**, **`LAYERS`**, and **`MAGIC TEXT`**.

---

## <a id="projects"></a>📁 Creating and Configuring Projects

Every project groups one or more editable cards that share a consistent width and height.

### Create a New Project

1. Click **`＋ CREATE PROJECT`** on the Home screen.
2. Enter a **`PROJECT NAME`** *(defaults to `My project`)*.
3. Set **`WIDTH / MM`** and **`HEIGHT / MM`** for your cards:

| Setting | Allowed Range | Default | Notes |
| :--- | :--- | :--- | :--- |
| **`WIDTH / MM`** | `20` – `58 mm` | `48 mm` | Matches the approximate `48 mm` printable width on a `58 mm` thermal roll |
| **`HEIGHT / MM`** | `25` – `500 mm` | `80 mm` | Controls the vertical length of each card along the paper roll |

4. Browse the Template Gallery, click a layout to inspect it under **`SELECTED / LARGE PREVIEW`**, and click **`CREATE PROJECT →`**.

### Resize Card Length Anytime

To adjust card height after creating a project, drag the **`↕ DRAG TO RESIZE LENGTH`** bar directly below the card canvas up or down (`25`–`500 mm`), then release to apply.

> [!NOTE]
> Resizing length updates **every card** in the active project. If you make cards shorter, RabbitPlan Studio asks for confirmation—objects outside the new height are clipped visually rather than deleted, so you can lengthen the card again if needed.

---

## <a id="templates"></a>🧩 Using and Saving Templates

The **Template Gallery** opens whenever you click **`＋ CREATE PROJECT`** or **`＋ NEW CARD`**. All templates run locally and produce fully editable canvas objects.

<p align="center">
  <img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/Card-List.png" alt="RabbitPlan Studio New Project and Template Gallery" width="100%" /><br />
  <sub><em>Template Gallery with category filters, 27 built-in layouts across three visual styles, and live side preview.</em></sub>
</p>

### Built-In Templates

RabbitPlan Studio includes **27 built-in templates** spanning **9 categories** — `Title`, `Goal`, `Milestone`, `Task`, `Note`, `Phase`, `Status`, `Directory`, and `General` — each available in three visual styles:

| Style | Layout Character |
| :--- | :--- |
| **Street Poster** | Bold headline, dark header band, heavy border, and strong dividing rules |
| **Clean Grid** | Structured layout with a bordered content box for quick scanning |
| **Field Notes** | Open layout with ruled horizontal lines and extra room to write |

Specialized categories also include ready-made planning elements—such as checkboxes in `Task`, stage badges in `Milestone` and `Phase`, numbered rows in `Directory`, a status line in `Status`, and a target marker in `Goal`—along with a matching vector icon.

### Personal Templates (`Custom`)

You can turn any card you design into a reusable personal template:

1. Open the card you want to reuse in the Studio editor.
2. Click **`✳ SAVE TEMPLATE`** in the Project Bar.
3. Enter a template name *(up to 80 characters)* and confirm. If a personal template with the same name already exists, you will be asked whether to replace it.

Your saved layouts appear under the **`Custom`** tab in the Template Gallery, where you can select them for new cards or projects, or use **`RENAME`**, **`DUPLICATE`**, and **`DELETE`** to manage your library. When inserted into a project with different dimensions, personal templates automatically scale to fit.

For more details on layout types and design ideas, see **[Card Templates](Card-Templates)**.

---

## <a id="cards"></a>🗂️ Working with Cards

Use the **Project Bar** and bottom **`PROJECT CARDS`** strip to manage the cards inside your project:

- **Add a card** — Click **`＋ NEW CARD`** to choose a layout from the Template Gallery. You can also generate cards automatically from text via **[Magic Text](#magic-text)** or from a PDF via **[`ADD AS CARDS`](#pdf-and-images)**.
- **Switch between cards** — Click any numbered thumbnail (`01 / …`, `02 / …`) in the **`PROJECT CARDS`** bar. Changes to your previous card are captured automatically before switching.
- **Add or update page numbers** — Click **`# PAGE NUMBERS`** in the Project Bar and confirm to place sequential `01 / NN` page numbers in the bottom-right corner of every card in the project. Clicking it again refreshes the numbering after you add or remove cards.
- **Export a card as PNG** — Click **`↓ PNG`** in the Project Bar to save the currently selected card as a `.png` image file.
- **Delete a card** — Select the card, click **`DELETE CARD`** on the right side of the `PROJECT CARDS` bar, and confirm. Every project must retain at least one card, and deleting a card cannot be undone.

---

## <a id="editing"></a>✏️ Editing Card Content

Every element on a card can be selected, moved by dragging, resized with corner/edge handles, and rotated with its rotation handle.

### Canvas Tools

| Tool | Action |
| :--- | :--- |
| **`↖ SELECT`** | Clears the active object selection so you can inspect the card or pick another element |
| **`T TEXT`** | Inserts an editable text box on the canvas |
| **`▧ IMAGE`** | Imports an image file onto the card *(you can also drag and drop an image directly onto the workspace)* |
| **`□ SHAPE`** | Opens **Add a Shape** to insert a `Rectangle`, `Circle`, `Line`, or `Triangle` |
| **`▣ FRAME`** | Inserts a full-card border frame with an adjustable edge margin |
| **`❶ STEP`** | Adds an auto-numbered circular step badge (`01`, `02`, `03`, and so on) |
| **`↗ ARROW`** | Opens **Connect Objects** to link two objects with a smart arrow, or draw a freehand arrow |
| **`▦ DATE`** | Opens **Stamp the Moment** to insert the current `Time`, `Persian Date`, `Gregorian Date`, or `Hijri Date` |

### Context Properties Bar

When you select an object on the canvas, the **Context Properties Bar** above the design area displays its editable properties:

- **All objects** — Position (`X`, `Y`), rotation angle (`ROT`), and **`DELETE`**.
- **Text objects** — Edit text either by double-clicking on the canvas or typing in the Context Bar text box. Choose a font, font size, **`B`** *(Bold)*, **`U`** *(Underline)*, alignment (`left`, `center`, `right`), **`RTL`** *(right-to-left text direction for Persian and Arabic)*, **`LINE`** *(line height)*, and **`TRACK`** *(character spacing)*.
- **Fonts included** — Supports standard desktop fonts (`Arial`, `Tahoma`, `Georgia`, `Times New Roman`, `Courier New`) alongside **9 bundled offline fonts** for Latin, Persian, and Arabic typography: `Vazirmatn`, `DejaVu Sans`, `DejaVu Serif`, `DejaVu Sans Mono`, `Lalezar`, `Aref Ruqaa`, `Fredoka`, `Shrikhand`, and `Bungee Shade`.
- **Shapes & Frames** — Set **`FILL`** color or check **`NONE`** for a transparent fill, choose **`STROKE`** color and stroke **`WIDTH`**, set exact **`W`** and **`H`** dimensions, and adjust **`INSET`** on `Frame` objects to control uniform border spacing from the card edge.
- **Images** — Adjust exact **`W`** and **`H`** dimensions on the card.

### Connecting Objects with Smart Arrows

1. Click **`↗ ARROW`** in the left Tools rail to open **Connect Objects**.
2. Pick a **`START OBJECT`**, an **`END OBJECT`**, and a **`ROUTE`** style (`Straight` or `Elbow`).
3. Click **`CONNECT →`**. The connector snaps cleanly to object boundaries, automatically updates when either object is moved, scaled, or rotated, and removes itself if a linked object is deleted.
4. Prefer an unlinked arrow? Click **`DRAW FREE ARROW`** in the same dialog, then click and drag directly across the canvas.

---

## <a id="customization"></a>🎨 Assets, Icons, and Layers

The right-hand Inspector gives you fast access to reusable graphic elements, icons, and object stacking controls.

### `ASSETS` — Planboard Tags & Image Effects

- **Planboard Tags** — Click or drag any of the **22 built-in symbol tags** onto your card: `Status`, `Priority`, `Planning`, `Development`, `Design`, `Research`, `Testing`, `Warning`, `Important`, `Done`, `Blocked`, `Idea`, `Review`, `Deadline`, `Money`, `People`, `Documentation`, `Release`, `Bug`, `Risk`, `Communication`, and `Progress`.
- **Image Effects** — Select an image on the canvas, then click **`BLACK & WHITE`** *(grayscale)*, **`INVERT`**, or **`CLEAR FILTERS`**.

### `ICONS` — Built-In, Online & Imported Icons

Click or drag any icon from the list onto your card. Switch the **`LIBRARY`** menu between three modes:

| Library Mode | Description |
| :--- | :--- |
| **`Offline library`** | Over **1,680** ready-to-use offline icons (20 studio icons + 1,662 bundled Lucide icons). Filter by category (`Planning & time`, `People & communication`, `Files & office`, `Status & alerts`, `Shapes & arrows`) or search in English *(shows up to 72 matches at a time)*. |
| **`Saved icons`** | Your personal offline collection of imported icons and previously saved online icons. |
| **`Online search`** | Optional search of the public Lucide set via Iconify. Enter an English search term, click **`SEARCH ICONIFY ONLINE`**, and click any result to place it on your card and automatically save it for offline reuse. |

To bring your own icons into the studio, click **`IMPORT ICON / PICHON`** and select an `SVG`, `PNG`, `JPEG`, or `WebP` file *(up to `1.8 MB`)*. Imported icons are saved locally under **`Saved icons`**. Always follow the license and attribution terms of any external icon pack you import.

### `LAYERS` — Stack Order & Visibility

Open the **`LAYERS`** tab to inspect every object on the current card *(listed top layer first)*:

- Click an **object name** to select it on the canvas (helpful when objects overlap).
- Click **`◉`** / **`○`** to toggle an object's visibility on or off.
- Click **`↑`** or **`↓`** to move an object forward or backward in the layer stack.

---

## <a id="magic-text"></a>✨ Automatic Pagination with Magic Text

The **`MAGIC TEXT`** tab transforms long notes or structured outlines into clean, multi-card sets **entirely offline**—without altering or discarding your original text. Both English (LTR) and Persian/Arabic (RTL, rendered automatically in `Vazirmatn`) are supported.

### Paginate Freeform Text

1. Open the **`MAGIC TEXT`** tab in the right Inspector.
2. Optionally enter a **`TITLE`** and **`SUBTITLE`** *(leave blank to suggest them automatically)*.
3. Paste or type your text into **`CONTENT`** and click **`✳ ORGANIZE & PREVIEW`**.
4. In the preview dialog:
   - Inspect each generated card thumbnail.
   - Edit **`PROPOSED TITLE`**, **`PROPOSED SUBTITLE`**, or **`EXTRACTIVE HIGHLIGHTS`** *(key sentences selected verbatim when body text exceeds 220 characters)*.
   - Switch **`LAYOUT`** between **`Sections`** *(clean header rule)* and **`Poster`** *(framed card with dark header band)*.
   - Click **`UPDATE PREVIEW`** to refresh the thumbnails after editing, while confirming your full source under **`ORIGINAL TEXT / RETAINED`**.
5. Click **`ADD CARDS →`** to append the editable, auto-numbered cards to your project.

### Create Multiple Cards from Structured Text

To generate separate cards in one batch, format your **`CONTENT`** using `Card 1:`, `Card 2:` blocks *(Persian labels `کارت ۱:`, `عنوان:`, `زیرعنوان:`, and `توضیحات:` are also recognized)*:

```text
Card 1:
Title: Project Kickoff
Subtitle: Phase 01
Description: Define scope, milestones, and target delivery date.

Card 2:
Title: Print Checklist
Subtitle: Release Prep
Description: Review templates, verify page numbers, and run a test print.
```

Click **`✳ ORGANIZE & PREVIEW`** to review and edit each detected card before adding them all to your project. Long descriptions automatically flow onto additional numbered cards.

---

## <a id="pdf-and-images"></a>📄 Printing & Importing PDFs and Images

RabbitPlan Studio processes both PDF documents and standalone images completely offline, fitting them to the `384-dot` print head *(approximately `48 mm` printable width on `58 mm` paper)* without cropping.

### PDF Documents (`📄 PRINT PDF` / `📄 IMPORT PDF / PRINT`)

- **Supported files** — Local `.pdf` files up to **`25 MB`** and **`50 pages`**.
- **Automatic small-text enlargement** — Each page keeps its full original layout *(so diagrams and tables stay intact)*. When small extractable text is detected, RabbitPlan Studio automatically appends a larger **`READABLE TEXT / REFORMATTED`** section directly below the page, supporting both left-to-right and right-to-left scripts. *(Scanned, image-only PDFs have no extractable text and are rendered as-is.)*
- **Output options**:
  - Set **`COPIES`** (`1`–`10`), optionally check **`Darker for coloured thermal paper`**, and click **`PRINT ALL PDF PAGES →`** *(each PDF page is sent as a separate print job)*.
  - If a project is currently open in the Studio, click **`ADD AS CARDS`** to import every PDF page into your project as an image card scaled proportionally to your card dimensions.

### Standalone Images (`▧ PRINT IMAGE`)

- **Supported files** — Local `PNG`, `JPEG`, `WebP`, and `BMP` files up to **`25 MB`** *(available from the Home screen)*.
- **Smart monochrome conversion** — Preserves the image's aspect ratio, keeps clean text and line regions sharp, and applies smooth halftoning to photographs and continuous-tone artwork. *(Very small text embedded inside raster images cannot be enlarged automatically.)*
- **Output options** — Set **`COPIES`** (`1`–`10`), optionally toggle **`Darker for coloured thermal paper`** to preview darker midtones live, and click **`PRINT IMAGE →`**.

---

## <a id="printing"></a>🖨️ Printing Cards & Projects

When your cards are ready, **Print Studio** converts your canvas into crisp `384-dot` monochrome output optimized for `58 mm` Bluetooth thermal printing (`LX-D02` / FunnyPrint-compatible protocol).

<p align="center">
  <img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/print-preview.png" alt="RabbitPlan Studio 384-Dot Monochrome Print Preview" width="100%" /><br />
  <sub><em>Print Preview showing the 384-dot monochrome rendering before sending a job over Bluetooth.</em></sub>
</p>

### Step-by-Step Print Workflow

1. **Prepare the printer** — Load `58 mm` thermal paper, power on the printer, enable **Windows Bluetooth**, and close mobile printing apps *(such as **Funny Print**)* on your phone.
2. **Open Print Studio** — Click **`↗ PRINT`** in the top header and configure your job:

| Option | Values | Purpose |
| :--- | :--- | :--- |
| **`PRINT`** | `Current card` / `Entire project` | Print only the selected card or every card in sequence |
| **`COPIES`** | `1` – `99` *(default `1`)* | Number of copies to print |
| **`SPACE BETWEEN CARDS / MM`** | `0` – `50 mm` *(default `3 mm`)* | Blank feed gap placed between cards when printing the entire project |
| **`Darker for coloured thermal paper`** | On / Off | Darkens photo midtones and strengthens faint text edges in software *(does not change printer heat)* |

3. **Inspect the preview** — Click **`PREVIEW →`** to review the final monochrome output. Text and vector graphics are rendered at high contrast while placed photos are automatically halftoned.
4. **Connect and print** — Click **`PRINT / LX-D02 →`**. Select your printer when it appears in the Bluetooth device list *(confirm any Windows Bluetooth pairing prompt if asked)*. Live status messages track connection, transmission percentage, copy/page progress, and job completion.

> [!WARNING]
> If the printer does not appear or authentication fails, make sure **Funny Print** (or another companion app) is fully closed on your phone so it is not holding the Bluetooth connection. RabbitPlan Studio also alerts you automatically if the printer reports **no paper** or **overheating**.

Need to print through a different workflow or share cards digitally? Click **`↓ PNG`** in the Project Bar to export any card as a standard PNG image. For hardware details and connection help, see **[Printer Compatibility](Printer-Compatibility)** and **[Troubleshooting](Troubleshooting)**.

---

## <a id="saving"></a>💾 Saving, Auto-Save, and Managing Projects

Everything you create in **RabbitPlan Studio** is stored locally on your Windows device:

- **Save & Save As** — Click **`SAVE`** (<kbd>Ctrl</kbd> + <kbd>S</kbd>) to update your `.rabbitplan` project file, or **`SAVE AS`** in the Project Bar to write a new copy. Saves are performed atomically to help protect existing project files from corruption.
- **Open & Recent Projects** — Click **`OPEN PROJECT`** at any time to load a `.rabbitplan` file, or pick from the **8** most recent projects shown on the Home screen.
- **Unsaved-changes safeguard** — If you try to close the window, open another file, create a new project, or load an auto-save while changes are unsaved, RabbitPlan Studio asks for confirmation first.
- **Auto-save recovery** — While editing in the Studio, a local recovery snapshot is saved automatically every **30 seconds**. If your session is interrupted, click **`↺ RECOVER AUTO-SAVE`** on the Home screen to restore the project, then immediately use **`SAVE`** or **`SAVE AS`** to save it to a `.rabbitplan` file.
- **Local libraries** — Your saved personal templates (`Custom`) and imported/saved icons are stored automatically in your local application data folder so they persist across restarts offline.

---

## <a id="tips"></a>💡 Keyboard Shortcuts & Best Practices

### Studio Keyboard Shortcuts

Shortcuts work inside the Studio editor whenever you are not actively typing in a text field or modal dialog:

| Shortcut | Action |
| :--- | :--- |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Save the active project |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> | Undo *(up to 40 steps per card)* |
| <kbd>Ctrl</kbd> + <kbd>Y</kbd> or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> | Redo |
| <kbd>Ctrl</kbd> + <kbd>C</kbd> | Copy selected object |
| <kbd>Ctrl</kbd> + <kbd>X</kbd> | Cut selected object |
| <kbd>Ctrl</kbd> + <kbd>V</kbd> | Paste copied object *(slightly offset for easy placement)* |
| <kbd>Delete</kbd> or <kbd>Backspace</kbd> | Delete selected object |

### Best Practices for Crisp Thermal Prints

- **Stick to `48 mm` width for standard rolls** — A `58 mm` thermal roll typically provides around `48 mm` of active print width; keeping the default prevents clipped edges.
- **Design for high contrast** — Thermal output is monochrome (`1-bit` black and white). Bold fonts, solid `#111` strokes, and clear spacing produce the sharpest cards.
- **Boost contrast on tinted paper** — Enable **`Darker for coloured thermal paper`** when printing on colored rolls so midtones and thin strokes remain easy to read.
- **Preview long jobs before printing** — Mini thermal printers use continuous rolls and do not auto-cut. Check **`PRINT PREVIEW`**—especially on multi-page PDFs or tall cards—to avoid wasting paper.
- **Build a personal template kit** — Save your favorite customized layouts with **`✳ SAVE TEMPLATE`** and run **`# PAGE NUMBERS`** before printing multi-card decks to keep physical planboards organized.

---

## <a id="related"></a>🔗 Related Documentation & Support

| Resource | Purpose |
| :--- | :--- |
| **[Installation Guide](Installation-Guide)** | Download, install, update, or uninstall RabbitPlan Studio on Windows |
| **[Card Templates](Card-Templates)** | Explore card template categories, layouts, and customization workflows |
| **[Printer Compatibility](Printer-Compatibility)** | Review supported thermal printer setups, paper sizing, and connection notes |
| **[Troubleshooting](Troubleshooting)** | Resolve installation, Bluetooth connection, and printing issues |
| **[GitHub Issues ↗&#xFE0E;](https://github.com/Odd-Planet/RabbitPlan-Studio/issues)** | Report confirmed bugs directly to the project repository |
| **[GitHub Discussions ↗&#xFE0E;](https://github.com/Odd-Planet/RabbitPlan-Studio/discussions)** | Ask questions, share feedback, and connect with the community |

---

<div align="center">
  <p>
    <img width="110" alt="rabbitplan-icon" src="https://github.com/user-attachments/assets/4d57fd00-21e1-4357-956c-05e9ffa9bc06" /><br />
    <strong>RabbitPlan Studio</strong><br />
    <em>Plan it. Print it. Keep it moving. 🐇</em>
  </p>
</div>