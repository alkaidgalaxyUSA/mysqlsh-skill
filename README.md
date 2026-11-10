# MySQL Shell Skill

An agent skill for operating MySQL through the official MySQL Shell (`mysqlsh`) from Windows PowerShell.

## Behavior

- Reuse an installed MySQL Shell and working database connection.
- Log in using the username and the password already saved in MySQL Shell.
- Allow SELECT queries by default; do not execute SELECT queries containing `FOR UPDATE`.
- Use `mysqlsh --result-format=json/array` for query results and preserve the outer array in memory, including for a single row.
- Require the user's exact reply `1` before executing non-SELECT operations. Any other reply rejects the pending execution.
- Queries limited to non-business system schemas require no log or Execute ID; the following logging rules apply to other executions.
- Process JSON results in memory only; do not save them to logs, exports, or other files. Final responses provide concise natural-language answers with each Execute ID, without raw JSON or log paths.
- Assign each execution attempt a random UUID and include it in the daily log for lookup. SQL requiring confirmation is still displayed for approval.
- Start each log entry with a level-five `Execute Id` heading. Save execution time and database as separate Markdown paragraphs, with complete SQL displayed in a fenced code block.

Default log location: `D:\my-notes\999.Mysqlsh Log\yyyy-MM-dd.md`.

See [the skill instructions](skills/mysql-shell/SKILL.md) for the approval rules, JSON contract, and log format.

## Status

The repository provides skill instructions and documentation. It does not yet include an execution wrapper, automatic enforcement, or an installer. The agent must perform the documented logging and approval workflow. Initializing this repository does not install the skill into an agent environment.

## Prerequisites

- MySQL Shell available as `mysqlsh` or through its full executable path.
- PowerShell on Windows.
- A working connection to the intended database, with authentication suitable for non-interactive execution.
- Write access to the log directory before SQL execution.

## Repository Layout

```text
skills/mysql-shell/SKILL.md   Agent instructions and daily log format
docs/design.md               Requirements and implementation boundaries
```

## Development

Keep skill resources under `skills/mysql-shell/` so the skill can be distributed independently. Add helper scripts only when implementing a concrete requirement. See [the design document](docs/design.md) before implementing the execution helper.

Keep documentation in English. Do not install dependencies, run project builds, or add tests without an explicit request.

## Local Data

Connection settings are embedded in the skill. When the user asks to query database `xxx`, use schema `lova-dev-xxx`.

Use ignored `local/` for private project settings. Daily execution logs belong in the configured external log directory. The ignored `runs/` directory may hold temporary execution artifacts if needed; it is not the default daily log destination.

SQL files are not globally ignored, so reusable SQL examples can be tracked. Do not commit real credentials, query outputs, or execution records.
