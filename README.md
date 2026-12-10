<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=220&color=0:172554,45:4338CA,100:0891B2&text=StudyFlow&fontColor=FFFFFF&fontSize=72&fontAlignY=42&desc=Plan%20your%20week.%20Own%20your%20progress.&descAlignY=62&descSize=18&animation=fadeIn" width="100%" alt="StudyFlow — Plan your week. Own your progress." />

<br />

### Your week, thoughtfully planned.

A clean, local-first study planner built to make weekly planning feel clear, flexible, and rewarding.

<br />

<a href="#-overview"><img src="https://img.shields.io/badge/FOCUS-Weekly%20Planning-4F46E5?style=for-the-badge&labelColor=111827" alt="Weekly planning" /></a>
<a href="#-privacy--data"><img src="https://img.shields.io/badge/DATA-Stays%20On%20Your%20Device-0891B2?style=for-the-badge&labelColor=111827" alt="Local data" /></a>
<a href="#-technology"><img src="https://img.shields.io/badge/STACK-Vanilla%20Web-0F766E?style=for-the-badge&labelColor=111827" alt="Vanilla web" /></a>

<br /><br />

**Persian interface** &nbsp;·&nbsp; **RTL layout** &nbsp;·&nbsp; **Solar Hijri calendar** &nbsp;·&nbsp; **Single-file app**

<br />

[Features](#-features) &nbsp; • &nbsp; [Get started](#-getting-started) &nbsp; • &nbsp; [How it works](#-how-it-works) &nbsp; • &nbsp; [Privacy](#-privacy--data) &nbsp; • &nbsp; [Technology](#-technology)

</div>

---

## 🎯 Overview

**StudyFlow** is a weekly study planner designed to turn scattered tasks and good intentions into a practical plan.

Build your week one study block at a time. Arrange sessions across seven days, set a target duration, keep track of planned practice questions, and use the built-in insights to understand how your time is distributed.

No account. No complicated setup. No unnecessary workflow.

Just your plan, your priorities, and a clearer view of the week ahead.

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🗓️ Weekly planner
- Organize your schedule from **Saturday to Friday**.
- Add, edit, and remove study blocks.
- Set a subject, topic, duration, and test count.
- Add optional notes to each study block.
- Drag and drop blocks to rearrange your week.
- Move a block between days.
- Repeat a new block across multiple days.
- Mark a day as a rest day.

</td>
<td width="50%" valign="top">

### 📊 Weekly insights
- See your total planned study time.
- Track the number of planned blocks and tests.
- Compare study time across days and subjects.
- Spot subjects with no scheduled time.
- Review daily workload and subject balance.
- Get a weekly insight card with practical observations.
- Explore your recent study activity in the calendar.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎨 Personal workspace
- Choose from **five visual themes**:
  - School
  - Light
  - Dark
  - Space
  - Glass
- Save your name and grade.
- Use the responsive interface on desktop and mobile.
- Keep weekly notes and homework in one place.
- Get suggested topics based on previously entered topics.

</td>
<td width="50%" valign="top">

### 🧰 Control & recovery
- Undo and redo changes.
- Automatically save weekly plans.
- Create a backup of all saved weeks.
- Restore a complete backup.
- Import a single week from a backup.
- Recover from an available automatic snapshot.
- Copy last week's plan to get started faster.

</td>
</tr>
</table>

### 📤 Reports that are ready to share

| Format | What you get |
|:--|:--|
| 📄 **PDF** | A print-ready weekly plan and analysis report |
| 📊 **Excel** | An editable workbook with the schedule and analysis |
| 🖼️ **PNG** | A high-resolution image of your weekly schedule |
| ✦ **Weekly card** | A compact visual summary of the week |
| 🗂️ **Backup** | A JSON file containing your saved weeks |

> **Small detail, big convenience:** In supported browsers, you can choose a folder where exported reports should be saved.

## 🚀 Getting started

StudyFlow is intentionally simple to run. The application is packaged in a single HTML file.

### Option 1 — Download

1. Download `index.html` from this repository.
2. Open it with a modern web browser.
3. Start planning your week.

### Option 2 — Clone the repository

```bash
git clone <your-repository-url>
cd <repository-folder>
```

Replace the placeholders with your repository URL and folder name, then open `index.html` in your browser.

<details>
<summary><strong>💡 Do I need Node.js, npm, or a local server?</strong></summary>

No. StudyFlow does not require a package manager, build process, backend, or installation wizard. A modern browser is enough.

</details>

## 🧭 How it works

<table>
<tr>
<td align="center" width="25%">
<h3>01</h3>
📝
<br /><strong>Plan</strong>
<br /><sub>Add subjects, topics, and time targets.</sub>
</td>
<td align="center" width="25%">
<h3>02</h3>
↔️
<br /><strong>Arrange</strong>
<br /><sub>Move study blocks until your week makes sense.</sub>
</td>
<td align="center" width="25%">
<h3>03</h3>
📈
<br /><strong>Review</strong>
<br /><sub>Understand your planned workload and balance.</sub>
</td>
<td align="center" width="25%">
<h3>04</h3>
📤
<br /><strong>Share</strong>
<br /><sub>Export a report or keep a backup.</sub>
</td>
</tr>
</table>

## 🧠 Built-in subjects

StudyFlow comes with a set of default school subjects:

| | Subject | | Subject |
|:--:|:--|:--:|:--|
| 📘 | فارسی | 📐 | هندسه |
| 📗 | عربی | ⚗️ | شیمی |
| 📙 | دینی | 📊 | آمار و احتمال |
| 🌐 | زبان خارجه | 🌍 | زمین‌شناسی |
| ⚡ | فیزیک | 🌱 | انسان و محیط زیست |
| ∫ | حسابان | 📝 | آزمون هفتگی |
| 🏛️ | تاریخ معاصر | | |

## ⌨️ Keyboard shortcuts

| Shortcut | Action |
|:--|:--|
| `Ctrl + Z` | Undo |
| `Ctrl + Shift + Z` | Redo |
| `Ctrl + Y` | Redo |

## 🔐 Privacy & data

StudyFlow is built around local data storage.

- **Weekly plans** are stored in the browser's IndexedDB database.
- **Preferences and profile details**—such as the selected theme, name, and grade—are stored in browser local storage.
- No account or remote database is required to use the planner.
- Your data is tied to the browser profile and device where it was created.
- Plans are **not automatically synchronized** between devices.
- Clearing browser data may erase your saved plans and preferences.

### 🛟 Keep your plans safe

Use **More → Save backup** regularly. The backup contains your saved weeks and can be restored later or used to move your plans to another device.

An automatic recovery snapshot is also maintained by the app. It is a safety net—not a replacement for keeping your own backup file.

## 🧱 Technology

StudyFlow uses browser-native technologies and keeps its implementation lightweight.

| Technology | Purpose |
|:--|:--|
| **HTML5** | Structure and interface |
| **CSS3** | Layout, responsive behavior, and themes |
| **Vanilla JavaScript** | Application logic and interactions |
| **IndexedDB** | Persistent storage for weekly plans |
| **Local Storage** | Preferences and student details |
| **Canvas API** | PNG schedule and weekly-card generation |
| **Browser Print API** | Print and PDF workflow |
| **File / Blob APIs** | Backup and report generation |

There is no frontend framework, bundler, or backend service.

## 🌱 Design philosophy

StudyFlow is guided by a few simple principles:

- **Clarity first.** A planner should make the week easier to understand, not harder to manage.
- **Flexible by design.** Plans change. Rearranging them should be effortless.
- **Useful feedback.** Insights should reveal workload patterns without pretending to measure actual learning.
- **Local ownership.** Your plan should remain accessible without requiring an account.
- **Lightweight technology.** A practical tool does not need a complicated stack.

## ⚠️ Current scope & limitations

- StudyFlow helps you **plan** study sessions; it does not verify that they were completed.
- It does not automatically generate an optimized timetable.
- It does not include cloud synchronization or real-time collaboration.
- Data is stored per browser profile and device. Use backup and restore to transfer it.
- Folder selection for exported reports depends on browser support for the File System Access API.
- The interface uses the Vazirmatn web font when available and falls back to system fonts if it cannot be loaded.

## 🗺️ Project structure

```text
StudyFlow/
└── index.html     # Complete application: markup, styles, and JavaScript
```

The single-file structure is deliberate: it keeps the app portable, easy to run, and straightforward to maintain.

## 📄 License

No open-source license has been added to this repository yet. Until a license is included, all rights are reserved by default; please do not assume that the code is licensed for reuse or redistribution.

---

<div align="center">

### ✦ StudyFlow

**Make a plan. Make it yours.**

<sub>Built to make every week a little more intentional.</sub>

<br /><br />

[⬆ Back to top](#studyflow)

</div>
