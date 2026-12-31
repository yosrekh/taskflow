<img src="docs/banner.svg" alt="TaskFlow: Arabic-first project and task management" width="100%">

TaskFlow is a self-hosted project management app with an Arabic, right-to-left interface. Teams plan projects in phases, move tasks across a Kanban board, and discuss them in place. It runs on ordinary shared hosting: no framework, no build step, no background workers.

![Task board](docs/screenshots/board.jpg)

| Dashboard | Task details |
| :---: | :---: |
| ![Dashboard](docs/screenshots/dashboard.jpg) | ![Task details with checklist and comments](docs/screenshots/task-details.jpg) |

<sub>Screenshots use fictional demo data.</sub>

## Features

- **Kanban board** with drag and drop, priorities, due dates, overdue badges, and direct links to a task.
- **Project phases and checklists** with progress for each.
- **Comments and notifications** in a slide-over panel, limited to 10 comments per user per minute.
- **Closed registration:** an admin creates accounts with a temporary password that must be changed at first sign-in.
- **Roles:** admin and member, with ownership transfer before a member is removed.
- **Custom branding:** application name, logos and favicons for dark and light mode.

## Engineering notes

| Problem | Approach |
| --- | --- |
| Shared hosting often has no SSH for running schema changes | A migration engine with both a web page and a CLI runner, tracked in `schema_migrations` |
| Several companies on one hosting account | Each install loads its own environment file from above the web root, so databases stay separate |
| Mixed Arabic and Latin text flips emails, dates and numbers | Bidirectional isolation (`bdi`, `dir="ltr"`, tabular numbers) wherever values are shown |
| Backups and reminders without a queue | One nightly cron script: compressed dump with verification and retention, cleanup, and reminders that never repeat |
| Account security | Hashed passwords, CSRF tokens, login throttling, session ID regeneration, HttpOnly and SameSite cookies |

## Run it locally

Requires PHP 8.0+ and MySQL 5.7+ or MariaDB 10.3+.

```bash
git clone https://github.com/yosrekh/taskflow.git
cd taskflow
cp .env.example .env        # set your database credentials
mysql -u root -e "CREATE DATABASE taskflow_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"
mysql -u root taskflow_db < db/taskflow_db.sql
php bin/migrate.php --apply
php bin/create-admin.php "Admin" admin@example.com   # prints a temporary password
php -S localhost:8000
```

For cPanel hosting, cron setup and multi-company installs, see [DEPLOY.md](DEPLOY.md) (Arabic).

## Layout

```text
admin/      users, branding, migrations
bin/        CLI tools and the nightly cron
db/         base schema and migrations
includes/   authentication, configuration, navigation
projects/   project actions
tasks/      board, task panel, comments
```

<p align="center"><sub>Built by <a href="https://youssry.com">Yousry Khaled</a> · <a href="https://github.com/yosrekh">GitHub</a> · <a href="https://www.linkedin.com/in/yosrekh">LinkedIn</a></sub></p>
