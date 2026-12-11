# Brickovery DB backup & change audit — 20261211_124317Z

## Context
- created_at_utc: **20261211_124317Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4056` (id `48783677352`)
- commit: `aaf1117e91213c8d6af2a4afde5ab840d615efa2`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `9d12bcc29a6ffa887db0c8db2c1fd36576b476d136de41a5eae03223501ffddd`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261211_124317Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261211_124317Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `bd42e9e441e58de5ffa0831533379d4d690ba9b7e68ada84b286fd5ae27510bb`
- csv_size_bytes (pre-update): `26963993`
- csv_backup_file: `brickovery_db_csv_backup_20261211_124317Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212653`
- items_db: `214536`
- items_missing_in_db: `21`
- codes_upstream: `87268`
- codes_db: `259472`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261211_124317Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
