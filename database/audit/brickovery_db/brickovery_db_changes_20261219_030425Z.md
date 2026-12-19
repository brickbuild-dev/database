# Brickovery DB backup & change audit — 20261219_030425Z

## Context
- created_at_utc: **20261219_030425Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4065` (id `50434404075`)
- commit: `b5c1cb0124b8818cb48ce648391878d02a43b483`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `64464d0ccdb9bceeef7ac9f7d3957e0440431d5dde1b673bde39df6e01ae23d0`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261219_030425Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261219_030425Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `dafa660c7d0c63b3ec0a85ab54c4545dd82ecf2f0c04700033f1469d4c8a0284`
- csv_size_bytes (pre-update): `26965203`
- csv_backup_file: `brickovery_db_csv_backup_20261219_030425Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212767`
- items_db: `214557`
- items_missing_in_db: `123`
- codes_upstream: `87269`
- codes_db: `259493`
- codes_missing_in_db: `1`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261219_030425Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
