# Brickovery DB backup & change audit — 20261210_115723Z

## Context
- created_at_utc: **20261210_115723Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4054` (id `48539549289`)
- commit: `4c8b8c59ef95b12f5a175d6e83273d452274ce7b`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `5767de7381df8bda84cba93930468ac545f8c3ec8fb9f43223fa63f71bff210f`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261210_115723Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261210_115723Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `e70be9b549060a476b2e6a17696a94f535babce1d24cf74625e631ba4d76a77a`
- csv_size_bytes (pre-update): `26962310`
- csv_backup_file: `brickovery_db_csv_backup_20261210_115723Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212632`
- items_db: `214508`
- items_missing_in_db: `28`
- codes_upstream: `87268`
- codes_db: `259444`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261210_115723Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
