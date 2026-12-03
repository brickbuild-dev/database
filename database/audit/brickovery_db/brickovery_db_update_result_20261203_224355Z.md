# Brikick DB Post-Update Report

- created_at_utc: `20261203_224355Z`
- db_path: `database/brickovery.db`
- db_sha256: `9a704a4c5c6b1f43d7a2b1ef32cbd720167d3853bd7fdd6450d730d6171b7ae8`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261203_224344Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261203_224344Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "07ecbe9f869b13cd094df6444e15f83a5dd1c5310483f1aa0341b79dfd130e52",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261203_224344Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212523,
    "items_db": 214398,
    "items_missing_in_db": 22,
    "codes_upstream": 87251,
    "codes_db": 259312,
    "codes_missing_in_db": 5,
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
  "csv_sha256": "4bc520db95e20cad83e9bc327d43af33848472d7f207171ee60e69ad29a5e4d0",
  "csv_size_bytes": 26954743,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261203_224344Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212523,
  "items_db": 214398,
  "items_missing_in_db": 22,
  "codes_upstream": 87251,
  "codes_db": 259312,
  "codes_missing_in_db": 5,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 22,
  "db_inserted_codes": 5
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259339,
  "distinct_bl_part_id": 179081,
  "null_boid": 181159,
  "null_weight": 103837,
  "null_bk_part_id": 27,
  "null_bk_part_key": 27,
  "null_api_item_type": 27,
  "null_brikick_name": 27,
  "null_part_name": 105618,
  "null_element_id": 176102,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181159`
- null_weight: `103837`
- corruption_pattern_count: `0`
