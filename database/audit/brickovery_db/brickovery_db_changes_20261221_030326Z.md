# Brickovery DB backup & change audit — 20261221_030326Z

## Context
- created_at_utc: **20261221_030326Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4112` (id `50717539565`)
- commit: `8e71c5b0f5600466db0684cbd6affca2fa134e05`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `01a196638819b809b00c2e393dd01d7e9124685c119486dd3c8624307b1d9349`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261221_030326Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261221_030326Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `0814a447db83bced88b23275e5a6bee92edecafe5c4c06cbbc229aaf4ce0ccf3`
- csv_size_bytes (pre-update): `26972495`
- csv_backup_file: `brickovery_db_csv_backup_20261221_030326Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212785`
- items_db: `214681`
- items_missing_in_db: `20`
- codes_upstream: `87288`
- codes_db: `259619`
- codes_missing_in_db: `14`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261221_030326Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
