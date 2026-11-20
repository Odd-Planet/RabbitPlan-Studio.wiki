<sub><code>◈ ODD PLANET</code> · <code>RABBITPLAN STUDIO</code> · <code>WIKI</code></sub>

# 🧩 Card Templates

**Card Templates** are the starting point for every card deck in **RabbitPlan Studio**. All templates are generated locally on your device—with no accounts, cloud calls, or AI prompts—and open directly onto the `203 DPI` Studio canvas as clean, high-contrast, fully editable elements tailored for **58 mm mini thermal printers**.

> [!NOTE]
> Looking for a full walkthrough of the workspace, Magic Text, PDF/image printing, and Bluetooth setup? See the **[User Guide](User-Guide)**.

<p>
  <kbd>ON THIS PAGE</kbd>&nbsp;
  <a href="#introduction"><strong>Introduction</strong></a> ·
  <a href="#categories"><strong>Categories</strong></a> ·
  <a href="#visual-styles"><strong>Visual Styles</strong></a> ·
  <a href="#built-in-templates"><strong>Built-in Gallery (27)</strong></a> ·
  <a href="#custom-templates">Custom Templates</a> ·
  <a href="#editing-templates">Editing &amp; Personalizing</a> ·
  <a href="#dimensions-and-scaling">Dimensions &amp; Scaling</a> ·
  <a href="#design-tips">Design Tips</a> ·
  <a href="#related">Related Docs</a>
</p>

---

## <a id="introduction"></a>🧩 Introduction to Card Templates

RabbitPlan Studio ships with **27 built-in card templates** organized across **9 planning categories** and **3 visual styles**, alongside a persistent **`Custom`** library where you can save, rename, duplicate, and reuse your own card layouts offline.

<p align="center">
  <img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/Card-List.png" alt="RabbitPlan Studio Template Gallery Modal" width="100%" /><br />
  <sub><em>The Template Gallery showing category filter tabs, rendered 48 × 80 mm card thumbnails, project dimension inputs, and the Selected / Large Preview inspector.</em></sub>
</p>

### How the Template Gallery Works

You access the **Template Gallery** from two places in the application:

| Entry Point | Dialog Title | Available Controls | Confirmation Action |
| :--- | :--- | :--- | :--- |
| **`＋ CREATE PROJECT`** *(Home screen)* | **`NEW PROJECT ✳`** | `PROJECT NAME`, `WIDTH / MM` (`20–58`, default `48`), `HEIGHT / MM` (`25–500`, default `80`), 11 filter tabs, thumbnail grid, and **`SELECTED / LARGE PREVIEW`** pane | **`CREATE PROJECT →`** creates a new project with the chosen template as Card `01` |
| **`＋ NEW CARD`** *(Studio Project Bar)* | **`NEW CARD ✳`** | 11 filter tabs, thumbnail grid, and **`SELECTED / LARGE PREVIEW`** pane *(automatically inherits the active project's width and height)* | **`ADD CARD →`** appends the chosen template to the current project and opens it on the canvas |

Every template you pick is materialized as individual, unlocked canvas objects—borders, header bands, horizontal rules, writing lines, text boxes, checkboxes, stage badges, and monochrome vector icons—so you can keep the layout as-is for rapid printing or reshape every layer to fit your workflow.

---

## <a id="categories"></a>🗂️ Template Categories

The Template Gallery filter bar contains **11 tabs**: **`All`** *(displays all 27 built-in templates)*, **9 thematic built-in categories** *(3 templates each)*, and **`Custom`** *(your locally saved personal templates)*.

Each built-in category pairs a dedicated monochrome vector icon from the offline seed library with optional category-specific planning modules:

| Category Tab | Templates | Default Icon | Category-Specific Preset Elements | Editable Layers *(Poster / Grid / Notes)* | Primary Role |
| :--- | :---: | :--- | :--- | :---: | :--- |
| **[Title](#cat-title)** | `3` | `Icon / star` | Open layout *(no extra preset module)* | `10` / `9` / `13` | Deck covers, board headers, and section openers |
| **[Goal](#cat-goal)** | `3` | `Icon / target` | Bold **`Target`** line (`TARGET  /  100%`) | `11` / `10` / `14` | Objectives, measurable outcomes, and completion targets |
| **[Milestone](#cat-milestone)** | `3` | `Icon / flag` | Solid `#111` **`Stage badge`** + white **`Stage number`** (`01`) | `12` / `11` / `15` | Key checkpoints, release markers, and numbered deliverables |
| **[Task](#cat-task)** | `3` | `Icon / check` | **3** square **`Checkbox`** boxes + **3** **`Task item`** rows (`FIRST` / `NEXT` / `LAST TASK`) | `16` / `15` / `19` | Actionable checklists, sprint tickets, and daily to-dos |
| **[Note](#cat-note)** | `3` | `Icon / document` | Uncluttered writing layout *(no extra preset module)* | `10` / `9` / `13` | Meeting notes, quick memos, annotations, and reference slips |
| **[Phase](#cat-phase)** | `3` | `Icon / arrow` | Solid `#111` **`Stage badge`** + white **`Stage number`** (`01`) | `12` / `11` / `15` | Sequential workflow stages, sprint phases, and process transitions |
| **[Status](#cat-status)** | `3` | `Icon / clock` | Bold **`Status`** indicator line (`●  IN PROGRESS`) | `11` / `10` / `14` | Standup updates, health checks, blockers, and progress snapshots |
| **[Directory](#cat-directory)** | `3` | `Icon / folder` | **3** numbered **`Directory item`** rows (`01`–`03  /  SECTION`) | `13` / `12` / `16` | Tables of contents, binder indexes, and multi-card deck maps |
| **[General](#cat-general)** | `3` | `Icon / idea` | Flexible all-purpose layout *(no extra preset module)* | `10` / `9` / `13` | Brainstorms, freeform concepts, labels, and custom card builds |
| **[Custom](#custom-templates)** | User-saved | Preserved from card | Exact layers saved from your edited card | Matches saved card | Reusable personal layouts stored locally across sessions |

---

## <a id="visual-styles"></a>🎨 Visual Styles

Every built-in category is available in **three distinct monochrome design systems**. All three render in crisp `#111` black on a white canvas using `Arial` by default, include an outer rectangular **`Frame`** and bottom **`Footer`** (`KU FQUF  /  KEEP CREATING`), and scale cleanly to `384-dot` thermal output.

| Attribute | `Street Poster` | `Clean Grid` | `Field Notes` |
| :--- | :--- | :--- | :--- |
| **Gallery Description** | *"Bold headline, blocks and rules"* | *"Structured and easy to scan"* | *"Open layout with room to write"* |
| **Outer Frame Stroke** | Heavy `4 px` border | Crisp `2 px` border | Crisp `2 px` border |
| **Header & Eyebrow** | Solid `#111` **`Header band`** with white bold `RABBITPLAN  /  <CATEGORY>` (`16 px`) | Bold `RABBITPLAN   /   <CATEGORY>` (`14 px`) above a full-width `2 px` **`Rule`** | Minimal bold `FIELD NOTES / <CATEGORY>` (`14 px`), no header box |
| **Headline & Subtitle** | Oversized `46 px` bold **`Title`**, heavy `5 px` **`Rule`**, and stacked `34 px` bold **`Subtitle`** (`MAKE IT` / `HAPPEN.`) | `37 px` bold **`Title`** and compact `16 px` bold **`Subtitle`** (`YOUR NEXT MOVE`) | `34 px` bold **`Title`** and understated `14 px` bold **`Subtitle`** (`A LITTLE SPACE TO THINK`) |
| **Body Structure** | Secondary `2 px` divider **`Rule`** above an open lower canvas | Enclosed `2 px` rectangular **`Content area`** box framing details and category modules | Open body ruled with **6** evenly spaced `1 px` horizontal **`Writing line`** guides |
| **Default Prompt** | `Add the details that matter.` (`20 px`) | `Add your details here.` (`19 px`) | `Add your thoughts here.` (`17 px`) |
| **Category Icon Placement** | Bottom-right corner *(above footer rail)* | Top-right corner *(aligned with title)* | Top-right corner *(aligned with title)* |
| **Thermal Print Feel** | High-impact, poster-grade contrast visible across a wall or planboard | Balanced Swiss-style index card with neat boxed hierarchy and low ink draw | Ultra-light thermal coverage tailored for writing on printed strips with a pen |

---

## <a id="built-in-templates"></a>🏷️ Built-in Templates

Below is the complete reference gallery of all **27 built-in templates** shipped in **RabbitPlan Studio `V2.0.1`**, captured directly from the application at the default **`48 × 80 mm`** (`384 × 639 px` at `203 DPI`) card size.

<p>
  <kbd>JUMP TO CATEGORY</kbd>&nbsp;
  <a href="#cat-title">Title</a> ·
  <a href="#cat-goal">Goal</a> ·
  <a href="#cat-milestone">Milestone</a> ·
  <a href="#cat-task">Task</a> ·
  <a href="#cat-note">Note</a> ·
  <a href="#cat-phase">Phase</a> ·
  <a href="#cat-status">Status</a> ·
  <a href="#cat-directory">Directory</a> ·
  <a href="#cat-general">General</a>
</p>

> [!TIP]
> All placeholder text—including the category headline, subtitle, details prompt, preset rows, and default `KU FQUF  /  KEEP CREATING` footer—is completely editable or removable as soon as the card opens in the Studio editor.

---

### <a id="cat-title"></a>⭐ 1. Title Templates

<table>
  <thead>
    <tr>
      <th align="center">Title / Street Poster</th>
      <th align="center">Title / Clean Grid</th>
      <th align="center">Title / Field Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/title-poster.png" alt="Title / Street Poster template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/title-grid.png" alt="Title / Clean Grid template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/title-notes.png" alt="Title / Field Notes template preview" width="180" /></td>
    </tr>
    <tr>
      <td align="center"><sub><code>title-poster</code> · 48 × 80 mm · 10 layers</sub></td>
      <td align="center"><sub><code>title-grid</code> · 48 × 80 mm · 9 layers</sub></td>
      <td align="center"><sub><code>title-notes</code> · 48 × 80 mm · 13 layers</sub></td>
    </tr>
  </tbody>
</table>

#### `Title / Street Poster`
- **Template Name:** `Title / Street Poster` (`title-poster`) · **Category:** `Title`
- **Intended Use:** High-visibility cover card for opening a new project deck or labeling a physical planboard column.
- **Design Characteristics:** Combines a thick `4 px` outer frame and inverted black `RABBITPLAN / TITLE` banner with the largest `46 px` headline, a `5 px` divider rule, stacked `MAKE IT HAPPEN.` display subhead, a generous unboxed summary area, and a five-point `Icon / star` anchoring the lower-right corner.
- **Available Customization Options:** Rewrite the `Eyebrow` with a client or sprint code, switch `Title` and `Subtitle` to display fonts like `Fredoka`, `Shrikhand`, or `Bungee Shade`, drop a Gregorian/Persian/Hijri `DATE` stamp into the open lower space, or replace the star icon with a project logo via `IMAGE`.
- **Best Use Cases:** Project kickoff cover cards, wall-pinned Kanban column headers, creative zine cover slips, and release deck title strips.

#### `Title / Clean Grid`
- **Template Name:** `Title / Clean Grid` (`title-grid`) · **Category:** `Title`
- **Intended Use:** Structured project cover card that pairs a clear deck title with a framed overview block for metadata or scope notes.
- **Design Characteristics:** One of the lightest 9-layer templates in the gallery, featuring a ruled `RABBITPLAN / TITLE` header, a `37 px` headline flanked by a top-right `Icon / star`, the `YOUR NEXT MOVE` subhead, a spacious `Content area` box completely free of inner presets, and wide lower breathing room above the footer.
- **Available Customization Options:** Fill the empty `Content area` with owner, version, and timeline lines, drag a `PLANNING` or `RELEASE` badge from `ASSETS` into the bottom margin, adjust the outer `Frame` `INSET`, or apply `# PAGE NUMBERS` to mark card `01` of a multi-card set.
- **Best Use Cases:** Technical specification cover sheets, notebook section dividers, client dossier title cards, and archived binder labels.

#### `Title / Field Notes`
- **Template Name:** `Title / Field Notes` (`title-notes`) · **Category:** `Title`
- **Intended Use:** Pen-ready cover sheet for working journals, field logs, or brainstorming decks whose scope evolves after printing.
- **Design Characteristics:** Pairs the minimal `FIELD NOTES / TITLE` eyebrow, `34 px` title, top-right `Icon / star`, and `A LITTLE SPACE TO THINK` prompt with six uninterrupted `1 px` horizontal writing lines—leaving the entire lower two-thirds clean for handwritten subtitles, participant names, or dates.
- **Available Customization Options:** Replace `TITLE` with the session or trip name, change `Details` into a prompt such as `Session participants & context:`, remove or duplicate individual `Writing line` layers for custom line spacing, and swap the footer for a location or archive ID.
- **Best Use Cases:** Workshop cover slips, travel or lab logbook openers, daily journal header strips, and handwritten study-pack covers.

---

### <a id="cat-goal"></a>🎯 2. Goal Templates

<table>
  <thead>
    <tr>
      <th align="center">Goal / Street Poster</th>
      <th align="center">Goal / Clean Grid</th>
      <th align="center">Goal / Field Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/goal-poster.png" alt="Goal / Street Poster template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/goal-grid.png" alt="Goal / Clean Grid template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/goal-notes.png" alt="Goal / Field Notes template preview" width="180" /></td>
    </tr>
    <tr>
      <td align="center"><sub><code>goal-poster</code> · 48 × 80 mm · 11 layers</sub></td>
      <td align="center"><sub><code>goal-grid</code> · 48 × 80 mm · 10 layers</sub></td>
      <td align="center"><sub><code>goal-notes</code> · 48 × 80 mm · 14 layers</sub></td>
    </tr>
  </tbody>
</table>

#### `Goal / Street Poster`
- **Template Name:** `Goal / Street Poster` (`goal-poster`) · **Category:** `Goal`
- **Intended Use:** Motivational north-star card meant to stay visible on a monitor bezel, desk stand, or studio wall until a key objective is reached.
- **Design Characteristics:** Anchors the high-contrast `RABBITPLAN / GOAL` header bar, bold two-line statement zone, and secondary divider above an isolated bold `TARGET / 100%` readout and a concentric bullseye `Icon / target` in the lower-right corner.
- **Available Customization Options:** Turn `MAKE IT HAPPEN.` into a crisp two-to-four-word pledge, edit the `Target` layer to a concrete metric (such as `TARGET / 1,000 USERS` or `DEADLINE / DEC 15`), increase `Target` font size for emphasis, or add a `PRIORITY` Planboard Tag beneath it.
- **Best Use Cases:** Quarterly OKR headline cards, desk-pinned focus reminders, savings or revenue target strips, and fitness challenge cards.

#### `Goal / Clean Grid`
- **Template Name:** `Goal / Clean Grid` (`goal-grid`) · **Category:** `Goal`
- **Intended Use:** Measurable objective card that neatly separates goal context from its numeric success criterion inside a single frame.
- **Design Characteristics:** Places the concentric `Icon / target` beside the `GOAL` title beneath a thin header rule, then houses both the `Details` paragraph and the bold `TARGET / 100%` line cleanly inside the bordered `Content area` with generous surrounding margin.
- **Available Customization Options:** Write the objective statement in `Details`, expand `Target` into multi-line KPI metrics using the Context Bar textarea, add small `Rectangle` progress boxes via `SHAPE`, or duplicate the card across a deck to track multiple sub-goals uniformly.
- **Best Use Cases:** Sprint goal cards, product launch KPI summaries, academic grade targets, and structured personal habit benchmarks.

#### `Goal / Field Notes`
- **Template Name:** `Goal / Field Notes` (`goal-notes`) · **Category:** `Goal`
- **Intended Use:** Reflective goal worksheet for writing out why an objective matters and logging incremental progress by hand above a fixed target line.
- **Design Characteristics:** Opens with `FIELD NOTES / GOAL` and a top-right bullseye `Icon / target`, followed by five uncluttered writing lines for handwritten steps before settling the bold `TARGET / 100%` line right onto the sixth bottom rule.
- **Available Customization Options:** Nudge the `Target` layer a few pixels up or down via its `Y` coordinate so it clears the sixth rule cleanly, customize the target metric before printing, or toggle the final `Writing line` hidden in `LAYERS` to turn the bottom area into a dedicated metric bar.
- **Best Use Cases:** Weekly intention slips, coaching or therapy goal reflections, reading-count logs, and handwritten progress check-in strips.

---

### <a id="cat-milestone"></a>🚩 3. Milestone Templates

<table>
  <thead>
    <tr>
      <th align="center">Milestone / Street Poster</th>
      <th align="center">Milestone / Clean Grid</th>
      <th align="center">Milestone / Field Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/milestone-poster.png" alt="Milestone / Street Poster template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/milestone-grid.png" alt="Milestone / Clean Grid template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/milestone-notes.png" alt="Milestone / Field Notes template preview" width="180" /></td>
    </tr>
    <tr>
      <td align="center"><sub><code>milestone-poster</code> · 48 × 80 mm · 12 layers</sub></td>
      <td align="center"><sub><code>milestone-grid</code> · 48 × 80 mm · 11 layers</sub></td>
      <td align="center"><sub><code>milestone-notes</code> · 48 × 80 mm · 15 layers</sub></td>
    </tr>
  </tbody>
</table>

#### `Milestone / Street Poster`
- **Template Name:** `Milestone / Street Poster` (`milestone-poster`) · **Category:** `Milestone`
- **Intended Use:** Bold checkpoint divider card for marking major launches, sign-offs, or release gates along a physical timeline.
- **Design Characteristics:** Pairs the inverted `RABBITPLAN / MILESTONE` banner and heavy `46 px` headline with a solid `55 × 55 px` black `Stage badge` displaying white `01` right alongside the stacked `Subtitle`, balanced by an `Icon / flag` marker in the lower-right corner.
- **Available Customization Options:** Increment `Stage number` (`01`, `02`, `03`…) across consecutive milestones, narrow the `Subtitle` text width slightly if writing long two-line titles beside the badge, add a `DEADLINE` or `DONE` tag from `ASSETS`, and stamp completion dates with `DATE`.
- **Best Use Cases:** Alpha/beta/GA release markers, wall-roadmap checkpoint dividers, event countdown cards, and major deliverable sign-off slips.

#### `Milestone / Clean Grid`
- **Template Name:** `Milestone / Clean Grid` (`milestone-grid`) · **Category:** `Milestone`
- **Intended Use:** Scannable roadmap index card for cataloging numbered deliverables, acceptance criteria, and target dates in order.
- **Design Characteristics:** Displays the waving `Icon / flag` in the upper-right header and tucks the black `01` `Stage badge` neatly into the top-right corner of the framed `Content area`, leaving structured white space below for milestone scope and verification notes.
- **Available Customization Options:** Shorten or wrap the top `Details` line so it stays clear of the `Stage badge`, update `Stage number` to codes like `M1` or `Q4`, drop extra numbered badges using `STEP`, or lengthen the card with `↕ DRAG TO RESIZE LENGTH` for multi-point sign-off criteria.
- **Best Use Cases:** Client payment or delivery milestone cards, roadmap deck cards, thesis or book chapter checkpoints, and hardware prototype gates.

#### `Milestone / Field Notes`
- **Template Name:** `Milestone / Field Notes` (`milestone-notes`) · **Category:** `Milestone`
- **Intended Use:** Hands-on checkpoint log for capturing live review notes, punch-list observations, or post-milestone takeaways on paper.
- **Design Characteristics:** Combines `FIELD NOTES / MILESTONE`, a top-right `Icon / flag`, six light writing rules, and a prominent right-aligned black `01` `Stage badge` sitting across the second and third writing lines as an immediate visual index tab.
- **Available Customization Options:** Slide both `Stage badge` and `Stage number` into the bottom margin if you want all six lines full-width, renumber sequential cards for multi-milestone reviews, or recolor/outline the badge (`NONE` fill + `#111` stroke) to save thermal coverage.
- **Best Use Cases:** Design critique checkpoint slips, site inspection milestone logs, sprint demo feedback cards, and study-module completion notes.

---

### <a id="cat-task"></a>☑️ 4. Task Templates

<table>
  <thead>
    <tr>
      <th align="center">Task / Street Poster</th>
      <th align="center">Task / Clean Grid</th>
      <th align="center">Task / Field Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/task-poster.png" alt="Task / Street Poster template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/task-grid.png" alt="Task / Clean Grid template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/task-notes.png" alt="Task / Field Notes template preview" width="180" /></td>
    </tr>
    <tr>
      <td align="center"><sub><code>task-poster</code> · 48 × 80 mm · 16 layers</sub></td>
      <td align="center"><sub><code>task-grid</code> · 48 × 80 mm · 15 layers</sub></td>
      <td align="center"><sub><code>task-notes</code> · 48 × 80 mm · 19 layers</sub></td>
    </tr>
  </tbody>
</table>

#### `Task / Street Poster`
- **Template Name:** `Task / Street Poster` (`task-poster`) · **Category:** `Task`
- **Intended Use:** High-urgency action card that spotlights one priority assignment and its three concrete sub-steps.
- **Design Characteristics:** Stacks the bold black `RABBITPLAN / TASK` bar, oversized `TASK` title, heavy `5 px` divider, and `MAKE IT HAPPEN.` headline above a secondary rule containing `Details` plus three `17 × 17 px` outlined `Checkbox` squares (`FIRST TASK`, `NEXT TASK`, `LAST TASK`) and a bottom-right `Icon / check`.
- **Available Customization Options:** Replace the three `Task item` labels with exact deliverables, copy/paste (<kbd>Ctrl</kbd> + <kbd>C</kbd> / <kbd>V</kbd>) a checkbox-and-text pair to add extra rows, fill completed checkboxes solid `#111` via `FILL`, or drop a `BUG`, `TESTING`, or `IMPORTANT` tag onto the header.
- **Best Use Cases:** Top-3 daily priority slips, urgent bug-fix tickets, workstation opening/closing checklists, and single-owner sprint tasks.

#### `Task / Clean Grid`
- **Template Name:** `Task / Clean Grid` (`task-grid`) · **Category:** `Task`
- **Intended Use:** Everyday structured checklist card designed for quick desk scanning and clean pen check-offs on a Kanban board.
- **Design Characteristics:** Frames both the `Details` summary and all three `Checkbox` + `Task item` rows cleanly inside the `2 px` `Content area` rectangle beneath a ruled header and top-right checkmark `Icon / check`, keeping wide margins and crisp spacing throughout all 15 layers.
- **Available Customization Options:** Edit `YOUR NEXT MOVE` into a due date or assignee name, switch `Task item` text to `Vazirmatn` with `RTL` enabled for Persian/Arabic to-dos, stretch the card height to `110–140 mm` for longer lists, and save your customized version via `✳ SAVE TEMPLATE`.
- **Best Use Cases:** Physical Kanban task tickets, errand and packing lists, QA verification checklists, and daily desk action cards.

#### `Task / Field Notes`
- **Template Name:** `Task / Field Notes` (`task-notes`) · **Category:** `Task`
- **Intended Use:** Hybrid brain-dump and action card that leaves room for freehand context on top and three structured checkboxes underneath.
- **Design Characteristics:** The richest built-in layout at **19 editable layers**, combining a `FIELD NOTES / TASK` header and top-right `Icon / check` with three open upper writing lines for scratch notes and three `Checkbox` + `Task item` rows aligned through the lower half of the ruled zone.
- **Available Customization Options:** Leave the top lines blank for jotting incoming thoughts and pre-fill the bottom checkboxes with fixed routines, remove the bottom three `Writing line` layers in `LAYERS` for an ultra-clean split layout, or blank out `FIRST/NEXT/LAST TASK` to write tasks by hand.
- **Best Use Cases:** Phone-call notes with follow-up actions, pocket capture-and-do strips, grocery add-on lists, and quick troubleshooting worksheets.

---

### <a id="cat-note"></a>📄 5. Note Templates

<table>
  <thead>
    <tr>
      <th align="center">Note / Street Poster</th>
      <th align="center">Note / Clean Grid</th>
      <th align="center">Note / Field Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/note-poster.png" alt="Note / Street Poster template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/note-grid.png" alt="Note / Clean Grid template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/note-notes.png" alt="Note / Field Notes template preview" width="180" /></td>
    </tr>
    <tr>
      <td align="center"><sub><code>note-poster</code> · 48 × 80 mm · 10 layers</sub></td>
      <td align="center"><sub><code>note-grid</code> · 48 × 80 mm · 9 layers</sub></td>
      <td align="center"><sub><code>note-notes</code> · 48 × 80 mm · 13 layers</sub></td>
    </tr>
  </tbody>
</table>

#### `Note / Street Poster`
- **Template Name:** `Note / Street Poster` (`note-poster`) · **Category:** `Note`
- **Intended Use:** Attention-grabbing notice, reminder, or callout card designed to stand out immediately among dense task decks.
- **Design Characteristics:** Pairs the heavy `4 px` border, solid black `RABBITPLAN / NOTE` strip, `46 px` headline, and double horizontal rules with an uninterrupted lower note field and a folded-page `Icon / document` tucked into the bottom-right corner.
- **Available Customization Options:** Convert `Subtitle` into a bold warning or key takeaway, format `Details` in `DejaVu Sans Mono` or `Courier New` for Wi-Fi credentials, shortcuts, or snippets, and drop a `WARNING` or `DOCUMENTATION` tag from `ASSETS`.
- **Best Use Cases:** Desk reminder signs, pinned studio rules, crucial meeting decisions, and quick-reference command or password slips.

#### `Note / Clean Grid`
- **Template Name:** `Note / Clean Grid` (`note-grid`) · **Category:** `Note`
- **Intended Use:** Classic Zettelkasten-style reference and knowledge card with a dedicated boxed reading pane.
- **Design Characteristics:** Keeps distractions to a minimum across 9 clean layers: a ruled `RABBITPLAN / NOTE` top line, `37 px` title with a top-right `Icon / document`, compact `YOUR NEXT MOVE` subhead, and an uninterrupted `336 × 270 px` framed `Content area` for typed paragraphs.
- **Available Customization Options:** Tune `LINE` spacing and font size on `Details` to fit a full paragraph cleanly, switch to `DejaVu Serif` or `Georgia` for book quotes, stamp the creation date in the lower whitespace, or move long multi-paragraph notes to `MAGIC TEXT` when one card isn't enough.
- **Best Use Cases:** Zettelkasten slip-box notes, book and lecture summaries, recipe cards, and concise meeting recaps.

#### `Note / Field Notes`
- **Template Name:** `Note / Field Notes` (`note-notes`) · **Category:** `Note`
- **Intended Use:** Pure printable scratchpad slip engineered for fast handwriting on `58 mm` thermal paper with minimal heat and ink use.
- **Design Characteristics:** Pairs the airy `FIELD NOTES / NOTE` eyebrow, `34 px` title, top-right `Icon / document`, and `A LITTLE SPACE TO THINK` subhead with six completely unobstructed `1 px` horizontal writing lines spaced comfortably for ballpoint or fineliner pens.
- **Available Customization Options:** Print batches with `COPIES` (`1–99`) in `PRINT STUDIO` to keep a physical stack of ready-to-write memo cards on your desk, drag `↕ DRAG TO RESIZE LENGTH` longer and duplicate `Writing line` objects for extended note sheets, or customize the header per topic.
- **Best Use Cases:** Tear-off desk memo pads, phone-message slips, field observation logs, and quick lecture or reading annotations.

---

### <a id="cat-phase"></a>➡️ 6. Phase Templates

<table>
  <thead>
    <tr>
      <th align="center">Phase / Street Poster</th>
      <th align="center">Phase / Clean Grid</th>
      <th align="center">Phase / Field Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/phase-poster.png" alt="Phase / Street Poster template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/phase-grid.png" alt="Phase / Clean Grid template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/phase-notes.png" alt="Phase / Field Notes template preview" width="180" /></td>
    </tr>
    <tr>
      <td align="center"><sub><code>phase-poster</code> · 48 × 80 mm · 12 layers</sub></td>
      <td align="center"><sub><code>phase-grid</code> · 48 × 80 mm · 11 layers</sub></td>
      <td align="center"><sub><code>phase-notes</code> · 48 × 80 mm · 15 layers</sub></td>
    </tr>
  </tbody>
</table>

#### `Phase / Street Poster`
- **Template Name:** `Phase / Street Poster` (`phase-poster`) · **Category:** `Phase`
- **Intended Use:** Bold stage-separator banner for splitting a physical project board or card stack into sequential workflow phases.
- **Design Characteristics:** Combines the inverted `RABBITPLAN / PHASE` header, bold `PHASE` title, heavy rule, and right-aligned solid black `01` `Stage badge` with a directional forward `Icon / arrow` at the bottom right that visually leads the eye to the next card in the sequence.
- **Available Customization Options:** Print a numbered series (`01` Discovery, `02` Design, `03` Build, `04` Launch) by updating `Title`, `Subtitle`, and `Stage number` on each card, and add phase-matching Planboard Tags (`RESEARCH`, `DESIGN`, `DEVELOPMENT`, `RELEASE`).
- **Best Use Cases:** Physical sprint-board lane dividers, multi-stage production pipelines, workshop agenda segment banners, and rollout phase headers.

#### `Phase / Clean Grid`
- **Template Name:** `Phase / Clean Grid` (`phase-grid`) · **Category:** `Phase`
- **Intended Use:** Structured stage specification card describing inputs, activities, and exit criteria for one step of a repeatable process.
- **Design Characteristics:** Aligns the forward `Icon / arrow` beside the `PHASE` headline in the upper-right header and anchors the black `01` `Stage badge` inside the top-right corner of the bordered `Content area`, giving every phase card a uniform architectural silhouette.
- **Available Customization Options:** Replace `YOUR NEXT MOVE` with the phase duration (e.g., `WEEKS 01–02`), document entry/exit criteria in `Details`, link internal sub-blocks with the `ARROW` connector tool, and save your stage layout as a reusable `Custom` template.
- **Best Use Cases:** Standard operating procedure (SOP) step cards, software lifecycle phase briefs, onboarding sequence cards, and curriculum unit guides.

#### `Phase / Field Notes`
- **Template Name:** `Phase / Field Notes` (`phase-notes`) · **Category:** `Phase`
- **Intended Use:** Sequential work-log card for recording handwritten transitions, handoff notes, and lessons learned as each project phase unfolds.
- **Design Characteristics:** Pairs `FIELD NOTES / PHASE` and a top-right forward `Icon / arrow` with six horizontal writing lines and a dark `01` `Stage badge` positioned on the right edge across lines two and three for fast thumb-flipping through printed stacks.
- **Available Customization Options:** Update `Stage number` for each consecutive phase, reword `A LITTLE SPACE TO THINK` into `HANDOFF & TRANSITION NOTES`, reposition the badge if you prefer full-width lines, and number the full deck with `# PAGE NUMBERS`.
- **Best Use Cases:** Shift or sprint handoff slips, creative iteration logs, phased experiment notes, and step-by-step build journals.

---

### <a id="cat-status"></a>🕒 7. Status Templates

<table>
  <thead>
    <tr>
      <th align="center">Status / Street Poster</th>
      <th align="center">Status / Clean Grid</th>
      <th align="center">Status / Field Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/status-poster.png" alt="Status / Street Poster template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/status-grid.png" alt="Status / Clean Grid template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/status-notes.png" alt="Status / Field Notes template preview" width="180" /></td>
    </tr>
    <tr>
      <td align="center"><sub><code>status-poster</code> · 48 × 80 mm · 11 layers</sub></td>
      <td align="center"><sub><code>status-grid</code> · 48 × 80 mm · 10 layers</sub></td>
      <td align="center"><sub><code>status-notes</code> · 48 × 80 mm · 14 layers</sub></td>
    </tr>
  </tbody>
</table>

#### `Status / Street Poster`
- **Template Name:** `Status / Street Poster` (`status-poster`) · **Category:** `Status`
- **Intended Use:** At-a-glance state indicator card for signaling current project health, availability, or active blockers from across a workspace.
- **Design Characteristics:** Sets the bold `RABBITPLAN / STATUS` banner, `46 px` headline, and two-line subhead above a dedicated bold `●  IN PROGRESS` indicator line and a circular `Icon / clock` in the lower-right corner for unmistakable visual clarity on monochrome paper.
- **Available Customization Options:** Swap `●  IN PROGRESS` for states like `●  ON TRACK`, `✖  BLOCKED`, `◌  IN REVIEW`, or `✓  SHIPPED`, pair it with a matching `BLOCKED`, `REVIEW`, or `PROGRESS` Planboard Tag, and stamp the exact update timestamp using `DATE` → `Time`.
- **Best Use Cases:** Physical project health signage, workstation focus/availability cards, incident or blocker alerts, and build/release status flags.

#### `Status / Clean Grid`
- **Template Name:** `Status / Clean Grid` (`status-grid`) · **Category:** `Status`
- **Intended Use:** Crisp daily standup or weekly check-in slip that summarizes current progress and state inside a structured box.
- **Design Characteristics:** Places the `Icon / clock` next to the `STATUS` headline under a clean header rule, then frames both the `Details` update paragraph and the bold `●  IN PROGRESS` badge line inside the `Content area` with balanced white space above and below.
- **Available Customization Options:** Use `Details` for yesterday/today highlights, edit or duplicate the `Status` line to track blockers and next steps separately, and add a Gregorian, Persian, or Hijri `DATE` stamp in the open band below the content box.
- **Best Use Cases:** Daily standup summary cards, weekly project health reports, order or repair tracking tags, and equipment check-out cards.

#### `Status / Field Notes`
- **Template Name:** `Status / Field Notes` (`status-notes`) · **Category:** `Status`
- **Intended Use:** Time-stamped log slip for writing quick observational updates by hand while anchoring the current state at the bottom.
- **Design Characteristics:** Opens with `FIELD NOTES / STATUS`, a top-right `Icon / clock`, and five clean writing rules before placing the bold `●  IN PROGRESS` `Status` element along the sixth horizontal rule as a built-in footer callout.
- **Available Customization Options:** Rewrite `Status` into open-ended check options (e.g., `○ READY   ○ ACTIVE   ○ DONE`) so you can fill in the state by pen after printing, nudge `Status` vertically to separate it from the sixth rule, and add a `DATE` stamp under the subtitle.
- **Best Use Cases:** End-of-day check-in strips, lab or plant monitoring logs, ticket triage scratch slips, and personal energy or focus check-ins.

---

### <a id="cat-directory"></a>📁 8. Directory Templates

<table>
  <thead>
    <tr>
      <th align="center">Directory / Street Poster</th>
      <th align="center">Directory / Clean Grid</th>
      <th align="center">Directory / Field Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/directory-poster.png" alt="Directory / Street Poster template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/directory-grid.png" alt="Directory / Clean Grid template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/directory-notes.png" alt="Directory / Field Notes template preview" width="180" /></td>
    </tr>
    <tr>
      <td align="center"><sub><code>directory-poster</code> · 48 × 80 mm · 13 layers</sub></td>
      <td align="center"><sub><code>directory-grid</code> · 48 × 80 mm · 12 layers</sub></td>
      <td align="center"><sub><code>directory-notes</code> · 48 × 80 mm · 16 layers</sub></td>
    </tr>
  </tbody>
</table>

#### `Directory / Street Poster`
- **Template Name:** `Directory / Street Poster` (`directory-poster`) · **Category:** `Directory`
- **Intended Use:** Bold master index card placed at the front of a printed deck, box, or wall board to list its primary sections.
- **Design Characteristics:** Leads with the inverted `RABBITPLAN / DIRECTORY` bar, full-width bold `DIRECTORY` headline, and stacked display subhead above three numbered bold `Directory item` rows (`01  /  SECTION`, `02  /  SECTION`, `03  /  SECTION`) and a lower-right `Icon / folder`.
- **Available Customization Options:** Rename each `Directory item` to match the cards or folders in your project (with matching page numbers from `# PAGE NUMBERS`), adjust `Title` font size slightly if replacing `DIRECTORY` with an even longer heading, and duplicate rows if extending card height.
- **Best Use Cases:** Deck table-of-contents cover cards, storage box or drawer manifest labels, studio shelf indexes, and portfolio section maps.

#### `Directory / Clean Grid`
- **Template Name:** `Directory / Clean Grid` (`directory-grid`) · **Category:** `Directory`
- **Intended Use:** Clean archival index card for organizing categorized references, folder paths, contacts, or multi-card table-of-contents entries.
- **Design Characteristics:** Sets a top-right `Icon / folder` beside the `DIRECTORY` headline and neatly encloses the `Details` intro line plus all three evenly spaced `01`–`03  /  SECTION` rows inside the `2 px` `Content area` frame with zero overlap and crisp alignment.
- **Available Customization Options:** Switch `Directory item` rows to `DejaVu Sans Mono` for file paths, URLs, or part codes, copy/paste additional rows after lengthening the card via `↕ DRAG TO RESIZE LENGTH`, and pair with `PEOPLE` or `DOCUMENTATION` tags from `ASSETS`.
- **Best Use Cases:** Physical card-box catalogs, project file/folder maps, team role and contact indexes, and binder table-of-contents slips.

#### `Directory / Field Notes`
- **Template Name:** `Directory / Field Notes` (`directory-notes`) · **Category:** `Directory`
- **Intended Use:** Expandable working index card that blends freehand notes at the top with pre-numbered section slots below.
- **Design Characteristics:** Combines `FIELD NOTES / DIRECTORY` and a top-right `Icon / folder` with six light horizontal writing lines, positioning `01 / SECTION`, `02 / SECTION`, and `03 / SECTION` across the lower three bands *(with `03 / SECTION` resting close to the sixth writing line)*.
- **Available Customization Options:** Delete `SECTION` to leave `01 /`, `02 /`, and `03 /` ready for handwriting as new topics emerge, nudge `03 / SECTION` up a few pixels (or hide the sixth `Writing line` in `LAYERS`) for cleaner spacing, and expand downward for larger indexes.
- **Best Use Cases:** Notebook front-page indexes, research source lists, packing-box content logs, and evolving brainstorm topic directories.

---

### <a id="cat-general"></a>💡 9. General Templates

<table>
  <thead>
    <tr>
      <th align="center">General / Street Poster</th>
      <th align="center">General / Clean Grid</th>
      <th align="center">General / Field Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/general-poster.png" alt="General / Street Poster template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/general-grid.png" alt="General / Clean Grid template preview" width="180" /></td>
      <td align="center"><img src="https://raw.githubusercontent.com/Odd-Planet/RabbitPlan-Studio/main/screenshots/templates/builtin/general-notes.png" alt="General / Field Notes template preview" width="180" /></td>
    </tr>
    <tr>
      <td align="center"><sub><code>general-poster</code> · 48 × 80 mm · 10 layers</sub></td>
      <td align="center"><sub><code>general-grid</code> · 48 × 80 mm · 9 layers</sub></td>
      <td align="center"><sub><code>general-notes</code> · 48 × 80 mm · 13 layers</sub></td>
    </tr>
  </tbody>
</table>

#### `General / Street Poster`
- **Template Name:** `General / Street Poster` (`general-poster`) · **Category:** `General`
- **Intended Use:** Expressive all-purpose poster canvas for capturing bold ideas, quotes, custom labels, or one-off cards that transcend a single planning category.
- **Design Characteristics:** Pairs the graphic `4 px` border, black `RABBITPLAN / GENERAL` banner, `46 px` headline, stacked display subhead, and dual divider rules with an uncluttered lower canvas and a lightbulb `Icon / idea` glowing in the lower-right corner.
- **Available Customization Options:** Experiment with expressive bundled fonts (`Shrikhand`, `Lalezar`, `Aref Ruqaa`, `Fredoka`), drop an illustration or photo onto the card and apply `BLACK & WHITE` filtering, swap the lightbulb for any of the 1,662+ offline Lucide icons, and save as a `Custom` preset.
- **Best Use Cases:** Idea pitch cards, inspirational studio quotes, gift or package tags, event mini-flyers, and custom poster badges.

#### `General / Clean Grid`
- **Template Name:** `General / Clean Grid` (`general-grid`) · **Category:** `General`
- **Intended Use:** Versatile blank-slate foundation for building custom structured layouts, diagrams, flashcards, or personal templates from scratch.
- **Design Characteristics:** Offers a balanced 9-layer scaffold—ruled `RABBITPLAN / GENERAL` header, `37 px` title, top-right lightbulb `Icon / idea`, concise subhead, and a generous empty `Content area` box—making it the cleanest starting grid for custom component assembly.
- **Available Customization Options:** Place shapes and text nodes inside `Content area` and wire them together with live `ARROW` connectors (`Straight` or `Elbow`), add numbered `STEP` badges, insert custom SVG/PNG icons from `ICONS`, and save the result via `✳ SAVE TEMPLATE` to build your own template family.
- **Best Use Cases:** Study flashcards, mini node diagrams, custom habit or tracker foundations, inventory tags, and reusable custom templates.

#### `General / Field Notes`
- **Template Name:** `General / Field Notes` (`general-notes`) · **Category:** `General`
- **Intended Use:** Open-ended creative thinking card designed to capture spontaneous sparks, sketches, and uncategorized thoughts anytime.
- **Design Characteristics:** Features the quiet `FIELD NOTES / GENERAL` eyebrow, bold `GENERAL` heading, prominent top-right lightbulb `Icon / idea`, `A LITTLE SPACE TO THINK` subhead, and six full-width `1 px` writing lines with zero overlapping badges or presets.
- **Available Customization Options:** Keep the six lines for handwritten ideation or delete them in `LAYERS` to create an open sketch frame, customize `Eyebrow` and `Title` into a personal capture series (e.g., `IDEA LOG`), and export finished concepts as PNGs via `↓ PNG`.
- **Best Use Cases:** Pocket idea-capture cards, creative brainstorming slips, daily gratitude or reflection entries, and freeform sketch-and-note strips.

---

## <a id="custom-templates"></a>✳️ Creating Custom Templates

Any card you design or customize in the Studio editor can be saved to your personal **`Custom`** template library for instant one-click reuse across future projects.

### Saving a Card as a Custom Template

1. Open or create a project and select the card you want to reuse from the bottom **`PROJECT CARDS`** strip.
2. Customize its text, typography, shapes, tags, icons, or connectors until the layout matches your workflow.
3. Click **`✳ SAVE TEMPLATE`** in the Studio **Project Bar**.
4. Enter a template name *(defaults to the current card name; automatically trimmed and capped at **80 characters**)* and confirm.
5. If a personal template with that exact name already exists, RabbitPlan Studio asks **`Replace the existing template with this name? Cancel to keep it unchanged.`** Confirm to update it in place, or cancel to preserve your existing version.
6. A **`TEMPLATE SAVED TO MY TEMPLATES`** confirmation appears, and the layout is immediately available under the **`Custom`** tab in both **`＋ CREATE PROJECT`** and **`＋ NEW CARD`**.

### Managing Your Custom Library

When you open the **`Custom`** tab and click any saved template, the **`SELECTED / LARGE PREVIEW`** pane renders a live preview, displays its saved millimeter dimensions (`<W> × <H> mm preview / editable card`), and unlocks three management buttons:

| Action | What It Does | Effect on Existing Projects |
| :--- | :--- | :--- |
| **`RENAME`** | Prompts for a new template name *(up to **80 characters**)* and updates the library immediately | Does not rename cards already placed in projects |
| **`DUPLICATE`** | Creates an independent copy named **`<name> copy`** and selects it right away | Great for branching variants before editing |
| **`DELETE`** | Asks for confirmation (`Delete this personal template?`) and removes the entry from `Custom` | Cards already created from that template remain untouched in your `.rabbitplan` files |

> [!NOTE]
> The **27 built-in templates** are read-only in the gallery—**`RENAME`**, **`DUPLICATE`**, and **`DELETE`** appear only for **`Custom`** templates. To create a personalized version of any built-in layout, insert it onto a card, edit it, and click **`✳ SAVE TEMPLATE`**.

### Local Storage, Persistence & Limits

| Property | Behavior in `V2.0.1` |
| :--- | :--- |
| **Storage Location** | Saved locally in `my-templates.json` inside your Windows application data folder (`%APPDATA%\rabbitplan-studio\my-templates.json`) |
| **Crash-Safe Saving** | Written atomically via a temporary file rename (`my-templates.json.tmp` → `my-templates.json`) to prevent corruption |
| **Offline Persistence** | Persists across app restarts and installer updates with zero internet or account dependency |
| **Template Name Limit** | Maximum **80 characters** *(leading/trailing spaces trimmed automatically)* |
| **Library Size Limit** | Up to **40 MB** total serialized library size *(no fixed limit on the number of templates; text-and-vector templates typically use only tens of kilobytes each, while large embedded raster images consume more space)* |
| **Preserved Attributes** | Exact canvas dimensions (`widthMM`, `heightMM`, pixel `width`/`height`), full object styling and stack order, layer names, locked date/time stamps, and live smart object connectors (`Straight` and `Elbow`) |
| **Empty Library State** | If no personal templates have been saved yet, the **`Custom`** tab displays: *"No personal templates yet. Save a card from the editor."* |

---

## <a id="editing-templates"></a>✏️ Editing and Personalizing Templates

Selecting a template never locks you into a rigid form. Every visual piece on a template card is a standalone object that you can select on the canvas (or in the **`LAYERS`** tab) and modify through the **Context Properties Bar**, left **Tools** rail, and right **Inspector** panels.

### Editable Template Components

| Layer Name | Found In | What You Can Customize |
| :--- | :--- | :--- |
| **`Frame`** | All 27 templates | Border color, stroke `WIDTH`, exact `W`/`H`, or symmetric margin **`INSET`** *(keeps the border evenly spaced from all four card edges)* |
| **`Header band`** | All `Street Poster` templates | `FILL` color (or `NONE` for an outlined banner), stroke `WIDTH`, height, position, or deletion |
| **`Eyebrow`**, **`Title`**, **`Subtitle`**, **`Details`**, **`Footer`** | All 27 templates | Text content, font family (14 fonts), size (`min 5`), bold (`B`), underline (`U`), alignment (`left`/`center`/`right`), **`RTL`** direction, line height (`0.5–4`), tracking, width, rotation, or deletion |
| **`Rule`** / **`Writing line`** | `Street Poster`, `Clean Grid` / `Field Notes` | Position (`X`/`Y`), length (`W`), stroke color, stroke `WIDTH`, duplication, visibility, or removal |
| **`Content area`** | All `Clean Grid` templates | Box width/height, `FILL` toggle, stroke `WIDTH`, position, or conversion into multi-box sections |
| **`Target`** / **`Status`** / **`Directory item`** | `Goal` / `Status` / `Directory` | Full text & typography editing, duplication for extra entries, or repositioning |
| **`Stage badge`** & **`Stage number`** | `Milestone`, `Phase` | Badge fill/stroke/dimensions and independent number/code text (`01`, `M2`, `P3`, `✓`) |
| **`Checkbox`** & **`Task item`** | `Task` | Checkbox fill/stroke/size *(fill solid `#111` to mark done digitally)* and task text; copy/paste pairs for longer lists |
| **`Icon / <name>`** | All 27 templates | Position, scale (drag corner handles), rotation, visibility, or replacement with any library/imported icon |

### Expanding Any Template in the Studio

- **14 Offline-Ready Fonts & RTL Support** — Switch any template textbox between 5 classic fonts (`Arial`, `Tahoma`, `Georgia`, `Times New Roman`, `Courier New`) and 9 bundled offline fonts covering Latin, Persian, Arabic, monospace, and expressive display typography (`Vazirmatn`, `DejaVu Sans`, `DejaVu Serif`, `DejaVu Sans Mono`, `Lalezar`, `Aref Ruqaa`, `Fredoka`, `Shrikhand`, `Bungee Shade`). Click **`RTL`** in the Context Bar for clean right-to-left alignment.
- **Left Tools Rail (`8` Tools)** — Add free **`TEXT`**, local **`IMAGE`** files (also via drag-and-drop), **`SHAPE`** primitives (`Rectangle`, `Circle`, `Line`, `Triangle`), extra **`FRAME`** borders, auto-incrementing **`STEP`** circles (`01`, `02`, `03`…), smart **`ARROW`** connectors (`Straight` or `Elbow` arrows that automatically follow connected objects when moved, scaled, or rotated—plus **`DRAW FREE ARROW`**), and **`DATE`** stamps (`Time`, `Persian Date`, `Gregorian Date`, `Hijri Date`). *(Note: `DATE` stamps preserve their stamped value as read-only text, though you can still reposition, rotate, or delete them.)*
- **Planboard Tags & Image Effects (`ASSETS`)** — Click or drag any of the **22** high-contrast monochrome badges (`STATUS`, `PRIORITY`, `PLANNING`, `DEVELOPMENT`, `DESIGN`, `RESEARCH`, `TESTING`, `WARNING`, `IMPORTANT`, `DONE`, `BLOCKED`, `IDEA`, `REVIEW`, `DEADLINE`, `MONEY`, `PEOPLE`, `DOCUMENTATION`, `RELEASE`, `BUG`, `RISK`, `COMMUNICATION`, `PROGRESS`) onto your card, or apply **`BLACK & WHITE`**, **`INVERT`**, and **`CLEAR FILTERS`** to selected images.
- **Icon Library (`ICONS`)** — Replace or supplement a template's default icon with **20** starter vector icons, **1,662** bundled offline Lucide icons (searchable offline), optional online Iconify search (auto-cached locally on insert), or your own imported `SVG`, `PNG`, `JPEG`, and `WebP` icons via **`IMPORT ICON`**.
- **Layer Control, Deck Numbering & Undo** — Toggle visibility (`◉`/`○`) or reorder overlapping layers (`↑`/`↓`) in **`LAYERS`**, stamp **`01 / N`** across every card in a deck with **`# PAGE NUMBERS`**, copy/cut/paste elements with <kbd>Ctrl</kbd> + <kbd>C</kbd>/<kbd>X</kbd>/<kbd>V</kbd>, and step backward or forward through up to **40** canvas states with <kbd>Ctrl</kbd> + <kbd>Z</kbd> and <kbd>Ctrl</kbd> + <kbd>Y</kbd> *(or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd>)*.

> [!TIP]
> Pasting a long document instead of filling out a single card? Open the **`MAGIC TEXT`** tab—it splits lengthy notes (including `Title`, `Subtitle`, and optional extractive highlights) into paginated, fully editable multi-card decks using your choice of **`Sections`** *(clean ruled header)* or **`Poster`** *(framed black banner)* layout.

---

## <a id="dimensions-and-scaling"></a>📐 Card Dimensions and Scaling

RabbitPlan Studio sizes every card in real physical millimeters mapped directly to **`203 DPI`**—the native dot density of standard `58 mm` mini thermal printers.

### Supported Dimensions

| Parameter | Value / Range | Pixel Equivalent (`203 DPI`) | Practical Notes |
| :--- | :--- | :--- | :--- |
| **Default Card Size** | **`48 × 80 mm`** | **`384 × 639 px`** | Matches the `384-dot` active print width of an `LX-D02` on a standard `58 mm` roll with clean index-card proportions |
| **Allowed Card Width** | **`20 – 58 mm`** | `160 – 464 px` | Configured when creating a project; fixed for all cards within that project |
| **Allowed Card Height** | **`25 – 500 mm`** | `200 – 3,996 px` | Set at project creation and adjustable anytime in the editor via **`↕ DRAG TO RESIZE LENGTH`** |
| **Thermal Print Output** | **`384 dots`** wide | `~48 mm` printable width | On `58 mm` paper rolls, keeping width at `48 mm` delivers 1:1 dot mapping without horizontal downscaling or edge clipping |

### How Templates Scale & Resize

RabbitPlan Studio handles card sizing differently depending on whether you are materializing a built-in template, inserting a saved custom template, or adjusting height inside an open project:

| Scenario | How Elements Respond | Best Practice |
| :--- | :--- | :--- |
| **Built-in template at project creation** | Layout positions and box dimensions scale to the chosen `width × height` (from a `384 × 640 px` reference grid), while font sizes and stroke widths scale uniformly by the smaller axis ratio *(minimum `1 px`)* | Prevents stretched or oversized lettering even when creating tall (`150–500 mm`) strips or compact (`30 × 50 mm`) labels |
| **`Custom` template inserted into a project** | Every saved object's horizontal (`X`, `scaleX`) and vertical (`Y`, `scaleY`) geometry scales proportionally from its saved `widthMM × heightMM` to the target project's `width × height` | For zero aspect-ratio distortion, use custom templates in projects close to their original saved dimensions—or save dedicated standard (`48 × 80 mm`) and tall (`48 × 140 mm`) variants |
| **Adding a card (`＋ NEW CARD`)** | The selected built-in or `Custom` template automatically scales to match the active project's current `width × height` | Keeps every card in a project deck uniform for multi-card batch printing |
| **Dragging `↕ DRAG TO RESIZE LENGTH`** | Updates the canvas height (`25–500 mm`) across **every card in the project** *without* stretching or moving existing objects | **Lengthening** opens clean white space at the bottom for extra checkboxes or notes. **Shortening** shows a confirmation prompt and clips objects outside the new bottom edge without deleting them—lengthen again or move objects upward to reveal them |

> [!IMPORTANT]
> Because **`↕ DRAG TO RESIZE LENGTH`** applies to all cards in the active project, remember to move bottom-anchored elements (such as `Footer`, bottom-right `Street Poster` icons, or `# PAGE NUMBERS`—which you can re-run in one click to re-anchor at the bottom) after changing card length.

---

## <a id="design-tips"></a>💡 Template Design Tips

- **Default to `48 mm` width for razor-sharp prints** — Standard `58 mm` thermal rolls leave roughly `5 mm` margins on each side (`~48 mm` / `384 dots` active width). Designing at `48 mm` maps your template pixel-for-pixel to the thermal print head.
- **Match the visual style to how you use the card** — Pick **`Street Poster`** for wall headers and single high-impact reminders, **`Clean Grid`** for repeatable desk cards and Kanban boards, and **`Field Notes`** whenever you plan to write on the printed strip with a pen.
- **Fine-tune `Field Notes` spacing in one step** — On `Task`, `Milestone`, `Phase`, `Goal`, `Status`, and `Directory` cards in `Field Notes` style, category modules sit across the ruled zone. Use the **`LAYERS`** tab to hide individual `Writing line` objects underneath a badge or nudge bottom text up a few pixels for extra breathing room.
- **Personalize the footer line** — Replace the default `KU FQUF  /  KEEP CREATING` footer with your project code, sprint week, or category tag—and run **`# PAGE NUMBERS`** last so `01 / N` sits cleanly at the bottom-right corner without colliding with long footer text.
- **Keep dark fills deliberate and balanced** — Thermal printers render strictly in monochrome (`1-bit` black and white). Crisp `#111` strokes, open white space, and compact dark accents (header bars, stage badges, Planboard Tags) print cleaner, save thermal energy, and avoid curling thin roll paper compared to giant solid-black backgrounds.
- **Boost density on colored rolls** — When printing templates on tinted or pastel thermal paper, enable **`Darker for coloured thermal paper`** in **`PRINT STUDIO`** so `1 px` `Field Notes` writing lines and small footers stay crisp and legible.
- **Keep images lean inside `Custom` templates** — Vector shapes, icons, and text keep `my-templates.json` tiny and snappy; reserve high-resolution photos for individual project cards (or `▧ PRINT IMAGE`) so your `40 MB` template library holds hundreds of reusable layouts effortlessly.
- **Build a cohesive starter kit** — Customize one card per workflow you use daily (for example, a sprint ticket, a daily focus card, a meeting note, and a checklist) and save each with **`✳ SAVE TEMPLATE`** using consistent prefixes like `Daily / Focus` or `Sprint / Task` for instant scanning in the **`Custom`** tab.

---

## <a id="related"></a>🔗 Related Documentation

| Resource | Purpose |
| :--- | :--- |
| **[Home](Home)** | Return to the RabbitPlan Studio Wiki overview and navigation hub |
| **[Installation Guide](Installation-Guide)** | Download, install, update, or uninstall RabbitPlan Studio on Windows |
| **[User Guide](User-Guide)** | Complete walkthrough of projects, canvas tools, Magic Text, PDF/image workflows, and printing |
| **[Printer Compatibility](Printer-Compatibility)** | Supported `58 mm` thermal printer models, paper sizing, and Bluetooth setup details |
| **[Troubleshooting](Troubleshooting)** | Solutions for common installation, template, connection, and print quality issues |
| **[GitHub Issues ↗&#xFE0E;](https://github.com/Odd-Planet/RabbitPlan-Studio/issues)** | Report verified bugs directly to the repository maintainers |
| **[GitHub Discussions ↗&#xFE0E;](https://github.com/Odd-Planet/RabbitPlan-Studio/discussions)** | Share custom template ideas, ask questions, and connect with the community |

---

<div align="center">
  <p>
    <img width="110" alt="rabbitplan-icon" src="https://github.com/user-attachments/assets/4d57fd00-21e1-4357-956c-05e9ffa9bc06" /><br />
    <strong>RabbitPlan Studio</strong><br />
    <em>Plan it. Print it. Keep it moving. 🐇</em>
  </p>
</div>