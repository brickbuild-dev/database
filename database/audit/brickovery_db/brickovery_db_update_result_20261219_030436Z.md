# Brikick DB Post-Update Report

- created_at_utc: `20261219_030436Z`
- db_path: `database/brickovery.db`
- db_sha256: `e406198f9ef33673b315c7aa742e78b29621310182f707a1e7d5b2198b66425b`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261219_030425Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261219_030425Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "64464d0ccdb9bceeef7ac9f7d3957e0440431d5dde1b673bde39df6e01ae23d0",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261219_030425Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212767,
    "items_db": 214557,
    "items_missing_in_db": 123,
    "codes_upstream": 87269,
    "codes_db": 259493,
    "codes_missing_in_db": 1,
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
  "csv_sha256": "dafa660c7d0c63b3ec0a85ab54c4545dd82ecf2f0c04700033f1469d4c8a0284",
  "csv_size_bytes": 26965203,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261219_030425Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212767,
  "items_db": 214557,
  "items_missing_in_db": 123,
  "codes_upstream": 87269,
  "codes_db": 259493,
  "codes_missing_in_db": 1,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 123,
  "db_inserted_codes": 1
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259617,
  "distinct_bl_part_id": 179293,
  "null_boid": 181437,
  "null_weight": 104099,
  "null_bk_part_id": 124,
  "null_bk_part_key": 124,
  "null_api_item_type": 124,
  "null_brikick_name": 124,
  "null_part_name": 105896,
  "null_element_id": 176380,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181437`
- null_weight: `104099`
- corruption_pattern_count: `0`
