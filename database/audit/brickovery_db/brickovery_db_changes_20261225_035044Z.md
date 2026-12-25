# Brickovery DB backup & change audit — 20261225_035044Z

## Context
- created_at_utc: **20261225_035044Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4134` (id `51718764829`)
- commit: `9c5d939fc753220afd72bba6f006e5d9cb6656f4`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `962edaafd9f652479abfe9b1cf15ec15cd6b5d74c7ca3220e5cfa5c18e116bc2`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261225_035044Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261225_035044Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `33de09a1936f59f1d6c9b14d7d0a32518fc5eda2392f0215d7a4f88cec44d9e5`
- csv_size_bytes (pre-update): `26979377`
- csv_backup_file: `brickovery_db_csv_backup_20261225_035044Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212857`
- items_db: `214770`
- items_missing_in_db: `4`
- codes_upstream: `87315`
- codes_db: `259739`
- codes_missing_in_db: `10`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261225_035044Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
