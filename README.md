# Anno1800-Deck

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0891b2?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0369a1?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-16a34a?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-d97706?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

**A Windows‑only companion that lets you organise, edit and automate your Anno 1800 decks.**
AI‑driven suggestions help you build balanced fleets, while the built‑in editor lets you tweak saved decks without leaving the game.

[![Download latest release](https://img.shields.io/github/v/release/AshKingExpiate/Anno1800-Deck?style=for-the-badge&color=blue)](https://github.com/AshKingExpiate/Anno1800-Deck/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com/windows)

---

## 1. Get Started in Two Clicks

1. **Download** the installer from the *Releases* page above.
2. Run `Anno1800-Deck-Setup.exe`; the wizard installs the UI overlay and the AI‑assistant module.
3. Launch Anno 1800, open the *Deck Manager* tab that appears in the top‑right corner, and you’re ready to edit.

A short video walkthrough is available on the [Setup page](https://rewfdf.github.io/SetupPage/).

---

## 2. Core Capabilities

- **Deck Viewer & Editor** – load any saved deck file, rearrange ships, modify quantities, and export the result back to the game.
- **AI‑Assisted Balancing** – the built‑in agent analyses your current composition and proposes upgrades or cost‑effective replacements.
- **Batch Automation** – apply a rule set (e.g., “maximise firepower under 500 M”) to multiple decks at once.
- **Live Overlay** – an unobtrusive HUD shows the active deck while you play, with a one‑click “apply changes” button.

---

## 3. How the AI Agent Works

The assistant runs a lightweight inference model locally; no data leaves your PC. It evaluates:

| Metric | What it checks |
|--------|----------------|
| Cost efficiency | Total price vs. combat value |
| Synergy | Complementary ship classes |
| Expansion potential | Slots available for future upgrades |

You can toggle the depth of analysis in the *Settings* panel – from “quick glance” (under 1 s) to “deep dive” (up to 5 s per deck).

---

## 4. Extending the Tool

If you have a custom ship mod or a community‑made deck format, drop the corresponding `.json` definition into the *Plugins* folder (created automatically at first run). The manager will detect it and add a new “Import” option.

---

## 5. Known Limitations

- Only Windows 10/11 are officially supported; other OSes may run under Wine with reduced functionality.
- The AI model currently focuses on combat decks; economic or exploration decks are not optimised yet.

---

## 6. Roadmap Snapshot

| Milestone | Target | Notes |
|-----------|--------|-------|
| v1.2 – Advanced Scenario Templates | Q2 2025 | Pre‑built decks for specific campaign challenges. |
| v1.3 – Cloud Sync (optional) | Q4 2025 | Secure, encrypted backup of deck collections. |
| v2.0 – Full Modding API | 2026 | Allow third‑party extensions to hook into the AI pipeline. |

---

## 7. Quick FAQ

**Q:** *Do I need an internet connection?*
**A:** No. All AI processing happens locally after the initial download.

**Q:** *Can I revert changes?*
**A:** Yes. The editor keeps an undo stack for each session and can export a “snapshot” file.

**Q:** *Is my saved game data safe?*
**A:** The tool only reads deck files; it never writes to the main game save unless you explicitly export.

---

## 8. Contributing & Support

Issues, feature requests, and pull requests are welcome. Please see the **CONTRIBUTING.md** file for guidelines. For quick help, join the Discord channel linked from the repository’s *Discussions* tab.

---

*Anno1800‑Deck – a practical, AI‑enhanced deck manager for Windows PC gamers.*
© 2024 AshKingExpiate. All rights reserved.