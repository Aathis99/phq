# Repository Rules — PHQ-9 Student Support System (`Aathis99/phq`)

## Code-Logic Guardrail (Highest Priority)

Keep all application code logic untouched (`app/`, `public/`, `nginx/`, `db/`, `schema.sql`, `Dockerfile`, `docker-compose.yml`) until the user explicitly instructs a code or logic change.

- **Default mode is read-only on application code:** inspect, explain, plan, write docs, or manage agent configs/skills, and propose code edits before changing any logic file.
- **Only edit application code** when the user directly asks to implement, fix, or refactor that code.
- This rule overrides any skill or default workflow that suggests opportunistic refactoring or unrequested edits.

## Project Context

Read [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) whenever working on architecture, target server compatibility (Ubuntu 24.04, Nginx 1.28, PHP 8.4, MariaDB 10.11), Docker setup, database schema (`sesa_db`), or deployment/sync workflows.

## Environment & Sync Workflow

- **Source of truth:** GitHub repository `Aathis99/phq` stays aligned across Git, the user's local Windows folder (`D:\`), and the production server (managed via VS Code Remote-SSH and WinSCP).
- **Remote VM boundary:** Cloud/remote agent sessions run in an isolated Linux VM and cannot access the user's Windows `D:\` drive, local WinSCP, or VS Code Remote-SSH sessions directly. Sync file changes through GitHub (`commit`/`push`/`pull`) and give the user runnable commands for local/server-side inspection.

## Skills

Workspace skills live in `.agents/skills/` (57 skills from `karpathy-guidelines`, `mattpocock/skills`, `obra/superpowers`, `ponytail`, and `ui-ux-pro-max-skill`). Apply relevant skills when performing tasks, while always obeying the Code-Logic Guardrail above.
