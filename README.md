# KIVORA — Project & Productivity Workspace (Demo)

A responsive SaaS-style workspace prototype featuring a demo sign-in, team workspace, project and task management, calendar scheduling, analytics, AI feature demonstrations, file hub, notifications and subscription pricing page.

## Run locally

1. Extract the ZIP.
2. Open the `KIVORA_Project_03` folder in VS Code.
3. Open `index.html` with Live Server (or open it directly in a modern browser).
4. Sign in using the demo credentials below.

### Demo credentials

- Email: `demo@kivora.app`
- Password: `kivora123`

Sign-in is simulated in the browser. It is not secure production authentication.

## Included features

- Overview dashboard with workspace statistics, shared-workspace highlight, project progress, focus tasks and activity.
- Six sample projects with project search and the ability to create/delete projects.
- Task manager with priority, due date, filters, search, completion and friendly status choices.
- Calendar showing task deadlines and custom events/reminders. Select a date to view its schedule; use **Add event** to create a meeting, milestone or reminder with an optional time and note. Events can be removed from the selected-day schedule.
- Team workspace seeded with Harini (Project Lead & Product Designer), Joy (UI/UX Designer), Madhunisha (Frontend Developer), Arti (Research & Content Lead), Aravind (Backend Developer) and Cherry (QA & Testing Lead).
- Analytics and CSV task report export.
- KIVORA AI demo: local text extraction/heuristic document summary and template-based task suggestions. These are not connected to an AI model/API.
- File hub demo stores file names and metadata only; it does not upload files to cloud storage.
- Notification centre with local demo notifications.
- Plan-focused pricing page with expanded feature lists, clearer plan positioning, highlighted Scale recommendation, monthly/yearly billing toggle and plan selection demo. Prices are fictional and no payment gateway is connected.
- Light/dark appearance and browser LocalStorage persistence.

## Calendar guide

- Blue dot: a task has a due date on that day.
- Green dot: a calendar event or reminder is scheduled.
- Select a date to see its tasks and events below the calendar.
- Select **Add event** (or **Add to this date**) to create a meeting, milestone or reminder. Choose a date and optionally enter a time and note.
- Tasks added from the task manager also appear on the calendar when they have a due date.

## Demo limitations

This is a front-end learning prototype. Data is stored in the current browser using LocalStorage. Login, team collaboration, notifications and AI are demonstration features; they do not provide secure multi-user accounts, server synchronisation, push notifications or live AI inference. Do not enter sensitive information.

## Original InternCircle Task 03 requirements

The pricing page retains the responsive pricing cards, monthly/yearly JavaScript billing toggle, CSS hover transitions/transforms, and Popular / Best Value ribbons.
