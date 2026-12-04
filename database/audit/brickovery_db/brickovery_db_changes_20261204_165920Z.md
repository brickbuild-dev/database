# Brickovery DB backup & change audit — 20261204_165920Z

## Context
- created_at_utc: **20261204_165920Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `3985` (id `47380985259`)
- commit: `5bfdfd6c20e6552aebb0c640ec502f0e088a9a37`
- actor: `github-actions[bot]`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `b60d776524228fc21dfc0d8cc0149c6711a81cea4be32e95e50f47b3b8af8d23`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261204_165920Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261204_165920Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `e17d9f4f3f80744b19c8aa4a5714ed9f97e96cf2404c64f2497cf6cfd54391e2`
- csv_size_bytes (pre-update): `26956339`
- csv_backup_file: `brickovery_db_csv_backup_20261204_165920Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212526`
- items_db: `214420`
- items_missing_in_db: `3`
- codes_upstream: `87251`
- codes_db: `259339`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261204_165920Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
