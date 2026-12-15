<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=230&color=0:111827,40:312E81,75:4F46E5,100:0891B2&text=StudyFlow&fontColor=FFFFFF&fontSize=76&fontAlignY=40&desc=Plan%20with%20clarity.%20Move%20with%20purpose.&descAlignY=63&descSize=17&animation=fadeIn" width="100%" alt="StudyFlow" />

### A focused weekly planner for a clearer study routine.

Arrange your study blocks, review your planned workload, and make thoughtful adjustments throughout the week.

<br />

<a href="https://armanpourheydari.github.io/study-planner-app/">
  <img src="https://img.shields.io/badge/✦_OPEN_STUDYFLOW-4F46E5?style=for-the-badge&labelColor=111827" alt="Open StudyFlow" />
</a>
&nbsp;
<a href="https://github.com/armanpourheydari/study-planner-app">
  <img src="https://img.shields.io/badge/GitHub-View_Source-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Source code" />
</a>

<br />

[🇮🇷 فارسی](README.fa.md) &nbsp; · &nbsp; **🇬🇧 English**

<br />

![Language](https://img.shields.io/badge/Language-Persian-0F766E?style=flat-square)
![Layout](https://img.shields.io/badge/Layout-RTL-0F766E?style=flat-square)
![Calendar](https://img.shields.io/badge/Calendar-Solar_Hijri-0F766E?style=flat-square)
![Storage](https://img.shields.io/badge/Storage-Local--First-0F766E?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-0F766E?style=flat-square)

<sub>Lightweight, browser-based, and usable without an account or installation.</sub>

</div>

---

## Contents

- [Overview](#-overview)
- [Features](#-features)
- [Weekly planning](#-weekly-planning)
- [Analysis and evaluation](#-analysis-and-evaluation)
- [Exports and backups](#-exports-and-backups)
- [Storage and synchronization](#-storage-and-synchronization)
- [Getting started](#-getting-started)
- [Technology](#-technology)
- [Scope and notes](#️-scope-and-notes)
- [Repository structure](#-repository-structure)
- [License](#-license)

---

## ✦ Overview

**StudyFlow** is a weekly study planner built to make scheduling, organizing study blocks, and reviewing planned workload easier.

It brings your weekly schedule, subjects, study blocks, notes, and planning insights together in one place. Arrange your week, see how time is distributed, and adjust the plan when your circumstances change.

> StudyFlow does not make study decisions for you. It helps make planning, reviewing, and adjusting your schedule simpler.

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">

### 🗓️ Weekly planner

- Plan all seven days of the week.
- Add multiple study blocks to each day.
- Set a subject, topic, duration, and optional notes.
- Rearrange blocks using **drag and drop**.
- Reorder blocks within a day or move them between days.
- Copy the previous week's plan.
- Start a new week.

    </td>
    <td width="50%" valign="top">

### 📊 Planning insights

- Review total planned study time.
- See daily study time and daily averages.
- Review time allocation by subject.
- Identify empty or lightly planned days and subjects.
- Compare the current week with the previous one.
- View daily and weekly evaluations separately.

    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### 📝 Notes and editing

- Keep short homework and reminder notes.
- Undo and redo recent changes.
- Use keyboard shortcuts:
  - `Ctrl + Z` — Undo
  - `Ctrl + Shift + Z` — Redo
- Distinguish subjects with separate colors.

    </td>
    <td width="50%" valign="top">

### 📤 Export and backup

- Export a visual image of your plan.
- Create PDF output for printing.
- Export your schedule to Excel.
- Back up your planning data.
- Restore data from a backup.
- Transfer plans manually using backup files.

    </td>
  </tr>
</table>

## 🗓️ Weekly planning

A weekly plan is made up of independent study blocks. Each block can contain:

| Field | Description |
|:--|:--|
| Subject | The subject being planned |
| Topic | The topic or lesson |
| Duration | The planned time for the block |
| Notes | Optional additional details |

Blocks are not locked to a fixed order. You can rearrange them within a day or move them to another day.

### Default subjects

The default subject list includes Persian, Arabic, Religious Studies, English, Physics, Calculus, Chemistry, Geometry, Geology, Human and Environment, Statistics and Probability, Weekly Test, and Contemporary History.

## 📈 Analysis and evaluation

StudyFlow reviews the plan from two separate perspectives:

<details>
<summary><strong>Daily evaluation</strong></summary>

Each day is evaluated using its planned study time and the applicable thresholds for regular and non-school days. Its colored indicator provides a quick view of that day's planned workload.

</details>

<details>
<summary><strong>Weekly evaluation</strong></summary>

The weekly evaluation compares the total planned workload with the weekly target. Other factors may include subject distribution, demanding days, empty days, and the overall pattern of the week.

</details>

<div align="center">

**Daily and weekly evaluations are independent systems.**  
Changing one should not unintentionally alter the colors or status of the other.

</div>

## 📤 Exports and backups

| Format | Purpose |
|:--|:--|
| **PDF** | Keep or print a weekly plan |
| **Excel** | Review and edit the schedule |
| **Image** | Quickly view or share the plan |
| **Backup file** | Save and restore planning data |

Keep backups of important plans, especially if you use StudyFlow on more than one device.

## 💾 Storage and synchronization

StudyFlow follows a **local-first** approach:

- Plans are stored in the browser on the device being used.
- No account is required for normal use.
- Data is not automatically synchronized between devices.
- Backup and restore can be used for manual transfer.
- A GitHub-based workflow with a separate private data repository is available for synchronization.

> **Important:** Clearing site data or deleting a browser profile may remove locally stored information. Keep a backup of plans you want to preserve.

## 🚀 Getting started

### Use the hosted app

Open the version published with GitHub Pages:

<div align="center">

<a href="https://armanpourheydari.github.io/study-planner-app/">
  <img src="https://img.shields.io/badge/OPEN-Launch_the_Web_App-4F46E5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch the web app" />
</a>

<sub>Hosted with GitHub Pages</sub>

</div>

### Run locally

Clone the repository:

```bash
git clone https://github.com/armanpourheydari/study-planner-app.git
cd study-planner-app
```

Then open `index.html` in a modern browser.

<details>
<summary><strong>Do I need Node.js or npm?</strong></summary>

No. The core application is browser-based. Opening the HTML file locally does not require Node.js, npm, a build process, or a dedicated backend.

</details>

## 🧩 Technology

| Technology | Purpose |
|:--|:--|
| **HTML5** | Application structure |
| **CSS3** | Interface, responsive layout, and colors |
| **Vanilla JavaScript** | Application logic and interactions |
| **IndexedDB** | Persistent planning data |
| **Local Storage** | Preferences and settings |
| **Browser APIs** | File handling, exports, and printing |

The core application does not depend on a frontend framework or bundler.

## 🧭 Design principles

- **Clarity over clutter:** Important information should be easy to scan.
- **Flexibility:** Plans should be easy to adjust as circumstances change.
- **Useful feedback:** Evaluations should support decisions, not just display numbers.
- **Data ownership:** Users should retain control of their planning data.
- **Simplicity:** A personal planning tool should not require complex setup.

## ⚠️ Scope and notes

- StudyFlow is a **planning tool**, not a definitive record of completed study.
- It does not automatically generate an optimized timetable.
- Its analysis is based on planned data and does not measure actual learning.
- Local data is tied to the browser and device.
- Cross-device synchronization depends on the GitHub workflow; it is not automatic real-time synchronization.
- Some export capabilities may depend on browser support.

## 🗂️ Repository structure

```text
study-planner-app/
├── index.html
├── README.md
├── README.fa.md
└── LICENSE
```

Additional files may exist depending on the current project version.

## 📄 License

StudyFlow is released under the **MIT License**. You are free to use, modify, and redistribute it under the terms of that license.

See [`LICENSE`](LICENSE) for the full license text.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:312E81,50:4F46E5,100:0891B2" width="100%" alt="" />

### ✦ StudyFlow

**Plan with clarity. Keep making progress.**

<br />

[🌐 Open the app](https://armanpourheydari.github.io/study-planner-app/)
&nbsp; · &nbsp;
[💻 Source code](https://github.com/armanpourheydari/study-planner-app)
&nbsp; · &nbsp;
[🇮🇷 فارسی](README.fa.md)

<sub>Made to bring more structure to every study week.</sub>

</div>
