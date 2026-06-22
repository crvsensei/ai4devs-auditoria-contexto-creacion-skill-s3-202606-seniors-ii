---
name: fusion-import-pipeline
description: Upload a CSV to Oracle Fusion UCM and trigger a Fusion CRM import in one workflow. Use when importing CSV files to Fusion, running UCM upload plus import, CRM data loads, or when the user mentions ucm-import, import pipeline, or PasosCPQ.
---

# Fusion Import Pipeline

Upload a local CSV to Oracle Fusion UCM and trigger a Fusion import activity in one gated command.

Resolve `{skill_root}` as the directory containing this `SKILL.md` (e.g. `.cursor/skills/fusion-import-pipeline/` in a project, or `~/.cursor/skills/fusion-import-pipeline/` for a personal skill).

## Prerequisites

- Run all commands from the **workspace root** (where the CSV and `.env` live)
- Workspace `.env` configured (bootstrap from `{skill_root}/pipeline/.env.example` when missing)
- Python dependencies installed from `{skill_root}/pipeline/requirements.txt`

## Primary command

Prefer the pipeline over individual step scripts:

```bash
python {skill_root}/pipeline/import_pipeline.py --file path/to/file.csv
```

Optional flags:

- `--object` — Fusion object code (defaults to `IMPORT_OBJECT_CODE` in `.env`)
- `--name` — import activity name (defaults to `IMPORT_NAME` or a timestamped name)

## Workflow

1. Complete [First-run bootstrap](#first-run-bootstrap) if this workspace has not run an import yet.
2. Run the pipeline command from the workspace root with the user's CSV file path.
3. Parse stdout JSON: `{"success": bool, "resultFile": "runs/import_pipeline/..."}`.
4. Read the detailed result file at `resultFile` for full context.

## Result files

Scripts live in the skill; **results live in the workspace**.

- Pipeline output is written under `runs/` at the workspace root — never inside the skill folder:
  - `runs/import_pipeline/` — combined pipeline results
  - `runs/upload_to_ucm/` — upload step results
  - `runs/fusion_import/` — import step results
- Resolve `resultFile` from stdout relative to the workspace root (e.g. `runs/import_pipeline/20260621_101530_pipeline_result.json`).

## First-run bootstrap

Before the first import in a workspace:

1. **`.env`** — If missing at workspace root, copy `{skill_root}/pipeline/.env.example` to `.env` and stop for credentials.
2. **`.gitignore`** — Use `{skill_root}/pipeline/gitignore.snippet`:
   - If no `.gitignore` exists, create it from the snippet (omit comment lines).
   - If `.gitignore` exists, append any missing entries: `.env`, `runs/`, `latestResponse.txt`, `latestImportResponse.txt`.
   - Do not duplicate entries already present.
3. **Dependencies** — On `ModuleNotFoundError`, run `pip install -r {skill_root}/pipeline/requirements.txt`.

Do not modify `.gitignore` inside the skill folder. Pipeline scripts do not edit `.gitignore` automatically.

## Success

When `success` is `true`, the detailed result includes:

- `documentId` — UCM document ID from upload
- `importActivityId` — numeric Fusion import activity ID for monitoring
- `uploadResultFile` — step result under `runs/upload_to_ucm/`
- `importResultFile` — step result under `runs/fusion_import/`

Report `documentId` and `importActivityId` to the user.

## Failure

When `success` is `false`, read from the detailed result:

- `failedStep` — `upload_to_ucm` or `fusion_import`
- `errorType` and `message` — failure classification and description

**Gate rule:** The pipeline never runs import if upload fails. Do not manually chain upload then import unless debugging a single step.

**Import failed after upload:** `documentId` is still present. Retry import only with:

```bash
python {skill_root}/pipeline/ucm_import.py --doc-id <documentId> [--object] [--name]
```

## Debugging individual steps

Use step CLIs only when isolating one step:

```bash
python {skill_root}/pipeline/ucm_upload.py --file path/to/file.csv
python {skill_root}/pipeline/ucm_import.py --doc-id <ucm_doc_id> [--object] [--name]
```

## CRM verification fixture

For end-to-end testing use `samples/output Steps.csv` when available in the workspace.

## Security

Never log or write passwords, authorization headers, or full base64 file contents.
