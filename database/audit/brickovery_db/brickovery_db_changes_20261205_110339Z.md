# Brickovery DB backup & change audit — 20261205_110339Z

## Context
- created_at_utc: **20261205_110339Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4020` (id `47511714532`)
- commit: `704fb4a353d73d50d35cb2a28a85b73f81aa729e`
- actor: `github-actions[bot]`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `3bf75ece7d554fa22bc88df5bb5c907b58d7296061f08a9cb5c9dc9d7c99f469`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261205_110339Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261205_110339Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `ca9e50f30866b9b3b77acd923c8aea1518ab3e02f2224e13299df1c5c72443f9`
- csv_size_bytes (pre-update): `26956522`
- csv_backup_file: `brickovery_db_csv_backup_20261205_110339Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212528`
- items_db: `214423`
- items_missing_in_db: `2`
- codes_upstream: `87249`
- codes_db: `259342`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261205_110339Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
