# Brickovery DB backup & change audit — 20261206_044538Z

## Context
- created_at_utc: **20261206_044538Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4022` (id `47609155506`)
- commit: `7601c4a7da55ff5d813d56c00bba8e8a18445584`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `d9566b53ba973ad0d9fccfda91a353e2736037f4ff72581e6e856b48ddf158f4`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261206_044538Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261206_044538Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `00f1c21a8c2ee42a85b626181f38d8f6aae24fea47867daea9a00548fa257b54`
- csv_size_bytes (pre-update): `26956631`
- csv_backup_file: `brickovery_db_csv_backup_20261206_044538Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212564`
- items_db: `214425`
- items_missing_in_db: `37`
- codes_upstream: `87263`
- codes_db: `259344`
- codes_missing_in_db: `13`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261206_044538Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
