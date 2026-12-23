# Brickovery DB backup & change audit — 20261223_040041Z

## Context
- created_at_utc: **20261223_040041Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4130` (id `51241562819`)
- commit: `debd45f16fc7114d809e34f80cafedb93c206398`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `1d6682b20a6999bf08fec80eaa7ee4a6d9d91c40e6f1d87ce8b3a819b201870e`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261223_040041Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261223_040041Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `4a111bc20ceec4413b60011568d1e6b4c92c34ae971ebdb32cdf4b88c6462509`
- csv_size_bytes (pre-update): `26974683`
- csv_backup_file: `brickovery_db_csv_backup_20261223_040041Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212801`
- items_db: `214706`
- items_missing_in_db: `11`
- codes_upstream: `87288`
- codes_db: `259658`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261223_040041Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
