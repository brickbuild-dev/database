# Brickovery DB backup & change audit — 20261207_050444Z

## Context
- created_at_utc: **20261207_050444Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4048` (id `47752704610`)
- commit: `c8496151676f0d57b419edd109f262b3f2bf6803`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `535ecf69a5fc63c5b754830b1e3fc1cc3160f73a0bbc5a13182a52edbcf43b28`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261207_050444Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261207_050444Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `ab3c4f6627eb4463d090a932b1f49464c99f305af19e98e3d12df5e29cdb7e09`
- csv_size_bytes (pre-update): `26959606`
- csv_backup_file: `brickovery_db_csv_backup_20261207_050444Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212595`
- items_db: `214464`
- items_missing_in_db: `29`
- codes_upstream: `87264`
- codes_db: `259396`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261207_050444Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
