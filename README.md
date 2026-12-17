# StudyFlow 🎓⚡
### The AI-Powered Academic Workspace for University Students

[![Platform](https://img.shields.io/badge/Platform-Windows_10_%2F_11_(64--bit)-0078D6?style=flat&logo=windows)](https://github.com/Ahmed5422/studyflowapp/releases)
[![Version](https://img.shields.io/badge/Release-v0.2.0-blue.svg)](https://github.com/Ahmed5422/studyflowapp/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Privacy](https://img.shields.io/badge/Privacy-100%25_Local--First-emerald.svg)](#privacy--local-first-architecture)

---

## 🚀 Quick Download (Windows 64-bit)

| Package Type | Download Link | Description |
| :--- | :--- | :--- |
| **Windows Setup Installer (v0.2.0, 117.2 MB)** *(Recommended)* | [**Download StudyFlow-v0.2.0-Windows-Setup.exe**](https://github.com/Ahmed5422/studyflowapp/releases/download/v0.2.0/StudyFlow-v0.2.0-Windows-Setup.exe) | 1-click installer with desktop shortcut, Windows start menu integration, and native `.pdf` / `.pptx` file associations. Upgrades existing `v0.1.0` installs in place while preserving your notes, tabs, and API keys. |

---

## ✨ What's New in v0.2.0

- **🎓 Practical Exam Mode & Self-Test Grid**: Automatically skips blank/graphic-only slides to save tokens, extracts disease/structure topics per slide via AI, loads categorized clinical images behind the slide with **Hide Tags** self-test mode, and opens a keyboard-navigable (`←` / `→`) lightbox viewer.
- **🖼️ Instant Web Image Search (`I`)**: Select any term and press `I` (or click **Show Images**) to browse a relevance-filtered visual gallery directly inside StudyFlow.
- **🪟 Multi-Window AI Popups & Clean Explain Sessions**: Open multiple floating AI popups side-by-side simultaneously without overwriting or carrying stale follow-up threads.
- **⚙️ Editable AI Prompts**: Customize every AI system prompt (including Explain Slide and Practical Exam extraction) directly inside Settings.
- **✍️ Precision PDF Selection & AI Reliability**: Upgraded `EndOfContent` PDF text-layer selection, OpenRouter reasoning-token headroom, fast non-thinking Gemini slide extraction (`thinkingBudget: 0`), `<think>` tag cleanup, and automatic GitHub Releases fallback update checks.

---

## 🌟 What Makes StudyFlow Different?

Ordinary PDF viewers were built for office memos. **StudyFlow was built specifically for students studying complex slide decks, medicine, engineering, and law.**

### 1. 🎯 Zero-Waste Presentation Mode
- Eliminates letterboxing, black side gaps, and wasted borders.
- Slides dynamically scale edge-to-edge to fill 100% of your screen width and height.
- Focus mode (`F11`) gives you distraction-free studying with an auto-hiding study bar.

### 2. 🧠 Deep AI Quiz Customizer
- **Total Freedom in Question Counts**: Choose anywhere from 1 to 100 questions via smooth slider or direct numeric input.
- **Selective Slide Coverage**: Test yourself across the entire document, just the active slide, or a custom range (e.g. Slides 10 to 35).
- **Multiple Formats**: Toggle MCQs (4 choices), True/False, Clinical/Technical Case Vignettes, and High-Yield Distractor Traps.
- **Timed Exam Pacing**: Practice mode with instant rationales vs realistic timed board exam countdowns (e.g. 1 min/q or custom minutes).
- **NotebookLM-Style Guidance**: Inject custom focus notes or click instant high-yield chips (*Pathophysiology, Pharmacology, Formulas, Differential Diagnoses*).

### 3. 💾 PowerPoint-Style Realtime AutoSave
- Persistent real-time state tracking modeled after Microsoft 365 AutoSave.
- Every highlight, active note, reading coordinate, and open tab is saved instantly to local storage.
- Unexpected power outages or closing the app will never lose your place.
- Accidental exit guard prevents accidental closure with a confirmation prompt.

### 4. 🎴 Spaced Repetition & Flashcard Synthesizer
- Instantly transform complex lecture slides into interactive flip flashcards.
- SuperMemo SM-2 spaced repetition engine (`Again`, `Hard`, `Good`, `Easy`) schedules cards at optimal memory intervals.

### 5. 🪟 Windows 11 Native Snap & Glass Integration
- Frameless dark cinema window with native Windows 11 Snap Layout support.
- Starts maximized by default on launch for immediate productivity.
- Isolated Study Tools Suite drawer positioned cleanly below window caption controls.

---

## 💻 System Requirements

- **Operating System**: Windows 10 or Windows 11 (64-bit)
- **Processor**: Intel Core i3 / AMD Ryzen or newer
- **Memory**: 4 GB RAM minimum (8 GB recommended)
- **Storage**: ~400 MB free disk space

---

## 📦 Verification & Checksums

To verify the integrity of your download:

```powershell
Get-FileHash -Algorithm SHA256 .\StudyFlow-v0.2.0-Windows-Setup.exe
```

Expected SHA-256 (`StudyFlow-v0.2.0-Windows-Setup.exe`):
`25e0e34e4814935d047c57285a6f85e7711e34eb95286995be8ba12b86270ede`

---

## 👨‍💻 Created & Developed By

**Codocrest**  
- Main Codebase: [StudyFlow Repository](https://github.com/Ahmed5422/studyflow)  
- Official Landing Page: [StudyFlow App Repository](https://github.com/Ahmed5422/studyflowapp)

---

## 📄 License

StudyFlow is licensed under the [MIT License](https://github.com/Ahmed5422/studyflow/blob/main/LICENSE).
