# AGENTS.md

Main instructions for any AI agent (Claude, Codex, Copilot and others) working on **juOffice**.
`CLAUDE.md` only points here. Keep this file as the single source of agent rules.

## Project in one paragraph

juOffice is a Laravel 10 web app (PHP 8.1+) built on the Laravel Breeze starter kit
(Blade + Tailwind + Alpine, Vite). Today it has registration, login, password reset,
email verification, profile edit/delete, a `role` column on `users`, and the start of a
`/user` route group with its own layout. The rest of the "office" features were never
built. Read [docs/analysis.md](docs/analysis.md) before changing code.

## Where things are

| What | Where |
|---|---|
| Analysis of the code, bugs, risks | [docs/analysis.md](docs/analysis.md) |
| How the app is built (request flow, auth, layouts) | [docs/architecture.md](docs/architecture.md) |
| Full file tree | [docs/structure.md](docs/structure.md) |
| Open tasks | [docs/tasks/index.md](docs/tasks/index.md) |
| Plans | [docs/plans/index.md](docs/plans/index.md) |
| Finished work (release log) | [docs/logs/index.md](docs/logs/index.md) (read only when needed) |
| Agent skills | [skills/](skills/) |

## Docs convention: tasks, plans and logs (the "release log")

How it works:

1. **Plans** go in `docs/plans/` (one file per plan, listed in `docs/plans/index.md`).
2. **Tasks** go in `docs/tasks/` (one file per task `T-XXX-slug.md`, listed in
   `docs/tasks/index.md` with a status). Prepare backend and frontend tasks before work starts.
3. When a task is **finished**, it becomes a **log**: write `docs/logs/YYYY-MM-DD-slug.md`
   (what was done, files changed, commit refs, result, open issues) and add a row to
   `docs/logs/index.md`. Mark the task `done` in the tasks index.
4. Every log file **and** the logs index start with a
   "Do not read unless needed" header.

Why:

- **Tasks and plans in one place** let any agent or person pick up the work without
  asking what is going on.
- **Logs are the release history.** They record what changed and why, so later work does
  not repeat or undo it.
- **The "do not read" header saves tokens.** Logs grow forever. Agents should not load
  them at the start of every session; they open the index, and then a single log only
  when a task or question points to it.

Rule for future agents: **keep the log going.** Every finished task gets a log entry and
an index row, in the same change as the work. Follow [skills/task-log-manage](skills/task-log-manage/SKILL.md).

## Working rules

- Small, safe changes. Do not change behaviour that is not part of the task.
- Never commit `.env` or real keys. `.env.example` keeps `APP_KEY=` empty.
- `vendor/` and `public/build/` are committed on purpose (shared hosting without
  Composer/Node). If you change PHP or JS dependencies, rebuild and commit them together:
  `composer install --no-dev -o` for a deploy, `npm run build` for assets.
- Route names must stay unique (`php artisan route:cache` must succeed).
- Run the tests before you commit: `php artisan test`
  (set `DB_CONNECTION=sqlite` and `DB_DATABASE=:memory:` if no MySQL is running).
- Commit identity: `asifulmamun <asifulmamun@gmail.com>`.
