# Brickovery DB backup & change audit — 20261203_224344Z

## Context
- created_at_utc: **20261203_224344Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `3920` (id `47218978905`)
- commit: `2b97a1888ebb872f89b154c6e3db01868fb25034`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `07ecbe9f869b13cd094df6444e15f83a5dd1c5310483f1aa0341b79dfd130e52`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261203_224344Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261203_224344Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `4bc520db95e20cad83e9bc327d43af33848472d7f207171ee60e69ad29a5e4d0`
- csv_size_bytes (pre-update): `26954743`
- csv_backup_file: `brickovery_db_csv_backup_20261203_224344Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212523`
- items_db: `214398`
- items_missing_in_db: `22`
- codes_upstream: `87251`
- codes_db: `259312`
- codes_missing_in_db: `5`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261203_224344Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
