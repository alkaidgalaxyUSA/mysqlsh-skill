# MySQL Shell Skill

An agent skill for operating MySQL through the official MySQL Shell (`mysqlsh`) from Windows PowerShell.

## Behavior

- Reuse an installed MySQL Shell and working database connection.
- Log in using the username and the password already saved in MySQL Shell.
- Allow SELECT queries by default; do not execute SELECT queries containing `FOR UPDATE`.
- Use `mysqlsh --result-format=json/array` for query results and preserve the outer array in memory, including for a single row.
- Require the user's exact reply `1` before executing non-SELECT operations. Any other reply rejects the pending execution.
- Use a temporary UTF-8 SQL file and remove it after execution. Do not log SQL or query results.
- Keep results in memory only and summarize them in natural language without raw JSON.

See [the skill instructions](skills/mysql-shell/SKILL.md) for the approval rules and JSON contract.

## Status

The repository provides skill instructions and documentation. It does not yet include an execution wrapper, automatic enforcement, or an installer. The agent must follow the documented approval rules. Initializing this repository does not install the skill into an agent environment.

## Prerequisites

- MySQL Shell available as `mysqlsh` or through its full executable path.
- PowerShell on Windows.
- A working connection to the intended database, with authentication suitable for non-interactive execution.

## Repository Layout

```text
skills/mysql-shell/SKILL.md   Agent instructions
docs/design.md               Requirements and implementation boundaries
```

## Development

Keep skill resources under `skills/mysql-shell/` so the skill can be distributed independently. Add helper scripts only when implementing a concrete requirement. See [the design document](docs/design.md) before implementing the execution helper.

Keep documentation in English. Do not install dependencies, run project builds, or add tests without an explicit request.

## Local Data

Connection settings are embedded in the skill. When the user asks to query database `xxx`, use schema `lova-dev-xxx`.

Use ignored `local/` for private project settings. The ignored `runs/` directory may hold temporary execution artifacts if needed.

SQL files are not globally ignored, so reusable SQL examples can be tracked. Do not commit real credentials, query outputs, or execution records.
