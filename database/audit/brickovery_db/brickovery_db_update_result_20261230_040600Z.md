# Brikick DB Post-Update Report

- created_at_utc: `20261230_040600Z`
- db_path: `database/brickovery.db`
- db_sha256: `6b9c87c835b939b0839e88b3657515d674b97a1d93a4f9bef0cace6ab66cf941`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261230_040550Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261230_040550Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "f5590aa6f93815c6b6828dd4b27bbcbbe0683c315f3bc8fa8d45e62f543f5478",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261230_040550Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 213261,
    "items_db": 215250,
    "items_missing_in_db": 9,
    "codes_upstream": 87339,
    "codes_db": 260263,
    "codes_missing_in_db": 2,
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
  "csv_sha256": "8ee3fbd35eb094d16f79e768fa557d3df7a4a2d66c363c241fdcb9d136ce2b99",
  "csv_size_bytes": 27008502,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261230_040550Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 213261,
  "items_db": 215250,
  "items_missing_in_db": 9,
  "codes_upstream": 87339,
  "codes_db": 260263,
  "codes_missing_in_db": 2,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 9,
  "db_inserted_codes": 1
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 260273,
  "distinct_bl_part_id": 179817,
  "null_boid": 182093,
  "null_weight": 104708,
  "null_bk_part_id": 10,
  "null_bk_part_key": 10,
  "null_api_item_type": 10,
  "null_brikick_name": 10,
  "null_part_name": 106552,
  "null_element_id": 177036,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `182093`
- null_weight: `104708`
- corruption_pattern_count: `0`
