# Fusion Import Pipeline skill

Copy this folder into your agent skills directory to run Oracle Fusion CSV imports (UCM upload → Fusion import) from any workspace.

## Install (copy-paste only)

Copy the entire `fusion-import-pipeline/` folder to **one** destination:

| Tool | Destination |
|---|---|
| Cursor (project) | `.cursor/skills/fusion-import-pipeline/` |
| Cursor (personal) | `~/.cursor/skills/fusion-import-pipeline/` |
| Claude Code (project) | `.claude/skills/fusion-import-pipeline/` |

No other files from the source repository are required. The folder bundles runnable scripts under `pipeline/`.

> Do not install under `~/.cursor/skills-cursor/` — that path is reserved for Cursor built-in skills.

## First run

From the **workspace root** where your CSV files live:

1. **Configure `.env`** — copy `pipeline/.env.example` to the workspace root as `.env` and fill in Fusion credentials.

2. **Configure `.gitignore`** — ensure these entries are present (also in `pipeline/gitignore.snippet`):

   ```gitignore
   .env
   runs/
   latestResponse.txt
   latestImportResponse.txt
   ```

3. **Install dependencies:**

   ```bash
   pip install -r .cursor/skills/fusion-import-pipeline/pipeline/requirements.txt
   ```

   Adjust the path if you installed the skill elsewhere.

4. **Smoke test** (optional):

   ```bash
   python .cursor/skills/fusion-import-pipeline/pipeline/import_pipeline.py --file path/to/file.csv
   ```

   Expect stdout like:

   ```json
   {"success": true, "resultFile": "runs/import_pipeline/..."}
   ```

   Detailed results are written under `runs/` at the workspace root, not inside the skill folder.

## Invoke the skill

Mention the skill explicitly, for example:

> Use the fusion-import-pipeline skill to import `data/file.csv`

See `SKILL.md` for agent workflow, bootstrap rules, and failure handling.

## Folder contents

```
fusion-import-pipeline/
├── SKILL.md
├── README.md
└── pipeline/
    ├── import_pipeline.py
    ├── ucm_upload.py
    ├── ucm_import.py
    ├── requirements.txt
    ├── .env.example
    └── gitignore.snippet
```

## Maintainers (source repo)

When `src/*.py` changes, refresh the distributable skill from the repository root:

```bash
python scripts/sync_skill.py
```

This copies patched scripts into `.cursor/skills/fusion-import-pipeline/pipeline/` and mirrors the full folder to `.claude/skills/fusion-import-pipeline/`.

## Source repository

Maintained in the [ucm-import](.) project. In-repo development still uses `src/import_pipeline.py`; the skill bundles a portable copy for copy-paste distribution.
