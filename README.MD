# FitStreak — Fitness and Activity Tracker

A browser-based activity tracker for recording movement, understanding activity patterns, and working toward a weekly active-minutes goal.

## Six required features
1. Add entries: date, activity, positive whole-number minutes, and energy-after rating (1–5); future and invalid dates are rejected.
2. Saved history: records persist in browser LocalStorage and display newest first.
3. Edit and delete: update or remove any saved record.
4. Filter/search: search activity/date, filter by activity type, and select a date range.
5. Goal and dashboard: set a weekly goal; view last-seven-days total, activity-type chart, active days, and progress bar.
6. Smart alerts: three-day inactivity reminder and remaining minutes to weekly goal.

## Run locally
Open `index.html` in a modern browser, or open this folder in VS Code and use Live Server.

## Data storage
Records are stored in LocalStorage in the current browser on the current device. They remain after refresh but are not synced to other devices. Use fictional/sample data for demos and do not enter other people's personal details.

## Tools used
- ChatGPT — planning and AI assistance with code drafting
- Visual Studio Code — code editor
- HTML5, CSS3, JavaScript — application
- Browser LocalStorage — local data persistence
- No external JavaScript libraries or backend required

Update this list if you use any additional app builders, libraries, hosting services, or tools.

## Testing checklist
- Add a valid activity; check totals, chart, history, and alerts.
- Test blank fields, zero, negative, decimal, over-1440 minutes, future dates, and invalid values.
- Refresh and confirm saved records remain.
- Edit and delete records; verify dashboard updates.
- Test search, category, and date-range filters.
- Change the weekly goal; verify progress and alert update.
- Test three-day inactivity with sample dates.
- Check the layout on desktop and a narrow mobile screen.

## Submission preparation
Publish the project as a public GitHub repository, deploy the static site to a public host, add screenshots, and record a 2–3 minute explanation video demonstrating all six features.