# Brickovery DB backup & change audit — 20261208_090202Z

## Context
- created_at_utc: **20261208_090202Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4050` (id `48023662610`)
- commit: `dab9f70300bf33d23a8b52d708884d22283aac9e`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `612b2f91f6aa394fad348b5e611cffa34e1b25552527eadb128aab2325a4a15a`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261208_090202Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261208_090202Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `7c4b5a22b5c54519eaadb06b7246d1fcce2c6a3aab1fdb30457a02d118504aa8`
- csv_size_bytes (pre-update): `26961244`
- csv_backup_file: `brickovery_db_csv_backup_20261208_090202Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212600`
- items_db: `214493`
- items_missing_in_db: `5`
- codes_upstream: `87266`
- codes_db: `259425`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261208_090202Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
