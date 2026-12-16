STUDYPLANNER PRODUCTIVITY EDITION — SETUP

QUICK START
1. For a presentation, open demo.html and choose Explore the sample planner. Demo data is stored separately from your personal planner.
2. Extract this ZIP file.
3. Open the studyplanner_v2 folder.
4. Open index.html for your own planner. Use VS Code Live Server for the most reliable local preview.
5. Follow or skip the first-run tour; use Quick tour in the header to replay it later.
6. Use Reset sample data on the demo page or demo banner to restore the sample set.
7. No auto-start feature is included. Nothing is added to the Windows Startup folder.

PAGES
- demo.html: Showcase landing page with an isolated sample-data demo.
- index.html: Dashboard, task completion, subject progress, focus minutes and study streak.
- planner.html: Timetable plus smart task prioritizer.
- tasks.html: Tasks with priority, due date, and estimated minutes.
- notes.html: Upload TXT/MD/CSV, paste notes, create a local outline, save and revisit notes.
- subjects.html: Track syllabus coverage.
- timer.html: Custom focus, short break and long break timer.
- analytics.html: Subject progress, focus time, streak and coding challenge count.
- coding.html: Beginner C/Python practice with progressive hints and completion tracking.
- revision.html: Spaced repetition for weak topics.
- coach.html: Daily reflection, next-task recommendation, JSON export/import backup.

PRODUCTIVITY FEATURES
- Prioritizes pending tasks by priority and approaching/overdue deadline.
- Customizable estimates help create a session plan for available time.
- Focus minutes and streak are logged when a focus timer session completes.
- Coding challenge completion, revision topics, notes and reflections persist in browser storage.
- Export a JSON backup from Study Coach before clearing browser data or moving devices.
- Flat-color dark/light theme, responsive layout, and accessible keyboard focus styling.

AI AND FILE LIMITATIONS
This is a front-end-only project. The notes page can make a basic local outline; it is not true AI unless you configure a backend that calls an AI model. It expects POST http://127.0.0.1:8000/api/notes with JSON {"text":"...","filename":"..."} and a JSON response containing notes or summary. Do not place private API keys in browser JavaScript. PDF text extraction is not built in; paste PDF text or add a PDF parser/backend. The coding lab gives practice prompts and hints; it does not execute submitted code.

STORAGE AND PRIVACY
Data is stored locally in this browser using localStorage. It does not sync across devices. Export a backup from Study Coach to preserve data. Reset all data is available in the sidebar and requires confirmation.

NO AUTO-START
This package contains no Enable-AutoStart.bat, Disable-AutoStart.bat, Startup shortcut, or other auto-start setup. It will only open when you choose to open index.html.


COMPLAINTS & FEEDBACK
Open complaints.html from the sidebar to submit a complaint, design suggestion, accessibility issue, or feature request. In this offline/demo version, submissions are saved only in the current browser using localStorage. They are NOT transmitted to an owner/support team. To collect feedback from other users online, connect a secure backend or form service and publish the website.

PRODUCT DIRECTION
This project is designed as a flexible student planner for school, college, competitive-exam, coding, and self-learning use. Test features on desktop and mobile, keep the dashboard uncluttered, and be clear about which AI features need a real API/backend. Do not place secret API keys in browser JavaScript.
