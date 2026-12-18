# LevelUp v1.7
Local-first productivity and research management PWA. Start with a clean workspace.

## Publish with GitHub Pages
1. Create a new repository (e.g. levelup). Upload all files in this directory to the repository root, including .nojekyll, or git push them to main.
2. Open Settings > Pages, select Deploy from a branch, main and / (root), then Save.
3. Open the Pages URL shown in Settings > Pages after deployment finishes.
4. iPhone: open the URL in Safari, use Share > Add to Home Screen. Android/desktop: use Install app / Add to Home screen when offered.

All code/assets are self-contained; no backend or external libraries are downloaded. Offline app shell is cached on first successful HTTPS visit. User data and file attachments remain in browser storage. Do not commit any private backups to GitHub. Import your previous data via Reports > Restore backup. Export backups regularly; each device/browser has independent storage.

The first-launch orientation is shown once. Open Help & install at any time. Word reports are editable; PDF reports are raster-rendered. Supported native share may require a fresh user gesture; download and attach manually if unavailable. No automatically scheduled notifications or cloud synchronization.

When releasing an update, change the version in sw.js to invalidate the old app-shell cache; do not change the localStorage or IndexedDB identifiers.

## Year in Review
Open Reports > Year in Review to generate annual slides from dated task completions, linked meetings and notebook entries. Customize the year, title, theme, scope, slides, selected highlights and reflection. Export landscape PDF slides. Data not recorded in LevelUp is not inferred; unlinked notes/meetings are excluded from totals. No private check-ins are used. The PDF is raster-rendered; editable PowerPoint export is not yet included.

## Deadline planning
Task deadline and scheduled work date are separate. A task can suggest the first weekday before or on its deadline with room under a three-task daily limit. For a project, open its overview and choose Plan my work. Optionally start from an editable step template, include existing unscheduled tasks, pick a start date, a buffer and an open-task daily capacity, preview and apply the proposed dates. Existing scheduled tasks stay unchanged. Overflow stays unscheduled; waiting-for-student tasks are excluded. Capacity is a task count, not an estimate of hours. Suggestions are local fixed rules and templates, not an AI service.

## App identity
The approved neon rising-arrow artwork is used for the standard installation icons, a padded maskable Android icon, Apple touch icon, browser favicon, app header, welcome guide and Year in Review. The underlying app features and local data identifiers are unchanged.

## V1.5: Today and Coming Up
Today combines scheduled tasks, overdue tasks/deadlines and manually selected tasks. Choose any open task using the focus picker; its original schedule and deadline stay unchanged. Unfinished tasks remain until marked complete. Coming Up is a separate home tab showing tomorrow through seven days from today. The full calendar remains available. Completed tasks continue to use the existing accomplishment history.

## V1.6 themes
Neon Galaxy and Electric Bloom are available from Appearance (desktop sidebar or mobile More). Local preference is remembered; legacy Aurora is mapped to Electric Bloom and Pastel Pop to Neon Galaxy. The artwork is included in the offline cache. All task data and focus behavior are unchanged. The daily ring counts today’s recorded completions versus those completions plus currently open personal-responsibility focus tasks. Mobile More keeps Notebook, Reports, transfers and settings accessible.

## V1.7: weekly calendar on Today
The V1.6 Home Screen appearance and Today/Coming Up controls remain. A compact Sunday-to-Saturday current-week calendar is now at the bottom of Home, with color-coded scheduled tasks, meetings and deadlines. Tap a day to expand its agenda, or Expand to see the week. Full calendar (day/week/month) remains accessible inside the expanded calendar. The five full-mode tabs are Today, Lists, Projects, Notebook and Reports; Settings is a gear. Existing data is unchanged.
