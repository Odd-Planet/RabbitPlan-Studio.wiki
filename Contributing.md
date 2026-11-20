<sub><code>◈ ODD PLANET</code> · <code>RABBITPLAN STUDIO</code> · <code>WIKI</code></sub>

# 🤝 Contributing

Thank you for your interest in contributing to **RabbitPlan Studio**! Every contribution—whether code, card templates, printer testing, bug reports, or documentation—helps make offline thermal printing better for everyone.

<kbd>ON THIS PAGE</kbd> · [Introduction](#introduction) · [Ways to Contribute](#ways-to-contribute) · [Reporting Bugs](#reporting-bugs) · [Suggesting Features](#suggesting-features) · [Finding Something to Work On](#finding-something-to-work-on) · [Development Workflow](#development-workflow) · [Pull Request Guidelines](#pull-request-guidelines) · [Testing Expectations](#testing-expectations) · [Design & Asset Contributions](#design-asset-contributions) · [Documentation](#documentation) · [Security](#security) · [Licensing](#licensing) · [Community Guidelines](#community-guidelines) · [FAQ](#faq)

---

## <a id="introduction"></a>🤝 Introduction

RabbitPlan Studio is an open-source, offline-first Windows desktop application maintained by **ODD Planet**. You **do not need to write code** to contribute—testing 58 mm thermal printers, designing templates, improving Wiki guides, and reporting reproducible bugs are just as valuable as Pull Requests.

---

## <a id="ways-to-contribute"></a>🌟 Ways to Contribute

| Area | Examples of Helpful Contributions |
| :--- | :--- |
| **Development** | Bug fixes, performance improvements, Electron/Fabric.js refinements, Playwright tests. |
| **Design & UX** | Thermal-optimized card templates, UI/UX suggestions, layout improvements. |
| **Testing** | Testing Windows 10/11 compatibility, testing 58 mm thermal printers, verifying releases. |
| **Documentation** | Fixing typos, clarifying steps, adding screenshots, translating or expanding Wiki guides. |
| **Community** | Sharing real-world workflows, helping others in Issues/Discussions, submitting printer reports. |

---

## <a id="reporting-bugs"></a>🐛 Reporting Bugs

Before opening a new bug report, please search **[GitHub Issues](https://github.com/Odd-Planet/RabbitPlan-Studio/issues)** to check if it has already been reported.

Include the following in your report:
- **Descriptive title**
- **RabbitPlan Studio version** (e.g., `V2.0.1`) and **Windows version** (e.g., Windows 11)
- **Printer model & connection** (if printing-related)
- **Expected behavior** vs. **Actual behavior**
- **Step-by-step reproduction**
- **Complete error message** and **screenshots** (remove any private project data first)

---

## <a id="suggesting-features"></a>💡 Suggesting Features

Open an issue on **[GitHub Issues](https://github.com/Odd-Planet/RabbitPlan-Studio/issues)** or start a thread in **[GitHub Discussions](https://github.com/Odd-Planet/RabbitPlan-Studio/discussions)** explaining:
- The **problem** you are trying to solve and your **current workflow**.
- Your **proposed improvement** and why it helps other users.
- Optional mockups or examples.

> [!NOTE]
> Submitting a feature request does not guarantee immediate implementation; priorities are balanced against offline-first design and maintainability.

---

## <a id="finding-something-to-work-on"></a>🔍 Finding Something to Work On

- Browse open **[GitHub Issues](https://github.com/Odd-Planet/RabbitPlan-Studio/issues)** for bug reports or enhancements.
- Check the **[Roadmap](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Roadmap)** for active priorities.
- For substantial changes, please open an issue to discuss your approach **before** writing a large amount of code.

---

## <a id="development-workflow"></a>💻 Development Contribution Workflow

See the **[Development](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Development)** Wiki page for full environment details.

1. **Fork** the repository on GitHub (if you do not have direct push access).
2. **Clone** your fork and enter the directory:
   ```bash
   git clone https://github.com/<your-username>/RabbitPlan-Studio.git
   cd RabbitPlan-Studio
   npm install
   ```
3. **Create a focused branch:**
   ```bash
   git checkout -b fix/short-description
   ```
4. **Make your changes** and test them locally with `npm start`.
5. **Run relevant automated tests** (e.g., `node tests/smoke.cjs`).
6. **Review your diff:**
   ```bash
   git diff
   ```
7. **Commit and push:**
   ```bash
   git add .
   git commit -m "Describe your change clearly"
   git push origin fix/short-description
   ```
8. **Open a Pull Request** against `Odd-Planet/RabbitPlan-Studio` (`main`).

---

## <a id="pull-request-guidelines"></a>🔀 Pull Request Guidelines

A good Pull Request should:
- Have a **clear title** and **summary of changes**.
- Reference any related issue (e.g., `Fixes #12`).
- List **what was tested** (both `tests/*.cjs` and manual `npm start` checks).
- Include **screenshots** for any UI or template changes.
- Stay **focused**—avoid bundling unrelated formatting or refactoring changes.

---

## <a id="testing-expectations"></a>🧪 Testing Expectations

Before submitting a PR, verify:
- **Automated tests:** Run relevant scripts in `tests/` (e.g., `node tests/smoke.cjs`, `node tests/template-gallery.cjs`, `node tests/thermal-quality.cjs`).
- **Manual verification:** Launch `npm start` and test startup, project save/open, card editing, and print preview.

---

## <a id="design-asset-contributions"></a>🎨 Design & Asset Contributions

- Keep UI changes consistent with RabbitPlan Studio's dark theme (`style.css`) and `384`-dot (`203 DPI`) thermal constraints.
- For any third-party icons, fonts, or assets, **explicitly state the source and license** (must be compatible with MIT). Assets with unclear usage rights cannot be accepted.

---

## <a id="documentation"></a>📚 Documentation Contributions

- Keep Wiki pages accurate against the actual `V2.0.1` source code—do not document unimplemented features.
- Use clear English, real application screenshots, working internal Wiki links, and the standard ODD Planet / RabbitPlan header and footer.

---

## <a id="security"></a>🔐 Security & Responsible Disclosure

RabbitPlan Studio currently has no `SECURITY.md` file. **Do not** post exploitable security vulnerabilities in public GitHub Issues. Instead, contact the maintainers privately via GitHub or open a minimal issue requesting a private channel.

Never include passwords, API keys, `%APPDATA%` files, or private `.rabbitplan` projects in public issues or PRs.

---

## <a id="licensing"></a>📜 Licensing & Contribution Rights

RabbitPlan Studio is released under the **MIT License** (`Copyright (c) 2026 ODD Planet`). See [LICENSE](https://github.com/Odd-Planet/RabbitPlan-Studio/blob/main/LICENSE) for full terms. By submitting a Pull Request, you agree that your contributions will be licensed under the same MIT License.

---

## <a id="community-guidelines"></a>🌍 Community Guidelines

- Be respectful, constructive, and patient.
- Provide reproducible steps and honest test results.
- Respect maintainers' and contributors' time.

---

## <a id="faq"></a>❓ Frequently Asked Questions

<details>
<summary><strong>Can I contribute without programming experience?</strong></summary>

Yes! Testing printers, reporting bugs, suggesting workflows, designing card templates, and improving Wiki documentation are all valuable contributions.

</details>

<details>
<summary><strong>Can I submit a printer compatibility report?</strong></summary>

Yes—follow the instructions in [Printer Compatibility](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Printer-Compatibility#report-your-printer) and open an Issue with your printer model, driver, and test results.

</details>

<details>
<summary><strong>Can I suggest a feature without implementing it?</strong></summary>

Yes. Open an Issue or Discussion describing the problem you want to solve and how it fits your workflow.

</details>

---

## 📚 Related Documentation

- [💻 Development](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Development)
- [🗺️ Roadmap](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Roadmap)
- [🖨️ Printer Compatibility](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Printer-Compatibility)
- [🛠️ Troubleshooting](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Troubleshooting)
- [🚀 Installation Guide](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/Installation-Guide%F0%9F%9A%80)
- [📖 User Guide](https://github.com/Odd-Planet/RabbitPlan-Studio/wiki/User-Guide%F0%9F%93%96)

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