# Brickovery DB backup & change audit — 20261201_125057Z

## Context
- created_at_utc: **20261201_125057Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `3916` (id `46648912963`)
- commit: `d30a02ea966741a9ac777141abac43f75e7dc0bb`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `1d603e133847e2850beefab3c1578564cfebcb2018c6424521a86e767daf91e9`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261201_125057Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261201_125057Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `755d6a0af5ecbc5a39c7d4b646a2d77db17426ee323af140dc7835ef7e4b1687`
- csv_size_bytes (pre-update): `26947302`
- csv_backup_file: `brickovery_db_csv_backup_20261201_125057Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212498`
- items_db: `214265`
- items_missing_in_db: `129`
- codes_upstream: `87247`
- codes_db: `259178`
- codes_missing_in_db: `1`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261201_125057Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
