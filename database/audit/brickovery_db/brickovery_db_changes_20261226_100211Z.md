# Brickovery DB backup & change audit — 20261226_100211Z

## Context
- created_at_utc: **20261226_100211Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4216` (id `51930763442`)
- commit: `ce560918b1a81658e5b47d800f0d5b4c655c6ec8`
- actor: `github-actions[bot]`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `5b266135603743d657bbc4349716b36a0d2ab9abf2faef01a85e105a9f4e4f30`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261226_100211Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261226_100211Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `800840242a573404859fd5f997abce407c85fae9147f6f6fe426560b74a178dd`
- csv_size_bytes (pre-update): `26984569`
- csv_backup_file: `brickovery_db_csv_backup_20261226_100211Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212941`
- items_db: `214854`
- items_missing_in_db: `4`
- codes_upstream: `87315`
- codes_db: `259832`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261226_100211Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
