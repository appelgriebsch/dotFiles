---
name: query-postgres
description: Run SQL against Postgres via per-environment credential files. Read-only unless `--write` is confirmed.
argument-hint: "Environment stem (prod, qa, …) and SQL query or file path."
---

Wrap `psql` with `scripts/pg_query.sh` (no pager, abort on error). Credential files and output flags: [`references/setup.md`](references/setup.md).

## Workflow

### Step 1 — Choose environment and SQL

Pick the credential file stem (`prod`, `qa`, …). With no args, `scripts/pg_query.sh` lists configured environments. Confirm the statement to run (`-c` or `-f`).

**Done when:** environment stem and SQL (or file path) are known.

### Step 2 — Run read-only (default)

```bash
scripts/pg_query.sh prod -c "SELECT * FROM your_table LIMIT 10"
scripts/pg_query.sh prod -f path/to/query.sql
scripts/pg_query.sh prod --csv -c "SELECT ..."
```

Read-only invocations use `-P pager=off -v ON_ERROR_STOP=1` and open with `default_transaction_read_only=on`; `--write` intentionally omits the read-only option.

**Done when:** the query has run, or a write was attempted and failed read-only (then Step 3).

### Step 3 — Writes only with `--write` and confirmation

Before adding `--write`, show the exact SQL and get explicit confirmation — especially against `prod`. A failed read-only attempt is not consent.

```bash
scripts/pg_query.sh prod --write -c "UPDATE ..."
```

**Done when:** the write ran after confirmation, or the user declined and no `--write` was used.
