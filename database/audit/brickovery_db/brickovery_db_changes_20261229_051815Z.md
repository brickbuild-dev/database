# Brickovery DB backup & change audit — 20261229_051815Z

## Context
- created_at_utc: **20261229_051815Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4243` (id `52453920304`)
- commit: `9b2d51c983ce81681aab67bfd6765c718419c43b`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `e1fb5a5f546fb9942fc6a9f258f0227f9bba3812127b001ac220cc84d0ef9f6a`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261229_051815Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261229_051815Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `95b14b020dfedf027361ac40e088d894aa878c8d7b2db71fcd79095617a2bc66`
- csv_size_bytes (pre-update): `27000120`
- csv_backup_file: `brickovery_db_csv_backup_20261229_051815Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `213255`
- items_db: `215116`
- items_missing_in_db: `134`
- codes_upstream: `87338`
- codes_db: `260115`
- codes_missing_in_db: `14`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261229_051815Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
