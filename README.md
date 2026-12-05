# ObsiFocus for Obsidian

ObsiFocus shows the tasks already in your vault in one place: inline tasks written for the [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) plugin, plus task notes like projects. Nothing gets moved or converted. Your tasks stay plain Markdown in your own notes.

> **Beta.** When you complete or edit a task, ObsiFocus changes that line in your note (only the fields you changed). Keep a backup of your vault.

## What you get

- **Five layouts:** list, board, table, calendar and timeline.
- **Views:** Today, Inbox, Flagged, Review, Logbook and People, plus Ready, Started, Due only, This Month and Done.
- **Edit in place:** click a task to change its title, status, priority, dates, repeat and tags.
- **Projects:** a project note and the tasks tagged with its tag show up together.
- **Your own lists:** build a list from rules, or put one inside any note with an `obsifocus` code block.
- **Desktop and mobile.**

## Install

ObsiFocus is installed with BRAT, a plugin for trying beta plugins.

1. **Get BRAT.** Go to Settings → Community plugins → Browse, search for **BRAT**, then click Install and Enable. (LifeHQ already includes it.)
2. **Add ObsiFocus.** Open the command palette (Cmd/Ctrl+P), run **BRAT: Plugins: Add a beta plugin for testing**, paste `https://github.com/bobbleheadjoe/obsifocus-plugin` and click **Add plugin**.
3. **Turn it on.** In Settings → Community plugins, make sure **ObsiFocus** is switched on.
4. **Open it.** Click the checklist icon in the left sidebar, or run **ObsiFocus: Open ObsiFocus** from the command palette.

BRAT keeps ObsiFocus up to date.

## Settings

- **Global filter:** only checkbox lines with this tag count as tasks. It's `#todo` by default. Set it to match the Tasks plugin's global filter, or leave it empty if you don't use one.
- **Excluded folders and files:** skipped when ObsiFocus looks for tasks. `Templates` is skipped by default.
- **Task note sources:** which folders hold task notes, like projects. Out of the box that's a `Projects` folder (notes tagged `#project`, with a `project-status` property) and a `Writing` folder, the way [LifeHQ](https://lifehq.practicalpkm.com) is set up. Add or remove folders, change the required tag, or add your own sources here.

ObsiFocus works best with the Tasks plugin installed, which handles repeating tasks and done dates.

## Good to know

- **Hand-sorted lists:** drag tasks to put a list in your own order. Any task in that list without an 🆔 gets one, written into its line, so it keeps its place when lines around it change. A repeating task keeps its place when you check it off.
- **Callouts:** tasks inside a callout or a quote (`> - [ ] …`) count, as they do for the Tasks plugin, and editing one keeps it inside.
- **Tasks queries:** ObsiFocus's own fields (🕘 block start, ⏱ duration, ⏰ alarm) show after the task's title, next to the Tasks plugin's dates, instead of inside the title. If a CSS snippet turns those dates into chips, add `.tasks-list-text > .obsifocus-field` to it so these match.

## Tasks written by older versions

ObsiFocus puts its own fields (🕘 block start, ⏱ duration, ⏰ alarm) in front of the Tasks fields, so Tasks can still read every date and repeat. Versions before 0.2.2 could put them in between, which hides the dates or the 🔁 to their left from Tasks. To fix those lines, run **ObsiFocus: Fix task fields for Obsidian Tasks** once. It shows how many lines it will change before it changes anything, and it moves only those fields. Editing a task in ObsiFocus also fixes its line.

## The app

ObsiFocus is also a native app for Mac, iPhone and iPad that reads and writes the same Markdown: [obsifocus.app](https://obsifocus.app).

## Questions

Email [support@mikeschmitz.com](mailto:support@mikeschmitz.com).
