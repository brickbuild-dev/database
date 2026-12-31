# Brickovery DB backup & change audit — 20261231_041548Z

## Context
- created_at_utc: **20261231_041548Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4247` (id `52898628841`)
- commit: `0ebbabaf1bb65315632f03cce2606f2f51c0cb34`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `82fd7b00be345cf09872c1043827d5e7d6c2bde26bec19ca676389efd561e07b`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261231_041548Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261231_041548Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `41aea5ebd00bce2e672e7d74f3f091463aa48008af1256551ca49fe3be6d553c`
- csv_size_bytes (pre-update): `27009056`
- csv_backup_file: `brickovery_db_csv_backup_20261231_041548Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `213473`
- items_db: `215259`
- items_missing_in_db: `211`
- codes_upstream: `87669`
- codes_db: `260273`
- codes_missing_in_db: `330`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261231_041548Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
