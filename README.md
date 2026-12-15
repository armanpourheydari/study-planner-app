::: {align="center"}
`<img src="https://capsule-render.vercel.app/api?type=venom&height=220&color=0:111827,45:312E81,75:4F46E5,100:0891B2&text=StudyFlow&fontColor=FFFFFF&fontSize=76&fontAlignY=40&desc=Plan%20your%20week.%20Build%20your%20momentum.&descAlignY=63&descSize=17&animation=fadeIn" width="100%" alt="StudyFlow" />`{=html}

### A focused workspace for planning your study week.

Organize your subjects, shape your weekly workload, and review your plan
--- in one lightweight web app.

`<br />`{=html}

[![Open
StudyFlow](https://img.shields.io/badge/OPEN%20STUDYFLOW-LAUNCH%20APP-4F46E5?style=for-the-badge&labelColor=111827)](https://armanpourheydari.github.io/study-planner-app/)
[![Source
Code](https://img.shields.io/badge/GITHUB-SOURCE%20CODE-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/armanpourheydari/study-planner-app)

`<br />`{=html}

[🇮🇷 فارسی](README.fa.md) · **🇬🇧 English**

`<br />`{=html}

![Persian
RTL](https://img.shields.io/badge/Interface-Persian%20%7C%20RTL-0F766E?style=flat-square)
![Solar
Hijri](https://img.shields.io/badge/Calendar-Solar%20Hijri-0F766E?style=flat-square)
![Local
First](https://img.shields.io/badge/Storage-Local%20First-0F766E?style=flat-square)
![MIT
License](https://img.shields.io/badge/License-MIT-0F766E?style=flat-square)

**No account or installation required. Open the app and start
planning.**
:::

------------------------------------------------------------------------

## ✦ About

**StudyFlow** is a weekly study-planning application designed to make
organizing schoolwork clearer and more manageable.

It brings your weekly schedule, study blocks, subject allocation, notes,
and planning insights together in one place. The goal is simple: help
you make a realistic plan, understand how your time is distributed, and
make adjustments when the week does not go as expected.

StudyFlow is a **planner**, not a study-completion tracker. It focuses
on the structure and workload of your plan rather than claiming to
measure how much you have learned.

## ✨ Features

```{=html}
<table>
```
```{=html}
<tr>
```
```{=html}
<td width="50%" valign="top">
```
### 🗓️ Weekly planning

-   Plan all seven days of the week.
-   Add multiple study blocks to each day.
-   Set a subject, topic, duration, and optional explanation for each
    block.
-   Reorder blocks with drag and drop.
-   Move blocks between days.
-   Copy the previous week's plan.
-   Start a fresh week when needed.

```{=html}
</td>
```
```{=html}
<td width="50%" valign="top">
```
### 📊 Planning insights

-   Review total planned study time.
-   See daily and weekly study-time summaries.
-   Check average daily study time.
-   Review how time is distributed across subjects.
-   Identify days or subjects that need attention.
-   Compare the current week with the previous one.
-   View daily and weekly evaluations separately.

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td width="50%" valign="top">
```
### 📝 Notes and workflow

-   Keep short notes for homework and reminders.
-   Undo and redo recent changes.
-   Manage a subject-based weekly schedule.
-   Use distinct subject colors to scan the plan quickly.
-   Copy or reset weekly plans without rebuilding everything.

```{=html}
</td>
```
```{=html}
<td width="50%" valign="top">
```
### 📤 Export and backup

-   Export your weekly plan to Excel.
-   Create PDF and image outputs.
-   Save a backup of your planning data.
-   Restore data from a backup.
-   Use exports for printing, reviewing, or sharing.

```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</table>
```
## 🎯 Built around your weekly routine

StudyFlow includes a default set of school subjects:

  ------------------- --------------- -------------
  فارسی               عربی            دینی
  زبان خارجه          فیزیک           حسابان
  شیمی                هندسه           زمین‌شناسی
  انسان و محیط زیست   آمار و احتمال   آزمون هفتگی
  تاریخ معاصر                         
  ------------------- --------------- -------------

The subject list and the weekly schedule are intended to support a
practical school-week workflow.

## 🚀 Get started

### Use the hosted app

The simplest way to use StudyFlow is through GitHub Pages:

::: {align="center"}
[![Launch
StudyFlow](https://img.shields.io/badge/LAUNCH%20THE%20APP-Open%20in%20your%20browser-4F46E5?style=for-the-badge&logo=googlechrome&logoColor=white)](https://armanpourheydari.github.io/study-planner-app/)
:::

### Run locally

Clone the repository:

``` bash
git clone https://github.com/armanpourheydari/study-planner-app.git
cd study-planner-app
```

Then open `index.html` in a modern browser.

StudyFlow is built as a lightweight browser application. The basic local
workflow does not require Node.js, npm, a build step, or a dedicated
backend.

## 💾 Data and synchronization

StudyFlow follows a **local-first** approach.

-   Your plans are stored in the browser on the device you use.
-   You can use the app without creating an account.
-   Local data is not automatically shared between devices.
-   Use the backup and restore features to move data manually.
-   An optional GitHub-based synchronization workflow can be used with a
    separate private data repository.

**Important:** Browser data can be lost if site data is cleared or the
browser profile is removed. Keep backups of important plans.

## 🧩 Technology

StudyFlow is intentionally lightweight and uses browser-native
technologies.

  Technology                  Purpose
  --------------------------- ---------------------------------------
  HTML                        Application structure
  CSS                         Layout, responsive design, and themes
  Vanilla JavaScript          Application logic and interactions
  IndexedDB / Local Storage   Local persistence
  Browser APIs                Export, file handling, and printing

No frontend framework or bundler is required for the basic app.

## 🧭 Design principles

-   **Clarity:** Keep the weekly plan easy to scan.
-   **Flexibility:** Make it simple to rearrange a plan as priorities
    change.
-   **Useful feedback:** Separate daily evaluation from weekly
    evaluation.
-   **Ownership:** Keep planning data under the user's control.
-   **Simplicity:** Avoid unnecessary setup and infrastructure.

## ⚠️ Scope

-   StudyFlow is intended for planning and reviewing planned workload.
-   It does not automatically create an optimized timetable.
-   It is not a learning analytics system and does not measure knowledge
    retention.
-   Local data belongs to the browser profile and device unless it is
    backed up or synchronized.
-   Cross-device synchronization depends on the optional GitHub workflow
    and is not automatic.

## 📄 License

StudyFlow is released under the **MIT License**. See
[`LICENSE`](LICENSE) for the full license text.

------------------------------------------------------------------------

::: {align="center"}
`<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:312E81,50:4F46E5,100:0891B2" width="100%" alt="" />`{=html}

### ✦ StudyFlow

**Plan with purpose. Make room for progress.**

[🌐 Open the app](https://armanpourheydari.github.io/study-planner-app/)
· [💻 Source
code](https://github.com/armanpourheydari/study-planner-app) · [📄 MIT
License](LICENSE)

`<sub>`{=html}Built to bring more clarity to every study
week.`</sub>`{=html}
:::
