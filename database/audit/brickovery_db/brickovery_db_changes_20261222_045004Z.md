# Brickovery DB backup & change audit — 20261222_045004Z

## Context
- created_at_utc: **20261222_045004Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4114` (id `50973995436`)
- commit: `d67bfdca9a245540ec78b2b131896b33ef51fe56`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `e70c0460411eb47bd61c15ab733abe2c0f8286cad09c60e07edfac7b7618e8bc`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261222_045004Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261222_045004Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `2fb9eeb944b8df436c48a15f40f26086d675085e506834093b465ef6a8801613`
- csv_size_bytes (pre-update): `26974384`
- csv_backup_file: `brickovery_db_csv_backup_20261222_045004Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212790`
- items_db: `214701`
- items_missing_in_db: `5`
- codes_upstream: `87288`
- codes_db: `259653`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261222_045004Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
