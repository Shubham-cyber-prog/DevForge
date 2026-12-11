<div align="center">

# 🔨 DevForge

**Forge useful developer tools, together, in the language you love.**

An open-source, multi-language home for developer utilities, CLI tools, and automation scripts.

[![Open Source](https://img.shields.io/badge/Open%20Source-Yes-brightgreen?style=flat-square)](https://github.com/Shubham-cyber-prog/DevForge)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-blueviolet?style=flat-square)](#-how-to-contribute)
[![ECWoC](https://img.shields.io/badge/Program-ECWoC-orange?style=flat-square)](#-about-devforge)
[![License: MIT (file pending)](https://img.shields.io/badge/License-MIT%20(file%20pending)-lightgrey?style=flat-square)](#-license)
[![GitHub Issues](https://img.shields.io/github/issues/Shubham-cyber-prog/DevForge?style=flat-square)](https://github.com/Shubham-cyber-prog/DevForge/issues)
[![GitHub Stars](https://img.shields.io/github/stars/Shubham-cyber-prog/DevForge?style=flat-square)](https://github.com/Shubham-cyber-prog/DevForge/stargazers)

[About](#-about-devforge) • [Structure](#-repository-architecture) • [Tracks](#-contribution-tracks) • [Quick Start](#-quick-start) • [Contribute](#-how-to-contribute) • [Roadmap](#-roadmap)

</div>

> [!NOTE]
> **DevForge is just getting started.** No tools have been merged yet, so you can help build the very first ones.

---

## 🌟 About DevForge

Developers keep rewriting the same small helpers: formatting JSON, renaming files, cleaning up Git branches. DevForge aims to collect them in one place, as small, documented, reusable tools.

It is also a place to practise real open-source collaboration. Beginners can ship a first pull request, and experienced developers can design robust tools and help others. DevForge is associated with **ECWoC**, and contributions are open to developers at any level.

**Why take part?**

- Build something small, complete, and useful.
- Learn the fork, branch, review, and merge workflow.
- Add public work to your GitHub profile.

## ✨ Project Principles

| Principle | What it means |
| --- | --- |
| 🌍 Multi-language | TypeScript/JavaScript, Python, C++, Go, Rust, Java, Bash, and PowerShell are welcome. |
| 🧩 Modular | Each tool is self-contained in its own directory, which reduces merge conflicts. |
| 🌱 Beginner-friendly | Small, focused tools make good first contributions. |
| ♻️ Reusable | Tools should solve a general problem and document how to use them. |
| 🤝 Community-driven | Anyone can propose a tool by opening an issue. |

## 🧱 Repository Architecture

The repository currently contains only `README.md`. This is the **planned layout**; create the folders you need with your first contribution.

```text
DevForge/
├── web/src/tools/<tool-name>/    # planned: browser tools
├── python/tools/<tool-name>/     # planned: Python utilities
├── cli/tools/<tool-name>/        # planned: terminal tools
├── scripts/<tool-name>/          # planned: shell and DevOps scripts
├── .github/                      # planned: issue/PR templates and workflows
└── README.md                     # available now
```

| Directory | Purpose |
| --- | --- |
| `web/` | Interactive browser tools. The intended stack is Next.js, TypeScript, and Tailwind CSS. |
| `python/` | Python command-line utilities and automation. |
| `cli/` | Terminal tools in C++, Go, Rust, or Java. |
| `scripts/` | Bash, shell, PowerShell, and DevOps helpers. |
| `.github/` | GitHub templates and automation. |

> [!IMPORTANT]
> The web app has not been set up yet. Before starting a web tool, open an issue to agree on the shared setup with the maintainer.

## 🧭 Contribution Tracks

These are **ideas open for contribution**, not finished tools.

| Track | Directory | Ideas |
| --- | --- | --- |
| **Web Development** | `web/src/tools/` | JSON Formatter, Text Case Converter, Markdown Previewer, URL Encoder/Decoder, Color Palette Generator |
| **Python Utilities** | `python/tools/` | File Organizer, CSV Analyzer, Duplicate File Finder, Bulk File Renamer, Automation Utilities |
| **CLI Development** | `cli/tools/` | Hash Generator, System Information Tool, Text Search Utility, File Utilities |
| **Automation & DevOps** | `scripts/` | Git Cleanup, Backup Automation, Project Setup, Log Management |

Have another idea? [Propose it in an issue](https://github.com/Shubham-cyber-prog/DevForge/issues/new).

## 🚀 Quick Start

You need [Git](https://git-scm.com/downloads), a GitHub account, and the toolchain for your chosen language.

**1. [Fork the repository](https://github.com/Shubham-cyber-prog/DevForge/fork), then clone your fork**

```bash
git clone https://github.com/<your-username>/DevForge.git
cd DevForge
```

**2. Create a branch**

```bash
git checkout -b feature/file-organizer
```

**3. Create your tool's directory** (this example is a Python tool)

```bash
mkdir -p python/tools/file-organizer
```

**4. Add your code, a `README.md`, and any dependency file to that directory**

**5. Install dependencies and test from inside it**

```bash
cd python/tools/file-organizer
```

<details>
<summary><b>Commands by language</b> (use the ones that match the files you added)</summary>

| Language | Install | Test |
| --- | --- | --- |
| Python | `python -m venv .venv`, activate it, then `pip install -r requirements.txt` | `python -m unittest` |
| Node.js | `npm install` | `npm test` |
| Go | `go mod download` | `go test ./...` |
| Rust | `cargo fetch` | `cargo test` |

Activate a Python environment with `source .venv/bin/activate` (macOS/Linux) or `.venv\Scripts\Activate.ps1` (PowerShell). Skip the `pip install` step if your tool has no dependencies.

For C++, Java, and shell scripts, write the exact build and test commands in your tool's `README.md`.

</details>

**6. Commit and push** (return to the repository root first)

```bash
cd ../../..
git add python/tools/file-organizer
git status   # check that no .venv or build output is staged
git commit -m "feat(python): add file organizer"
git push -u origin feature/file-organizer
```

**7. Open a Pull Request** from your branch to `main` in `Shubham-cyber-prog/DevForge`.

## 🤝 How to Contribute

1. **Find or propose an issue.** Browse [open issues](https://github.com/Shubham-cyber-prog/DevForge/issues). If none fits, open one describing the tool, its language, and what it will do.
2. **Pick a difficulty** that matches your experience (see below).
3. **Get assigned.** Comment on the issue and wait for the maintainer to assign it before you start, to avoid duplicate work.
4. **Build a separate module** in the matching directory.
5. **Follow the guidelines** below and your language's usual style conventions.
6. **Test** normal use, invalid input, and edge cases.
7. **Submit a PR.** Explain what you built and how you tested it, and add `Closes #<issue-number>`.
8. **Address review feedback** by pushing more commits to the same branch.

## 📊 Issue Difficulty Levels

Use these levels when proposing or triaging work. The matching GitHub labels are not set up yet, so mention the level in your issue.

| Level | Suited for | Example tasks |
| --- | --- | --- |
| 🟢 `level-1-beginner` | First-time contributors | Text Case Converter, URL Encoder/Decoder, documentation fixes |
| 🟡 `level-2-intermediate` | Comfortable with a language and testing | CSV Analyzer, Duplicate File Finder, Markdown Previewer |
| 🔴 `level-3-advanced` | Design, architecture, or automation experience | Web app foundation, CI test workflows, backup automation with restore checks |

## 📏 Contribution Guidelines

- **One tool per directory**, named in `kebab-case` (for example, `hash-generator`).
- **No duplicates.** Check existing tools, issues, and PRs first.
- **Readable code** with clear names and a focused scope.
- **Documentation:** each tool's `README.md` covers purpose, requirements, installation, usage, and testing.
- **Error handling:** fail with helpful messages.
- **Safety:** tools that delete, move, or rename files should offer a preview or dry-run mode.
- **Testing:** add tests where practical, or list manual test steps.
- **Few dependencies:** add only what you need.
- **Respect the structure,** and discuss shared or cross-tool changes in an issue first.
- **No secrets** or personal data in commits.

## 👤 Project Maintainer

| Role | Name | GitHub |
| --- | --- | --- |
| Project Owner | **Shubham Nayak** | [@Shubham-cyber-prog](https://github.com/Shubham-cyber-prog) |

## 💬 Community & Support

- **Questions, bugs, and ideas:** [open an issue](https://github.com/Shubham-cyber-prog/DevForge/issues).
- **Contribution help:** start with [How to Contribute](#-how-to-contribute).
- **Taking part:** be respectful, give constructive feedback, and remember that everyone was a beginner once.

## 🔭 Roadmap

All items below are **future goals**.

- [ ] Merge the first tool in each contribution track
- [ ] Add a license file, contributing guide, and issue/PR templates
- [ ] Create difficulty labels and more beginner-friendly issues
- [ ] Add automated testing with GitHub Actions
- [ ] Improve documentation and expand the tool collection
- [ ] Support more programming languages
- [ ] Grow the contributor community

## 📄 License

DevForge is intended to be released under the **MIT License**, but the `LICENSE` file has **not been added yet**. Until it is, the MIT terms are not formally in place.

---

<div align="center">

### Build. Learn. Contribute. Together.

Every useful tool starts with someone deciding to make it. Yours could be the first one here.

⭐ [Star the project](https://github.com/Shubham-cyber-prog/DevForge) • 🍴 [Fork it](https://github.com/Shubham-cyber-prog/DevForge/fork) • 💡 [Share an idea](https://github.com/Shubham-cyber-prog/DevForge/issues/new)

</div>
