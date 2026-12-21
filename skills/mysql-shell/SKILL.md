---
name: mysql-shell
description: Execute MySQL queries through the official MySQL Shell (mysqlsh) from PowerShell, process JSON results in memory, allow SELECT queries except FOR UPDATE, and require an explicit reply of 1 for non-SELECT operations. Use for mysqlsh database queries and schema or data changes, without MCP or the third-party mysql-cli.
---

# MySQL Shell

## Connection and Execution

Use `mysqlsh` from PowerShell to execute SQL against the instance configured below. Use SQL mode (`--sql`) with a temporary UTF-8 SQL file (`--file`). Remove the temporary file in a `finally` block. Do not log SQL or query results.

Keep transactions in a single invocation. Capture stdout, stderr, and `$LASTEXITCODE` to determine the execution outcome internally.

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

Process query results as JSON in memory only. Do not save query results to files, including exports or redirected command output.

Use `mysqlsh --result-format=json/array` for query results. Keep the outer JSON array for all returned rows, including a single row; use `[]` for no rows. Preserve the complete array in memory, not separate row objects without enclosing brackets.

Provide a concise natural-language summary in the final response. Omit raw JSON.
