# Tempo

**A full-stack task planner that helps you decide what needs your attention, how much work remains, and when to get it done.**

[Live demo](https://tempo-mu-dun.vercel.app)

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-Build%20tool-646CFF?logo=vite&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-API-000000?logo=express) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)

<!-- Add docs/screenshots/dashboard.png, then uncomment the line below. -->
<!-- ![Tempo task dashboard](docs/screenshots/dashboard.png) -->

## About

Tempo is a personal productivity application designed to go beyond traditional to-do lists. Instead of simply recording tasks and deadlines, it combines estimated effort, logged work, task dependencies and daily planning to help users manage their workload.

A key idea behind Tempo is distinguishing between work that requires the user's attention and work that is waiting on someone else. This makes it particularly useful for projects involving multiple people, sequential steps and external dependencies.

I designed and developed Tempo independently, from the user interface and planning logic to the REST API, database and deployment.

## Features

| Feature | Description |
| --- | --- |
| Task and workload management | Create, edit and organise tasks with deadlines, estimated effort and logged work. |
| Dynamic prioritisation | Use remaining effort and time until the deadline to help identify urgent tasks. |
| Sequential task stages | Break tasks into smaller steps and assign each stage to yourself or someone else. |
| Waiting and follow-ups | Separate actionable tasks from tasks awaiting input from others, with owner details and follow-up dates. |
| Automatic completion | Tasks with stages are completed when all stages are finished and reopened if a stage is marked incomplete. |
| Integrated focus timer | Run custom or preset focus sessions and log the time spent directly against a task. |
| Daily work planning | Allocate time today to future tasks without changing their estimated or completed effort. |
| Workload statistics | View required work, additional planned work and an estimated finish time for the day. |
| Calendar | Visualise deadlines and task status in a calendar view. |
| Authentication | Register and sign in to access a personal, persistent task list. |
| Responsive interface | Access Tempo on desktop and mobile devices. |

## How it works

1. **Plan:** Create a task, set a deadline and estimate the effort required.
2. **Organise:** Optionally break the task into sequential stages and specify who is responsible for each stage.
3. **Prioritise:** Identify actionable tasks and distinguish them from tasks waiting on someone else.
4. **Focus:** Start a focus session and record time spent on the task.
5. **Review:** Use the calendar and My Stats to review deadlines and plan the day's workload.

## Screenshots

<!-- Capture the screenshots described below and save them under docs/screenshots/.
     Uncomment the relevant Markdown image lines once the files exist. -->

### Task dashboard

Active tasks, effort tracking, stages and the waiting/completed task sections.

<!-- ![Task dashboard](docs/screenshots/dashboard.png) -->

### Daily planning and statistics

Required work for today, manually chosen future work and the estimated finish time.

<!-- ![Daily workload statistics](docs/screenshots/statistics.png) -->

### Work today

Allocate a specific amount of time to a future task or its current stage.

<!-- ![Work today dialog](docs/screenshots/work-today.png) -->

### Calendar

A calendar overview of deadlines and task statuses.

<!-- ![Calendar view](docs/screenshots/calendar.png) -->

### Focus timer

A focus session linked to a task, with controls to manage the session and record effort.

<!-- ![Focus timer](docs/screenshots/focus-timer.png) -->

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite, JavaScript, CSS |
| Routing | React Router |
| Calendar | FullCalendar |
| Backend | Node.js, Express |
| API | REST, JSON |
| Database | PostgreSQL (Neon) |
| Authentication | JWT-based authentication using HTTP-only cookies |
| Frontend hosting | Vercel |
| Backend hosting | Render |
| Version control | Git, GitHub |

## Architecture

```mermaid
flowchart LR
    U[User] --> F[React frontend - Vercel]
    F <-->|REST API / JSON| B[Express backend - Render]
    B <-->|SQL| D[(PostgreSQL - Neon)]
```

The React frontend manages the interface and application state. The Express backend handles authentication, task operations, stage management and daily allocations. PostgreSQL stores user accounts and their associated planning data.

### Core data model

```mermaid
erDiagram
    USERS ||--o{ TASKS : owns
    TASKS ||--o{ TASK_STAGES : contains
    USERS ||--o{ DAILY_ALLOCATIONS : plans
    TASKS ||--o{ DAILY_ALLOCATIONS : receives
    TASK_STAGES o|--o{ DAILY_ALLOCATIONS : optionally_targets
```

- `users` — user accounts.
- `tasks` — task titles, deadlines, effort estimates, logged effort and completion status.
- `task_stages` — ordered steps, ownership, completion and follow-up dates.
- `daily_allocations` — work planned for a specific date, optionally associated with a stage.

## Project structure

```text
Tempo/
├── public/              # Public static files
├── server/              # Express backend
├── src/                 # React frontend
│   ├── Components/      # React components
│   ├── assets/          # Frontend assets
│   ├── App.jsx          # Main application
│   ├── App.css
│   ├── AuthPages.css
│   ├── HomePage.css
│   ├── index.css
│   └── main.jsx         # React entry point
├── docs/                # Documentation (add this folder)
│   └── screenshots/     # README screenshots
└── README.md
```

## Running locally

### Prerequisites

- Node.js and npm
- A PostgreSQL database (local or hosted)
- Git

Clone the repository and open its root directory. The Vite frontend is located at the repository root, and the backend is in `server/`.

Install frontend dependencies from the repository root:

```bash
npm install
```

Install backend dependencies from `server/` (assuming it has its own `package.json`):

```bash
cd server
npm install
cd ..
```

Configure the backend with its PostgreSQL connection string, JWT secret and allowed frontend origin, using the environment variable names defined in the backend source code. Initialise the database with the required tables and relationships.

In the frontend environment file at the repository root, configure the API URL to point to your local backend:

```dotenv
VITE_API_URL=http://localhost:3000
```

Replace the port with the one used by your backend.

Start the Express server from the backend directory, if `index.js` is its entry point:

```bash
cd server
node index.js
```

In a separate terminal, from the repository root, start the Vite frontend:

```bash
npm run dev
```

Open the local URL printed by Vite. Keep credentials and database secrets out of version control. Local authentication may require development-specific cookie and CORS settings.

## Potential improvements

- Compare daily planned effort with actual time spent.
- Introduce recurring tasks and reminders.
- Provide historical productivity statistics and workload trends.
- Expand daily planning with editable allocations and more flexible time selection.

## Author

Developed by Kiran Dinesh.
