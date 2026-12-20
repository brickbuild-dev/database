# Brickovery DB backup & change audit — 20261220_024844Z

## Context
- created_at_utc: **20261220_024844Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4067` (id `50571475540`)
- commit: `6eae05c3e0cf6139bb4e14a42ff52eaee8465060`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `42f2eb7c123b881d7218a5c7067674a3398760f467d0bdec082d01427874ce11`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261220_024844Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261220_024844Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `223943533f52f97da8e014c8bf050137f2c0e86fb06cbbe39e5bd155aa0e29eb`
- csv_size_bytes (pre-update): `26972381`
- csv_backup_file: `brickovery_db_csv_backup_20261220_024844Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212768`
- items_db: `214680`
- items_missing_in_db: `1`
- codes_upstream: `87270`
- codes_db: `259617`
- codes_missing_in_db: `1`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261220_024844Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
