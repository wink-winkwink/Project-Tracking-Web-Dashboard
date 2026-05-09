# ProjectTrack — Project Progress Dashboard

A clean, dark-themed web dashboard for tracking your projects — built with a single HTML file, no installation or coding knowledge required.

---

## What it does

ProjectTrack lets you manage all your projects in one place. You can:

- Add, edit, and delete projects
- Track progress with a visual progress bar (0–100%)
- Set status: Planning, In Progress, On Hold, Completed, or Overdue
- Assign priority levels: High, Medium, or Low
- Set due dates — dates highlight amber when due soon, red when past due
- Assign an owner name to each project
- Tag projects by category (e.g. `frontend`, `marketing`, `design`)
- Filter projects by status
- Search across project names, tags, and owners
- See a live summary: total projects, active, completed, and overdue counts

Your data is automatically saved in your browser's local storage, so everything persists after a page refresh or closing the tab.

---

## How to use it

### Option 1 — Open locally

Just download `index.html` and open it in any web browser (Chrome, Firefox, Safari, Edge). No internet connection needed once downloaded.

### Option 2 — Host it online (GitHub Pages)

1. Create a free account at [github.com](https://github.com)
2. Create a new **public** repository
3. Upload `index.html` to the repository
4. Go to **Settings → Pages**, set the branch to `main`, and click Save
5. Your live URL will be: `https://YOUR-USERNAME.github.io/REPO-NAME`

Share that URL with anyone — they can use the dashboard on any device, anywhere.

---

## Important: how data is saved

This dashboard uses your browser's **localStorage** to remember your projects. This means:

- ✅ Data survives page refreshes and closing the tab
- ✅ Works completely offline
- ✅ No account or login needed
- ⚠️ Data is stored in the browser you're using — not in the cloud
- ⚠️ Each visitor sees their own separate data (not shared between people)
- ⚠️ Clearing your browser history/cache will erase saved projects

If you need a shared team dashboard where everyone sees the same data, that would require a backend database (not included in this version).

---

## Built with

| Technology | Purpose |
|---|---|
| HTML / CSS / JavaScript | Everything — the entire app is one file |
| localStorage API | Saving and loading project data in the browser |
| [Syne](https://fonts.google.com/specimen/Syne) | Display / heading font |
| [DM Sans](https://fonts.google.com/specimen/DM+Sans) | Body text font |
| [DM Mono](https://fonts.google.com/specimen/DM+Mono) | Monospace font for dates and progress |
| [Tabler Icons](https://tabler.io/icons) | Icon set |

No frameworks, no build tools, no npm. Just one file.

---

## File structure

```
index.html   ← the entire app (HTML + CSS + JavaScript in one file)
README.md    ← this file
```

---

## Customising it

Since everything lives in one HTML file, you can open it in any text editor (Notepad, TextEdit, VS Code) and change things directly. Some easy tweaks:

- **Change the colour accent** — search for `#f0a840` and replace with any hex colour you like
- **Change the app name** — search for `ProjectTrack` and replace it
- **Add default projects** — find the `DEFAULT_PROJECTS` array near the bottom of the file and edit the sample entries

---

## License

Free to use and modify for personal or commercial projects.
