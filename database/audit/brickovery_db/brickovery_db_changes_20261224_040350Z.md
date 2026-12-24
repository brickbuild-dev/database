# Brickovery DB backup & change audit — 20261224_040350Z

## Context
- created_at_utc: **20261224_040350Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4132` (id `51504563179`)
- commit: `a7e557f2f491009b109bb6f5d56a40d3f5d1ffc1`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `f713f98856ccfa5f93f6a7016f7b1fcf43fa57f017e80035ed683865fb97b4b1`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261224_040350Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261224_040350Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `2667bd18acbdf6773ab1252b53a4748f91f3227d62bcd04df269d58b72df8b13`
- csv_size_bytes (pre-update): `26975328`
- csv_backup_file: `brickovery_db_csv_backup_20261224_040350Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212854`
- items_db: `214717`
- items_missing_in_db: `53`
- codes_upstream: `87305`
- codes_db: `259669`
- codes_missing_in_db: `17`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261224_040350Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
