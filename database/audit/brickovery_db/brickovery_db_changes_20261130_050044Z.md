# Brickovery DB backup & change audit — 20261130_050044Z

## Context
- created_at_utc: **20261130_050044Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `3914` (id `46355854033`)
- commit: `047524322904477835df61c9cb79022256aa267b`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `30a9a2605f15f7842c26cca77f6fac227045a5d3b87b642ba0056f79fb2ba8b8`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261130_050044Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261130_050044Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `69c58ab05891b07b8623f537efd51ef9594e516e0b1f3a7eade688ab239fc41c`
- csv_size_bytes (pre-update): `26938273`
- csv_backup_file: `brickovery_db_csv_backup_20261130_050044Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212369`
- items_db: `214143`
- items_missing_in_db: `122`
- codes_upstream: `87246`
- codes_db: `259017`
- codes_missing_in_db: `39`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261130_050044Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
