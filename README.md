# OSINTNeoAi-Tools

Tools and scripts copied out of **Tonypost949/OsintNeoAi** — code only, no data.

OsintNeoAi itself is unchanged; this is a new, separate repo (created 2026-11-30 at the owner's order).

## Purpose — the OSINT engine behind the workspace

This repo is NOT the workspace. It is the backend OSINT engine that sits behind a user workspace:

- The workspace is the user's front end. Each workspace holds the user's 3 investigations.
- This engine works in the background, breaking down those 3 investigations.
- Its input is whatever the user typed and uploaded in their workspace.
- Once that intake is finished, the engine reads from the cloud storage the user gets with their workspace — that storage is its working source.

Workspace (front) -> user types/uploads -> THIS ENGINE (background breakdown of the 3 investigations) -> reads the workspace's bundled cloud storage -> results back to the workspace.

## How this was built

- Source list: **Skywork Corpus Atlas** (`assets/data.json`, generated 2026-10-31) — the extract was driven by the atlas file list, not by cloning the repo, so no data was taken.
- Source repo commit (per atlas): `4b21b41514b2117c3c31933714c8dd5a72c4ea39` (branch `main`)
- OsintNeoAi files in the atlas list: 12,712. Script-extension files: 2416. **Copied here: 2157 files / 12,987,824 bytes**, every file size-verified against the atlas index.
- Excluded from the copy (still listed in `INDEX_ALL.csv`): script files under `evidence/` (downloaded third-party code inside evidence binders) and `public/` (bundled web assets, e.g. Cesium.js).
- No data files were copied: no .md/.txt/.json/.csv/.pdf, no images, no evidence — only code extensions (.py .js .ts .tsx .ps1 .sh .bat .cmd .mjs) plus this README and the two index CSVs.

## Contents

- `src/` — the copied tools/scripts, at their original OsintNeoAi paths.
- `INDEX_CORE.csv` — the 2,157 copied files with size, commit and original GitHub blob/raw URLs.
- `INDEX_ALL.csv` — all 2,416 script-extension files in OsintNeoAi per the atlas, including the excluded evidence/public ones.

### By extension

- `.py`: 1741
- `.js`: 236
- `.tsx`: 52
- `.ts`: 47
- `.ps1`: 37
- `.sh`: 27
- `.bat`: 12
- `.cmd`: 4
- `.mjs`: 1

### Top folders in `src/`

- `agent/`: 720
- `dev/`: 370
- `opencode_work/`: 254
- `chrome_extension/`: 99
- `.agents/`: 83
- `core/`: 70
- `scripts/`: 52
- `AG2OSINTNEOMAXX/`: 42
- `tools/`: 39
- `workspaces/`: 37
- `scratch/`: 32
- `cli/`: 30
- `tests/`: 27
- `api/`: 23
- `skills/`: 19

## Versions

- v2 — 2026-11-30 — Purpose defined by the owner: this repo is the backend OSINT engine behind the user workspace (not the workspace itself) — it breaks down the workspace's 3 investigations in the background from what the user typed/uploaded, then reads from the workspace's bundled cloud storage. No files changed (2,157 before and after); purpose/documentation only.
- v1 — 2026-11-30 — Initial extract: 2,157 files copied from OsintNeoAi via the Skywork Corpus Atlas list, 0 files before, 2,157 after; counts from the atlas index, size-verified file by file.
