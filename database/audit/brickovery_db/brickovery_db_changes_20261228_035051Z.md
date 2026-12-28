# Brickovery DB backup & change audit — 20261228_035051Z

## Context
- created_at_utc: **20261228_035051Z**
- reason: **semantic_delta**
- repository: `brickbuild-dev/database`
- workflow: `Sync BrickStore payload (semantic) + update DB (manual rebuild only)`
- run: `4220` (id `52218829621`)
- commit: `18b28b01f0175fbbad6e2abcc9900ce74222815d`
- actor: `brickbuild-dev`
- ref: `refs/heads/main`

## Backup (immutable)
- db_path: `database/brickovery.db`
- db_sha256 (pre-update): `8493e7465783fb881a80673d63ce28fcb4aeac74d4650bcea3949390ef62a324`
- db_size_bytes (pre-update): `58519552`
- backup_file: `brickovery_db_backup_20261228_035051Z.sqlite.gz`
- meta_file: `brickovery_db_backup_20261228_035051Z.meta.json`

## Optional CSV snapshot
- csv_sha256 (pre-update): `ce403f55ce0ade1ac30593f063987355aac019ddf07aa9a3bdc15363f22980e5`
- csv_size_bytes (pre-update): `26992736`
- csv_backup_file: `brickovery_db_csv_backup_20261228_035051Z.csv.gz`

## Intended change summary (from context JSON, if provided)
- semantic_new_data: `True`
- items_upstream: `213189`
- items_db: `215000`
- items_missing_in_db: `116`
- codes_upstream: `87337`
- codes_db: `259982`
- codes_missing_in_db: `17`
- db_inserted_items: `0`
- db_inserted_codes: `0`
- unknown_color_tokens_count: `4`

## Restore procedure (emergency)
1) Stop any writers (workflows/scripts) that may modify the DB.
2) Download `database/backups/brickovery_db/brickovery_db_backup_20261228_035051Z.sqlite.gz` and decompress it:
   - `gzip -d brickovery_db_backup_...sqlite.gz`
3) Replace `database/brickovery.db` with the decompressed file.
4) Re-run export (mode export) to regenerate CSV and issues.

## Notes
- Backups and audit reports are immutable by design (new timestamped files per update).
- This DB is the Brikick critical dataset; treat backups as P0 artefacts.
