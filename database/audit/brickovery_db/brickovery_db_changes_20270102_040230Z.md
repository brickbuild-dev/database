# Brickovery DB backup & change audit — 20270102_040230Z

## Context
- created_at_utc: **20270102_040230Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4250` (id `53244740931`)
- commit: `373f904f263a620b99be00bb15b4ed79ee3f09b2`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `7b75856b509e00681bfad3884a52a81f4bbd7fc0c3ec310eb4ae13608ce23335`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20270102_040230Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20270102_040230Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `1fb390ad5115439d4c5250b1a2c7639a5a7bae5a6fac2b955dc5fcb4a72ea070`
- csv_size_bytes (pre-update): `27039764`
- csv_backup_file: `brickovery_db_csv_backup_20270102_040230Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `214172`
- items_db: `215470`
- items_missing_in_db: `699`
- codes_upstream: `87798`
- codes_db: `260814`
- codes_missing_in_db: `129`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20270102_040230Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
