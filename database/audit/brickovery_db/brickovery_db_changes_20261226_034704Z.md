# Brickovery DB backup & change audit — 20261226_034704Z

## Context
- created_at_utc: **20261226_034704Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4183` (id `51891602376`)
- commit: `77955dbafd457c752e251d2df32c44c1484a4694`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `6be071c7a7139e88c9c9fc025e4dc3353d5f1b659e64a2d90d9897730a9ff58b`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261226_034704Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261226_034704Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `6fc22441798496d8cc4257458ad1ddcb9331f449ce66138a95122d1c484d9cde`
- csv_size_bytes (pre-update): `26980478`
- csv_backup_file: `brickovery_db_csv_backup_20261226_034704Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212937`
- items_db: `214780`
- items_missing_in_db: `74`
- codes_upstream: `87315`
- codes_db: `259758`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261226_034704Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
