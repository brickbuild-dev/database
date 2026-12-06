# Brickovery DB backup & change audit — 20261206_090828Z

## Context
- created_at_utc: **20261206_090828Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4046` (id `47630466633`)
- commit: `324e72fd01877c57b6ca2fd084465ddaab23dffc`
- actor: `github-actions[bot]`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `222d675dfe914ea5bb62205be5a2e3e54322fa1c4205ba4129295013c4aec528`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261206_090828Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261206_090828Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `fd97387c7869094f2edd8e3744902897bd47ce19e9ea57376d3131e87524c580`
- csv_size_bytes (pre-update): `26959483`
- csv_backup_file: `brickovery_db_csv_backup_20261206_090828Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `212566`
- items_db: `214462`
- items_missing_in_db: `2`
- codes_upstream: `87263`
- codes_db: `259394`
- codes_missing_in_db: `0`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261206_090828Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
