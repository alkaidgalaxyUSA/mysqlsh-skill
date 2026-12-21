# Design

## Scope

Use the official MySQL Shell from Windows PowerShell for SQL execution. Reuse the existing installation and connection setup; no MCP server or third-party MySQL CLI is needed.

The authoritative execution rules are in [the skill](../skills/mysql-shell/SKILL.md). This document describes implementation status and boundaries without duplicating those instructions.

## Required Behavior

- Execute SQL through PowerShell and `mysqlsh` in explicit SQL mode.
- Use `--result-format=json/array` for query results and keep the complete array in memory, including for a single row; use `[]` for no rows.
- Use the single instance embedded in the skill. When the user asks to query database `xxx`, use schema `lova-dev-xxx`.
- Use the username and existing connection settings to log in with MySQL Shell's saved password.
- Do not log SQL or query results. Keep results in memory only and summarize findings in natural language without raw JSON.
- Allow SELECT queries by default; do not execute SELECT queries containing `FOR UPDATE`.
- Require the exact user reply `1` for non-SELECT operations. Any other reply rejects the pending execution. Bind confirmation to the displayed SQL and target.

## Current State

The repository contains agent instructions and documentation. There is no execution helper, installer, or automated enforcement yet. An agent following the skill must handle confirmation and JSON processing itself.

No database connection or query is required to edit these instructions. Installation into an agent environment is a separate operation.

## Future Execution Helper

A helper should use temporary UTF-8 SQL input files and remove them in a `finally` block. Invoke MySQL Shell through PowerShell argument arrays, capture stdout/stderr and the native exit code, and normalize results into valid JSON in memory without writing query output to files. Use the installed MySQL Shell help to verify supported output formats.

Keep explicit transactions in one invocation. DDL may implicitly commit. Do not automatically retry mutations after a timeout, connection loss, or result-formatting failure: SQL may already have executed. Preserve partial results and uncertain outcomes instead of reporting a blanket success or rollback.

## Data Handling

SQL results can contain business data and must remain in memory. Do not commit credentials or execution records.
