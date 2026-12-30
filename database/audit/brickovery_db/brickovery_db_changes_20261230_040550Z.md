# Brickovery DB backup & change audit — 20261230_040550Z

## Context
- created_at_utc: **20261230_040550Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4245` (id `52675022228`)
- commit: `f75b59b29711764205494aac79bffaad5a3e1582`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `f5590aa6f93815c6b6828dd4b27bbcbbe0683c315f3bc8fa8d45e62f543f5478`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261230_040550Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261230_040550Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `8ee3fbd35eb094d16f79e768fa557d3df7a4a2d66c363c241fdcb9d136ce2b99`
- csv_size_bytes (pre-update): `27008502`
- csv_backup_file: `brickovery_db_csv_backup_20261230_040550Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `213261`
- items_db: `215250`
- items_missing_in_db: `9`
- codes_upstream: `87339`
- codes_db: `260263`
- codes_missing_in_db: `2`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261230_040550Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
