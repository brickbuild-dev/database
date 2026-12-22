# Brikick DB Post-Update Report

- created_at_utc: `20261222_045015Z`
- db_path: `database/brickovery.db`
- db_sha256: `a00e0b5a24de751e85ea898c654c7d69402273f41fb3e9b7e17648f698de2dc8`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261222_045004Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261222_045004Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "e70c0460411eb47bd61c15ab733abe2c0f8286cad09c60e07edfac7b7618e8bc",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261222_045004Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212790,
    "items_db": 214701,
    "items_missing_in_db": 5,
    "codes_upstream": 87288,
    "codes_db": 259653,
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
  "csv_sha256": "2fb9eeb944b8df436c48a15f40f26086d675085e506834093b465ef6a8801613",
  "csv_size_bytes": 26974384,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261222_045004Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212790,
  "items_db": 214701,
  "items_missing_in_db": 5,
  "codes_upstream": 87288,
  "codes_db": 259653,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 5,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259658,
  "distinct_bl_part_id": 179315,
  "null_boid": 181478,
  "null_weight": 104127,
  "null_bk_part_id": 5,
  "null_bk_part_key": 5,
  "null_api_item_type": 5,
  "null_brikick_name": 5,
  "null_part_name": 105937,
  "null_element_id": 176421,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181478`
- null_weight: `104127`
- corruption_pattern_count: `0`
