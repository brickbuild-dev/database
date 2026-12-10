# Brikick DB Post-Update Report

- created_at_utc: `20261210_115731Z`
- db_path: `database/brickovery.db`
- db_sha256: `504254ce400c8c45e84bfebb6f44b926386fdc74be9c63863caad4f9fbc065c3`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261210_115723Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261210_115723Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "5767de7381df8bda84cba93930468ac545f8c3ec8fb9f43223fa63f71bff210f",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261210_115723Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212632,
    "items_db": 214508,
    "items_missing_in_db": 28,
    "codes_upstream": 87268,
    "codes_db": 259444,
    "codes_missing_in_db": 0,
    "unknown_color_tokens": [
      "Royal Blue",
      "Speckle Copper",
      "Speckle Gold",
      "Speckle Silver"
    ],
    "unknown_color_tokens_count": 4,
    "copied_upstream_files": true,
    "db_inserted_items": 0,
    "db_inserted_codes": 0
  },
  "csv_path": "database/brickovery_db.csv",
  "csv_sha256": "e70be9b549060a476b2e6a17696a94f535babce1d24cf74625e631ba4d76a77a",
  "csv_size_bytes": 26962310,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261210_115723Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212632,
  "items_db": 214508,
  "items_missing_in_db": 28,
  "codes_upstream": 87268,
  "codes_db": 259444,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 28,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259472,
  "distinct_bl_part_id": 179183,
  "null_boid": 181292,
  "null_weight": 103954,
  "null_bk_part_id": 28,
  "null_bk_part_key": 28,
  "null_api_item_type": 28,
  "null_brikick_name": 28,
  "null_part_name": 105751,
  "null_element_id": 176235,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181292`
- null_weight: `103954`
- corruption_pattern_count: `0`
