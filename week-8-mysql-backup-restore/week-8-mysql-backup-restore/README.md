# Week 8 Assignment: MySQL Database Backup and Restore

Command-line backup solutions using `mysqldump` for single-database and full-server exports, along with explanations for disaster recovery and server migration.

## Repository Structure

```text
week-8-mysql-backup-restore/
├── README.md
├── .gitignore
└── answer.sql
```

## Solutions Included in `answer.sql`

- **Question 1: Complete Single-Database Backup** — `mysqldump -u root -p sales > sales_backup.sql` with breakdown of flags and importance of regular backups.
- **Question 2: Full-Server All-Databases Backup** — `mysqldump -u root -p --all-databases > all_databases_backup.sql` with breakdown of flags and importance before server migration.

## How to Test in Your System Terminal

> **Note:** Run `mysqldump` in your operating system terminal (Command Prompt, PowerShell, Git Bash, or Linux/macOS Terminal), **not** inside the `mysql>` prompt.

1. Open your terminal and navigate to this folder.
2. Run:
   ```bash
   mysqldump -u root -p sales > sales_backup.sql
   ```
3. Enter your MySQL `root` password when prompted.
4. To back up all databases:
   ```bash
   mysqldump -u root -p --all-databases > all_databases_backup.sql
   ```
