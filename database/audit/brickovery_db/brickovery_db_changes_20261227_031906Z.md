# Brickovery DB backup & change audit — 20261227_031906Z

## Context
- created_at_utc: **20261227_031906Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4218` (id `52048721301`)
- commit: `a872ee60a6f608aa6921b6275705c236ed9b3ee8`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `ba85f8b9f8bfe15c5d0115e9a461d4538bae55a9495cac43b628d9f00b9efc66`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261227_031906Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261227_031906Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `e3295b4c9cbed0681334b9fe476cfc811a6166efbc6247794f8756f53396e47f`
- csv_size_bytes (pre-update): `26984787`
- csv_backup_file: `brickovery_db_csv_backup_20261227_031906Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `213074`
- items_db: `214858`
- items_missing_in_db: `142`
- codes_upstream: `87320`
- codes_db: `259836`
- codes_missing_in_db: `5`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261227_031906Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
