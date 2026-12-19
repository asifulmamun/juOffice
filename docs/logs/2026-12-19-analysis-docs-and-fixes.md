> **Do not read unless needed.** Open this log only when the logs index or a task points here.

# 2026-12-19 Analysis, docs system and safe fixes

## Done
- Analysed the code and history (`docs/analysis.md`, `docs/architecture.md`, `docs/structure.md`).
- Added the docs system: `AGENTS.md` (main agent file), `CLAUDE.md` (link only), `skills/task-log-manage`, `docs/tasks`, `docs/plans`, `docs/logs` with index.
- Replaced the default Laravel README with a project README (setup steps, changelog, known issues).
- Fix `d8ff84b`: `/user/dashboard` route renamed from `dashboard` to `user.dashboard` (navbar went to a `dd()` stub; `route:cache` failed).
- Fix `d8ff84b`: removed the committed `APP_KEY` value from `.env.example`.

## Files changed
`routes/web.php`, `.env.example`, `README.md`, `AGENTS.md`, `CLAUDE.md`, `skills/task-log-manage/SKILL.md`, `docs/**`.

## Result
`php artisan test` (SQLite in memory): 25 passed. `php artisan route:cache` now succeeds.

## Open issues
Outdated Composer/npm packages with known advisories, dev packages in committed `vendor/`, PHP 7.4 handler in `.htaccess.example`, `UserController` stub. Details in `docs/analysis.md`.
