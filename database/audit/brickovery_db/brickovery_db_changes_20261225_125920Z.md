# Brickovery DB backup & change audit — 20261225_125920Z

## Context
- created_at_utc: **20261225_125920Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4181` (id `51787617827`)
- commit: `7b8788455102c981833fbd9ac8532719cef6c51d`
- actor: `github-actions[bot]`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `0df4729cab0dbc49fb460ae0fd8f3e276438abbd2c4f070aa7811a24757d7ae3`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261225_125920Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261225_125920Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `4efeac865a05426b0fdc2fd28cccb2c20a4f41fd3ef6e0e43d913d16cb34a082`
- csv_size_bytes (pre-update): `26980134`
- csv_backup_file: `brickovery_db_csv_backup_20261225_125920Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212863`
- items_db: `214774`
- items_missing_in_db: `6`
- codes_upstream: `87315`
- codes_db: `259752`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261225_125920Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
