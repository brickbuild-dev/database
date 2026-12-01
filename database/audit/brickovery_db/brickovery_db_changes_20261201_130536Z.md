# Brickovery DB backup & change audit — 20261201_130536Z

## Context
- created_at_utc: **20261201_130536Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `3917` (id `46650835571`)
- commit: `c3456feb9ceacc0a60a77ccaf37708cd469199b6`
- actor: `github-actions[bot]`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `533fba627e9c77a93c9f3dba7c4652144b1e15c5744815ec601db675cf8ec6bd`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261201_130536Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261201_130536Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `d5cc205ff9919ae1c93bb97f6b0671fa75674eee060208551b0e55157082b8c9`
- csv_size_bytes (pre-update): `26954520`
- csv_backup_file: `brickovery_db_csv_backup_20261201_130536Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212502`
- items_db: `214394`
- items_missing_in_db: `4`
- codes_upstream: `87247`
- codes_db: `259308`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261201_130536Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
