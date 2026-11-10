# Design

## Scope

Use the official MySQL Shell from Windows PowerShell for SQL execution. Reuse the existing installation and connection setup; no MCP server or third-party MySQL CLI is needed.

The authoritative execution rules and exact log template are in [the skill](../skills/mysql-shell/SKILL.md). This document describes implementation status and boundaries without duplicating those instructions.

## Required Behavior

- Execute SQL through PowerShell and `mysqlsh` in explicit SQL mode.
- Use `--result-format=json/array` for query results and keep the complete array in memory, including for a single row; use `[]` for no rows.
- Use the single instance embedded in the skill. When the user asks to query database `xxx`, use schema `lova-dev-xxx`.
- Use the username and existing connection settings to log in with MySQL Shell's saved password.
- Queries limited to non-business system schemas require no log or Execute ID; the following logging rules apply to other executions.
- Process JSON results in memory only; do not save them to logs, exports, or other files. Final responses summarize findings in natural language with each Execute ID, without raw JSON or log paths.
- Allow SELECT queries by default; do not execute SELECT queries containing `FOR UPDATE`.
- Require the exact user reply `1` for non-SELECT operations. Any other reply rejects the pending execution. Bind confirmation to the displayed SQL and target.
- Save every executed statement in a daily UTF-8 Markdown log under `D:\my-notes\999.Mysqlsh Log`, named `yyyy-MM-dd.md`.
- Persist a start record before SQL execution and complete it with the outcome. Append records without losing earlier entries.
- Assign each execution attempt a random UUID and correlate its SQL file, log entry, and outcome by that ID.
- Start log entries with a level-five `Execute Id` heading. Separate metadata with Markdown paragraphs. Display complete SQL in fenced code blocks, preserving multiline SQL.

## Current State

The repository contains agent instructions and documentation. There is no execution helper, installer, or automated enforcement yet. An agent following the skill must carry out the confirmation, JSON handling, and logging steps itself.

No database connection or query is required to edit these instructions. Installation into an agent environment is a separate operation.

## Future Execution Helper

A helper should preserve SQL using UTF-8 input files, invoke MySQL Shell through PowerShell argument arrays, capture stdout/stderr and the native exit code, and normalize results into valid JSON in memory without writing query output to files. Use the installed MySQL Shell help to verify supported output formats.

The helper should serialize updates to each daily log and correlate start and completion records so concurrent requests cannot overwrite each other. Use the execution start date in UTC+8 to select the log file, including operations that cross midnight.

Keep explicit transactions in one invocation. DDL may implicitly commit. Do not automatically retry mutations after a timeout, connection loss, or result-formatting failure: SQL may already have executed. Preserve partial results and uncertain outcomes instead of reporting a blanket success or rollback.

## Data Handling

SQL results can contain business data and must remain in memory. Daily SQL logs stay at the user's local destination. Do not commit credentials or execution records.

Local logs describe the SQL submitted through this workflow. They do not cover bypassed calls or independently prove commit status; comprehensive database-side auditing remains separate.
