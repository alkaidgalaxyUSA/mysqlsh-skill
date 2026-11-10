---
name: mysql-shell
description: Execute MySQL queries through the official MySQL Shell (mysqlsh) from PowerShell, process JSON results without saving them to files, allow SELECT queries except FOR UPDATE and require an explicit reply of 1 for non-SELECT operations, and save daily Markdown SQL logs. Use for mysqlsh database queries and schema or data changes, without MCP or the third-party mysql-cli.
---

# MySQL Shell

## Connection and Execution

Use `mysqlsh` from PowerShell to execute SQL against the instance configured below. Use SQL mode (`--sql`) and a UTF-8 SQL file (`--file`) named with the execution ID when logging is required; otherwise use a temporary SQL filename. Capture stdout, stderr, and `$LASTEXITCODE` after execution, then record the outcome in the daily log.

## Database Instance and Schema Resolution

Use this single configured MySQL instance directly; no environment alias or external connection configuration file is needed:

- Host: `10.202.94.154`
- Port: `3306`
- Username: `lova`
- Default schema prefix: `lova-dev-`

Use MySQL Shell's saved password for this connection. Do not read connection settings from the project checkout or require the user to choose a dev/test instance.

When the user asks to query database `xxx`, use schema `lova-dev-xxx`. Use explicitly named system schemas unchanged.

## Approval Rules

- SELECT queries are allowed by default, including queries without FROM and read-only CTE queries ending in SELECT.
- Do not execute SELECT queries containing a `FOR UPDATE` locking clause, even after a reply of `1`.
- For any non-SELECT operation, display the exact SQL and target, then wait for the user's reply. Execute only if the entire reply is exactly `1`. Any other reply rejects that execution; do not execute it or repeat the approval request. Silence is not approval.
- Check every statement in a batch. Approval applies only to the displayed SQL and target; changes or retries require fresh approval for non-SELECT operations. Do not split or rewrite SQL to bypass these rules.

## JSON Results

Process query results as JSON in memory only. Do not save query results to files, including daily logs, exports, or redirected command output.

Use `mysqlsh --result-format=json/array` for query results. Keep the outer JSON array for all returned rows, including a single row; use `[]` for no rows. Preserve the complete array in memory, not separate row objects without enclosing brackets.

Do not write command exit codes or `stderr` wrapper fields to the log, including `Exit code: 0` and `{"stderr":null}`. Use them internally to determine the execution outcome; if execution fails, record the meaningful error message instead.

## Required Daily Logs

Queries that only inspect non-business system schemas (`information_schema`, `performance_schema`, `mysql`, or `sys`) require no log and no Execute ID; do not generate or include IDs for them in the final summary. This exemption does not change approval rules. Queries or batches that also access business tables, and mutations, remain subject to logging.

For executions requiring logging, apply the rules below.

Generate a random UUID for each execution attempt using `[guid]::NewGuid().ToString()`. Use the same ID for the SQL file and log records. Persist the start record before execution. Include each Execute ID in the final response. Do not include raw JSON or the log path in the final response.

One invocation executing an explicitly displayed batch uses one execution ID; number its statements within that entry. Keep transactions in a single invocation. A separately authorized retry receives a new UUID and records the previous ID as `Retry of`; never overwrite the previous attempt or reuse its approval.

Default directory: `D:\my-notes\999.Mysqlsh Log`.

Filename: `yyyy-MM-dd.md`, using the UTC+8 date when execution starts. Use the same file if the execution finishes after midnight. Create the directory and daily file if missing, and append to existing UTF-8 content; never overwrite earlier entries. Override the directory only when the user explicitly requests it.

Start each entry with a level-five heading `##### Execute Id: <UUID>`. Use separate Markdown paragraphs for metadata and display SQL directly in a fenced `sql` code block, with blank lines around each block. Use this entry format:

````markdown
##### Execute Id: 7bc0941a-b73d-4201-938b-8b852aec7e8b

**Time:** 2026-11-04 15:30:12

**Database:** lova-dev-oms

**Connection:** 10.202.94.154:3306 / lova

```sql
SELECT id, username
FROM user
LIMIT 10;
```

---
````

`Time` is the execution start time in UTC+8. `Database` identifies the exact resolved schema. The `sql` code block contains the complete submitted SQL with its original line breaks. Use a fence longer than any backtick run in the content when necessary. Never wrap or truncate SQL merely to fit the page. Record each statement in a batch without returned rows or result values.

Keep query results out of the log. Provide a concise natural-language summary and the Execute ID in the final response. These logs cover this workflow only and are not a substitute for database-side auditing.
