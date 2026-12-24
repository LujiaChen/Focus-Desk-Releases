# Focus Desk Swift

> A lightweight, native SwiftUI macOS workspace for focus, planning, and tasks. 100% local-first: no account required, and everything stays on your Mac.

Focus Desk Swift (shown in the app as **Focus Desk**) puts a focus timer, a weekly plan, a Kanban task board, calendar-aware reflections, and quick notes in one calm window. There is no sign-up, no subscription, and no server. Your tasks, notes, and focus history live on your device.

**Latest release:** v1.6.0 &nbsp;·&nbsp; Apple Silicon &nbsp;·&nbsp; macOS 27.3 or later &nbsp;→&nbsp; [Download from Releases](https://github.com/LujiaChen/Focus-Desk-Releases/releases/latest)

This repository distributes pre-built installers only. Focus Desk Swift is not open source.

---

## 🆕 What's New in v1.6.0

- **Catch a thought (`⇧⌘J`):** park a distraction during a focus round, then turn it into a task, add it to Quick Notes, or discard it.
- **Close the day (`⇧⌘D`):** review what is still open and move it to tomorrow, set it aside, or drop it with Undo.
- **Recently Deleted:** restore deleted tasks and intentions for up to 90 days.
- **Honest estimates:** the task form shows how many rounds your finished tasks in that category really took.
- **Welcome back:** after 5 minutes away during a focus round, choose whether to keep or remove that time.
- **Data safety:** **Start fresh** and **Restore** now save correctly after a damaged desk file, and data written by a newer version is no longer dropped on save.

> Versions 1.5.2 and earlier discard parked thoughts if they save your desk.

> Looking for earlier changes? See all past versions on the [Releases page](https://github.com/LujiaChen/Focus-Desk-Releases/releases).

---

## ✨ Key Features

### Focus Timer

- **Three modes.** Focus, Short break, and Long break. Defaults are 25 / 5 / 15 minutes, and each length can be changed in Preferences.
- **Breaks that start on their own.** When a focus round ends, the next break begins automatically: 5 minutes, or 10 minutes after a focus round longer than 30. Turn on **Auto long break** to get your long break after every 2 to 12 focus rounds instead.
- **Session round dots.** Four dots on the timer card fill as your day's sessions add up, next to a running "sessions today" count.
- **Room to adapt.** Pause and continue, end and reset a round, skip a break, or tap **+5m** to extend a focus round (up to 180 minutes per round).
- **Task-aware rounds.** Link a round to a task, add an optional note for it, and see round progress (such as `1/3`) on the timer card.
- **Gentle cues.** A soft three-tone completion bell when a round ends, plus an optional **1-minute wind-down cue** (a single soft note, on by default) with a "Wrapping up" indicator on the card. You can also turn on a quiet, silent notification banner at the end of each round.
- **Menu bar quick controls.** While a round is running or paused, Focus Desk shows a macOS **Live Activity** in the menu bar with a live countdown. Click it for a popover with Pause/Continue, `+5m` extend (during focus), Skip (during breaks), End and reset, today's focus total, Open Focus Desk, and Quit. If Live Activities are switched off in macOS, the timer simply keeps running in the app.
- **Desktop widget & Live Activity.** Small and Medium widgets show today's focus minutes and sessions, with a weekly bar chart on Medium, and let you start, pause, or continue a round (and skip a break on Medium). Controls carry session context to avoid stale-state toggles, and per-second refreshes cache daily and weekly stats.
- **Floating Mini-Timer (`⇧⌘M`).** Pop out a compact `280pt` always-on-top mini timer window from the timer card or with `⇧⌘M` to keep your countdown, linked task, play/pause, reset, `+5m`, and skip break visible while the main window is hidden.
- **Keeps running in the background.** `⌘W` hides the window; the timer, bells, and soundscape continue until you quit with `⌘Q`.

### Offline Ambient Soundscapes

- **Four soundscapes:** Clock tick, Soft rain, Brown noise, and Soft white noise (or Off, the default).
- **Synthesized by the app itself.** No audio files, no downloads, no streaming. It works completely offline, runs on a dedicated background audio queue so playback and Pause never block the UI, and caches rendered loops locally in `~/Library/Caches/FocusDesk/AmbientAudio/` for instant replay with near-zero CPU usage.
- **Made for focus.** Sound plays while a Focus round is running and stops when you pause or take a break.
- **Its own volume.** An independent slider (10% to 100%, default 60%), separate from the bells. Use the speaker button on the timer card, or preview sounds in Preferences.

### Weekly Plan & Personal Intentions

- **This week's plan.** Keep the tasks you've chosen for the week in one card, with an "N of M complete" readout and a progress bar.
- **Pending / Completed toggle.** Switch views with live counts. Tick a task to complete it, click it to edit, hover to start a focus round on it, or remove it from the week.
- **Personal intentions.** A separate list for the things that aren't tasks. Add, tick off, rename, and delete them.
- **Weekly rhythm.** Weeks start on Monday. Each Monday your previous plan is archived to Weekly history, with a one-click option to carry unfinished items forward.

### Task Board (My Tasks)

- **Three-column Kanban board:** To do, In progress, and Done. Move cards forward with **Start task**, **Mark complete**, and **Reopen**.
- **Drag to reorder within a column.** In To do and In progress, drag a card to place it exactly where you want. Pinned cards show a pin, and right-click → **Unpin** restores automatic order. By default, To do and In progress sort into five bands—**Due / Overdue → Today → Important (High priority) → Up Next (this week or within 7 days) → Later**—so high-priority tasks stay visible instead of sinking below routine work, with ties broken by priority, this-week status, due date, planned date, and recency; Done shows newest completions first.
- **Priorities, due dates, and planned dates.** Mark tasks High, Normal, or Low priority, set a due date (overdue items are highlighted), and plan tasks for a specific day.
- **Estimated rounds.** Estimate 1 to 12 focus rounds per task and watch progress on the card (`1/3 rounds`, then `3/3 ✓`).
- **Subtasks.** Add steps to a task and tick them off right on the card (`2/4 steps`).
- **Custom categories and colors.** Start with Work, Personal, and Study, add your own with one of six tag colors, and keep up to 12 categories in total. Default categories can be removed too, as long as one remains. Existing tasks keep their original tags.
- **Search and filtering.** Search instantly (`⇧⌘F`), switch between **All / Today / This week**, and filter by category. Each column shows three cards at a glance and scrolls for the rest.
- **Right-click shortcuts.** Focus on a task, add or remove it from this week, change priority, plan it for today or tomorrow, or delete it. Deletions can be undone.
- **Tidy by default.** Completed tasks older than 30 days are cleaned up automatically. You can turn this off in Preferences → Tasks & Data.

### Capture, Review & Recovery

- **Catch a thought (`⇧⌘J`).** While a focus round is running or paused, park a distraction without leaving the timer. Between rounds, turn it into a task, add it to Quick Notes, or discard it.
- **Close the day (`⇧⌘D`).** Go through what you started, planned for today, or had due: move each item to tomorrow, set it aside, or drop it. Before 04:00 it closes the previous day.
- **Welcome back.** If you're away for 5 minutes or more during a focus round, choose afterwards whether to keep that time. Video and calls count as being there, nothing is removed unless you say so, and you can turn this off in Preferences.
- **Honest estimates.** Once you've finished five tasks in a category, the task form shows how many rounds they typically took.
- **Recently Deleted.** Bring back deleted tasks and intentions for up to 90 days.

### AI Quick Add & Reflections

- **Natural-language Quick Add.** Type one or several tasks in plain **English or Chinese**, including dates, priority, category, round counts, "this week", and steps, and Focus Desk turns them into task cards with one-click Undo. It only fills in details you actually mention.
- **Works with or without Apple Intelligence.** When Apple Intelligence is available, Quick Add uses Apple's on-device model. Otherwise a built-in parser handles common cues such as `#category`, `!high`, `@tomorrow`, `2 rounds`, and their Chinese equivalents.
- **Local reflections.** Choose **Reflect on today** (in Today's Activity) or **Summarize this week** (in Weekly history) for a short, grounded summary built from pre-summed task totals, round notes, and completed tasks, plus your calendar when you've enabled it. Ask follow-up questions (it replies in the language you ask in), copy the result as Markdown, or add it to Quick Notes.
- **On-device only.** Reflections need Apple Intelligence turned on, on a Mac that supports it. If it isn't available, Focus Desk tells you why and everything else works as normal.

### Apple Calendar Integration

Off by default. Turn it on under Preferences → Calendar. The two options are independent:

- **Log completed focus to a dedicated `Focus Desk` calendar.** Each valid focus round becomes an event named after its task, with category, outcome, focused minutes, pauses excluded, and your round note. Choose **All valid rounds (>5 min)** or **Completed rounds only**. Rounds of 5 minutes or less are never written. Deleting a focus record removes its event, and editing a note updates it.
- **Read upcoming schedule cues.** Pick which calendars to read (the Focus Desk calendar is excluded). The timer card then shows a minute-by-minute cue such as `Now:`, `Next:`, or `Free for the rest of the day`. Click it to see today's remaining events and open windows. A collapsible day schedule also appears in Today's Activity.

### Weekly History & Analytics

- **Daily focus chart.** See your daily focus minutes over a rolling **Last 7 days** window (or Monday–Sunday for any archived week).
- **Focus rhythm chart.** See your focus minutes by time of day: Night, Morning, Afternoon, and Evening.
- **Category balance.** Compare the past 7 days against the prior 7 days (or any archived week against the week before), per category, including your custom ones.
- **Week picker and archive.** Jump between This week, Last week, 2 weeks ago, and older archived weeks. Each shows completed items, focused minutes, and session count, with carry-forward and **Copy Markdown** for any week.
- **Today's Activity.** Click a stat card on the Overview (`⇧⌘A`) to explore any day of the current week across **Time**, **Tasks**, and **Sessions**. Time counts rounds over 5 minutes; sessions are rounds over 15 minutes; pauses are always excluded.
- **Editable session notes.** Add or edit a note ("What did you work on?") on any focus record, or delete a record with Undo.

### Quick Notes

- **Auto-growing ruled-paper editor** with native macOS IME support, automatic local saving as you type ("Saved on this computer"), a live character counter, and smooth vertical expansion up to 20,000 characters.
- **Markdown preview.** Flip between **Edit** and **Preview** to see all six heading levels (`#`–`######`), GitHub-style pipe tables with column alignment, merged multi-line blockquotes, GitHub Callouts (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`), nested list indentation, code blocks, dividers, and styled inline code rendered in full. Task lists (`- [ ]`) can be ticked right in Preview.

### Native Experience & Appearance

- **Bilingual interface:** Full **English** and **Simplified Chinese (简体中文)** support—pick your language on page 1 of the Welcome Tour or switch anytime in **Preferences → Appearance** with instant live preview.
- **Five built-in themes:** Classic, Slate, Mineral, Rose, and Lavender. Each follows macOS **Light and Dark** appearance automatically, and previews instantly in Preferences.
- **High Contrast support.** Turn on Increase Contrast in System Settings and the palette adapts. Reduce Motion and Reduce Transparency are respected too.
- **Accessibility.** VoiceOver labels across the timer, board, charts, and forms, with keyboard-friendly controls.
- **Siri and Shortcuts.** Ten clean user-facing actions—start focus (with an optional task title), extend an active round, pause or resume, skip a break, end a round, hear today's summary, append to Quick Notes, and add, list, or complete tasks—with internal widget intents hidden from system indexing.
- **Backup, restore, and daily snapshots.** Export your whole desk—including yearly archived focus sessions, subtasks, estimated rounds, custom categories and colors, pinned column order, theme/language/soundscape preferences, and calendar sync settings—to a backward-compatible JSON file (`⇧⌘E`) and restore backups up to 25 MB (`⌘O`). Restoring merges with your current desk, preserves Calendar events for archived sessions, and saves a disk-backed safety copy (`backups/`) first; **Preferences → Tasks & Data** also offers **Restore daily snapshot** for the past 14 days, and concurrent saves merge safely instead of overwriting.
- **Welcome Tour.** A 9-page interactive tour (starting with language selection) appears on first launch and can be replayed from the app menu or the footer.

#### Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Start / pause timer | `⌘↩` |
| Skip break | `⌘K` |
| End and reset round | `⌘R` |
| Switch to Focus / Short break / Long break | `⌘⌥1` / `⌘⌥2` / `⌘⌥3` |
| Choose a task for the round | `⌘F` |
| New task / AI Quick Add | `⌘N` / `⇧⌘N` |
| Search tasks | `⇧⌘F` |
| Floating Mini Timer | `⇧⌘M` |
| Toggle sidebar | `⌘\` |
| Overview / My tasks / Weekly history / Quick notes | `⌘1` / `⌘2` / `⌘3` / `⌘4` |
| Today's Activity | `⇧⌘A` |
| Catch a thought | `⇧⌘J` |
| Close the day | `⇧⌘D` |
| Preferences | `⌘,` |
| Export desk / Restore backup | `⇧⌘E` / `⌘O` |
| Hide window (timer keeps running) | `⌘W` |
| Quit | `⌘Q` |

---

## 📦 System Requirements & Installation

**Requirements**

- An **Apple Silicon** Mac (arm64)
- **macOS 27.3 or later**
- *Optional:* Apple Intelligence turned on, for on-device reflections and smarter Quick Add

**Install**

1. Open the [Releases page](https://github.com/LujiaChen/Focus-Desk-Releases/releases) and download **`Focus-Desk-Swift-1.6.0.dmg`** from the latest release's Assets.
2. Open the downloaded `.dmg`.
3. Drag **Focus Desk Swift.app** into the **Applications** folder.
4. Eject the disk image, then follow the First Launch Guide below the first time you open the app.

**Updating:** quit Focus Desk, download the newer `.dmg`, and drag the app into Applications to replace the old one. Your tasks, notes, and history are stored outside the app, so they stay where they are. macOS may ask you to approve the new download once, as described below.

---

## 🔓 First Launch Guide

> [!IMPORTANT]
> **macOS will block Focus Desk Swift the first time you open it. This is expected, and you only need to do this once.**
> The app is ad-hoc signed but not notarized with a paid Apple Developer ID. Because it came from a browser download, macOS Gatekeeper won't open it until you approve it. Only do this for the `.dmg` you downloaded from this repository's Releases page.

Pick whichever option you prefer.

### Option A: System Settings (no Terminal needed)

1. In **Applications**, double-click **Focus Desk Swift** once. macOS will say it can't verify the app. Dismiss the message (don't choose Move to Trash).
2. Open **System Settings → Privacy & Security**.
3. Scroll to the **Security** section, find the message about Focus Desk Swift, and click **Open Anyway**.
4. Confirm with your password or Touch ID, then click **Open**.

### Option B: One Terminal command

Paste this into Terminal, then open the app normally:

```bash
xattr -cr "/Applications/Focus Desk Swift.app"
```

This removes the quarantine flag macOS attaches to browser downloads. Use this option if you don't see **Open Anyway**, or if macOS says the app is "damaged."

Once it's approved, Focus Desk opens like any other app and starts with a short Welcome Tour.

---

## 🔒 Privacy & Feedback

Your work is yours.

- **Everything stays on your Mac.** Tasks, intentions, notes, and focus records are saved as local files in `~/Library/Application Support/FocusDesk/`. Preferences → Tasks & Data shows the exact location. Nothing is uploaded to any cloud.
- **No accounts, no tracking.** There's no sign-in, no analytics, and no telemetry.
- **AI stays on-device.** Quick Add and reflections use Apple's on-device model, and are never sent to a server.
- **Permissions only when you ask.** Calendar access and notifications are requested only when you turn those features on in Preferences.
- **One thing to know about Calendar.** If you turn on calendar logging, events are written to a `Focus Desk` calendar in Apple Calendar. Focus Desk creates it in an online calendar account such as iCloud when you have one, so Apple Calendar may sync it like any other calendar in that account. That sync is handled by Apple, not by Focus Desk. Leave the option off (the default) to keep even that on this Mac.

**Feedback.** Found a bug or have an idea? Please [open an issue](https://github.com/LujiaChen/Focus-Desk-Releases/issues). It helps to include your macOS version, the app version (1.6.0), and what you were doing. Please leave out any personal data.