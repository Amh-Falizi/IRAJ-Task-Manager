# IRAJ Task Manager

A self-hosted task manager for software teams. Plan milestones, run a Kanban board, see what is blocking what, and create Git branches from the tasks themselves.

![Kanban board with four columns, showing priorities, milestones, due dates and blocked tasks](docs/images/board.png)

## Features

- **Kanban board:** drag tasks between columns, add your own columns, and filter by person, priority or status.
- **Dependencies:** mark which tasks block others, then see them on the board, in a graph and on a timeline.
- **Planning:** group tasks into milestones and follow their progress on a roadmap.
- **GitHub and GitLab:** create branches and pull or merge requests from a task. With webhooks set up, merging one moves its task to Done.
- **Roles and permissions:** nine built-in roles, from Super Admin to Viewer, plus custom roles.
- **Sign-in:** email and password, Google, GitHub or GitLab.
- **Documents:** write project notes and specs in Markdown.
- **Backups:** export and restore the whole workspace as JSON.

| Dashboard | Dependency graph |
| :---: | :---: |
| ![Dashboard with task totals, assigned tasks and a status chart](docs/images/dashboard.png) | ![Graph of tasks connected by their dependencies](docs/images/graph.png) |

![Planning page with a roadmap and milestone progress](docs/images/planning.png)

*Screenshots use sample data.*

## Tech stack

| Part | Built with |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS |
| Charts and graphs | D3, React Flow, Dagre, Recharts |
| Backend | Node.js, Express |
| Database | SQLite by default, PostgreSQL optional |

## Run it locally

You need Node.js 22.19 or newer.

```bash
npm install
npm run dev
```

Open http://localhost:3000 and create an account. The first account becomes the Super Admin.

No configuration is needed: data is saved to `database.sqlite` in the project folder. To use PostgreSQL, Google, GitHub or GitLab sign-in, or email, copy `.env.example` to `.env` and fill in the parts you need.

## Run it in production

Copy `.env.example` to `.env` and set these three values. The app will not start in production without them.

| Variable | What it is |
| --- | --- |
| `SECRET_KEY` | Signs login sessions. At least 16 characters. |
| `TOKEN_ENCRYPTION_KEY` | Encrypts saved Git access tokens. At least 16 characters, and different from `SECRET_KEY`. |
| `APP_URL` | The full address of your site, such as `https://tasks.example.com`. |

Run this once for each key to generate a random value:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**With Docker**, which includes PostgreSQL. Change `POSTGRES_PASSWORD` in `.env` first.

```bash
docker compose up -d --build
```

**Without Docker:**

```bash
npm run build
npm start
```

## Tests

```bash
npm test       # run the tests
npm run lint   # check the types
```

The tests cover tasks and dependencies, role permissions, OAuth sign-up rules, webhook signatures, and backup and restore.

## Database commands

These work on the local SQLite database.

```bash
npm run db-cli stats                                # show table sizes
npm run db-cli backup                               # save a copy to ./backups
npm run db-cli export-json ./backups/export.json    # export everything as JSON
npm run db-cli import-json ./backups/export.json    # replace all data with an export
```

## Documentation

1. [Getting started and sign-in](docs/01-getting-started.md)
2. [Projects and boards](docs/02-project-and-board-management.md)
3. [Planning, timeline and task graph](docs/03-planning-and-visualizations.md)
4. [Git and branches](docs/04-git-and-branch-management.md)
5. [Documents](docs/05-documents-and-wiki.md)
6. [Calendar and workload](docs/06-calendar-and-workload.md)
7. [Teams and users](docs/07-team-and-user-administration.md)
8. [Database and backups](docs/08-database-and-backups.md)

## License

Proprietary and closed source. Copyright (c) 2026 Amir Hossein Falizi. All rights reserved.
