# StudyFlow — SWYNEX Final App Project

A mobile-responsive student productivity planner built with HTML, CSS and vanilla JavaScript. No framework, backend, or dependencies.

## Features
Home dashboard; task creation, editing, completion and deletion; title validation; search and priority/status filters; empty states; study session scheduling; progress statistics; editable profile. Browser localStorage retains tasks, sessions and profile on the same browser and origin.

## Setup
1. Extract the ZIP.
2. Open `index.html` in Chrome or Edge. For reliable local storage, optionally serve the folder using `python -m http.server 8000` and open `http://localhost:8000`.
3. No installation or build step is required.

## Short demo
Open Home to see task counts. Navigate to Tasks and try saving an empty title, then create a task with a subject, priority and deadline. Search for it, edit it and mark it complete. Open Progress to see the updated completion rate. Add a study session in Schedule, edit the profile and refresh to check persistence. Delete the demo task after confirming the prompt.

## Screenshots
Capture actual app screens after running the project and place them in `screenshots/` as `home.png`, `tasks.png`, `schedule.png`, and `progress.png`. Browser capture was blocked in the preparation environment; these images must be added before submission.

## Deployment
Create a public GitHub repository named `SWYNEX-Final-App-Project`. Upload the extracted files and screenshots folder, then enable GitHub Pages under Settings → Pages → Deploy from a branch → main → / (root).

## Limitations
Data is local to the browser, not synchronized across devices. No authentication or server-side database. Browser interaction tests must be completed locally before submission.
