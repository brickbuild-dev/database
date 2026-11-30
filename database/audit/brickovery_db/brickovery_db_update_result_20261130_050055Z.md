# Brikick DB Post-Update Report

- created_at_utc: `20261130_050055Z`
- db_path: `database/brickovery.db`
- db_sha256: `d5ca244aa7efb02ac73568f9efb51343508cdc6a0fc7d9917b368b882dd63b3e`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261130_050044Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261130_050044Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "30a9a2605f15f7842c26cca77f6fac227045a5d3b87b642ba0056f79fb2ba8b8",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261130_050044Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212369,
    "items_db": 214143,
    "items_missing_in_db": 122,
    "codes_upstream": 87246,
    "codes_db": 259017,
    "codes_missing_in_db": 39,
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
  "csv_sha256": "69c58ab05891b07b8623f537efd51ef9594e516e0b1f3a7eade688ab239fc41c",
  "csv_size_bytes": 26938273,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261130_050044Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212369,
  "items_db": 214143,
  "items_missing_in_db": 122,
  "codes_upstream": 87246,
  "codes_db": 259017,
  "codes_missing_in_db": 39,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 122,
  "db_inserted_codes": 39
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259178,
  "distinct_bl_part_id": 178941,
  "null_boid": 180998,
  "null_weight": 103704,
  "null_bk_part_id": 161,
  "null_bk_part_key": 161,
  "null_api_item_type": 161,
  "null_brikick_name": 161,
  "null_part_name": 105457,
  "null_element_id": 175941,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `180998`
- null_weight: `103704`
- corruption_pattern_count: `0`
