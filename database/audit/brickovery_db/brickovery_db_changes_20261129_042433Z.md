# Brickovery DB backup & change audit — 20261129_042433Z

## Context
- created_at_utc: **20261129_042433Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `3912` (id `46224245039`)
- commit: `d9489adea37c460df8a4997f4b2300fb105e1699`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `2a7a8ea8edbc6341fb7c14346f1313f62841aa007b9f2bd2f35821b37bd319f7`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261129_042433Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261129_042433Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `49c79554348420195eb9be9d773a16290d2152d7cf110d834159dcc845aaaf89`
- csv_size_bytes (pre-update): `26936634`
- csv_backup_file: `brickovery_db_csv_backup_20261129_042433Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212256`
- items_db: `214115`
- items_missing_in_db: `28`
- codes_upstream: `87208`
- codes_db: `258988`
- codes_missing_in_db: `1`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261129_042433Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
