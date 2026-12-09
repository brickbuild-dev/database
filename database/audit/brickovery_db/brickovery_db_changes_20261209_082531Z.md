# Brickovery DB backup & change audit — 20261209_082531Z

## Context
- created_at_utc: **20261209_082531Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4052` (id `48259501723`)
- commit: `d2ea9bd8f8cccb717dd878c0d52adcea5e7f7faf`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `0677daa02a3895eb058c108da3232d4e79c6c7526c378e4f3468a2ad1ea3c1fb`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261209_082531Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261209_082531Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `517591a24e2783d234088d99f77b9262c1a7ea7fcaaab3733d4dbba89178b1fa`
- csv_size_bytes (pre-update): `26961539`
- csv_backup_file: `brickovery_db_csv_backup_20261209_082531Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212603`
- items_db: `214498`
- items_missing_in_db: `10`
- codes_upstream: `87268`
- codes_db: `259430`
- codes_missing_in_db: `4`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261209_082531Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
