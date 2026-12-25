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

## Domain & Authentication Rule (User Roles)

- **Only the district psychologist logs in (`นักจิตวิทยาประจำเขต`):** Authentication (`login.php` / `users` table) is strictly for the district school psychologist / system admin side. **Students NEVER have login accounts (`ไม่มีนักเรียน Login`)**.
- **Public / No-login access:** Students (`นักเรียน`) and the general public (`บุคคลทั่วไป`) only access the public PHQ-9 assessment form (`public/index.php`) and the statistical overview dashboard (`public/graphs/dashboard.php`) without logging in.
- Keep this rule consistent across all explanations, study guides, documentation, and slides/report reviews.

## Explanation & Study-Guide Style

When explaining project files, reviewing code, or preparing exam/presentation notes:

- **Start with an easy plain-Thai overview:** summarize what the file/feature does as a whole in plain spoken Thai before showing code.
- **Group connected files into end-to-end flows:** organize notes by connected workflows (*เริ่มที่ไหน → ไฟล์นี้ทำงานอย่างไร → ส่งต่อไปไฟล์ไหน → จบยังไง*) so the user can present smoothly during the defense.
- **Cite exact file names and line numbers:** for every important SQL query and core PHP/JS logic snippet, explicitly state which file and line range it comes from (`path/file.php` บรรทัด X–Y) and explain how each part works simply.
- **Teach stack fundamentals with real project examples:** clearly explain PHP syntax, OOP/Singleton, PDO (Prepared Statements, Fetch modes, Transactions), SQL commands, and Bootstrap 5 classes using simple examples drawn directly from this repository.
