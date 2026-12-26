# Brikick DB Post-Update Report

- created_at_utc: `20261226_034713Z`
- db_path: `database/brickovery.db`
- db_sha256: `9ab94b2ae99f57017681b6f7c23a065e48096f38313f299dfd296b4a7b3fe012`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261226_034704Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261226_034704Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "6be071c7a7139e88c9c9fc025e4dc3353d5f1b659e64a2d90d9897730a9ff58b",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261226_034704Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212937,
    "items_db": 214780,
    "items_missing_in_db": 74,
    "codes_upstream": 87315,
    "codes_db": 259758,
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
  "csv_sha256": "6fc22441798496d8cc4257458ad1ddcb9331f449ce66138a95122d1c484d9cde",
  "csv_size_bytes": 26980478,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261226_034704Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212937,
  "items_db": 214780,
  "items_missing_in_db": 74,
  "codes_upstream": 87315,
  "codes_db": 259758,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 74,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259832,
  "distinct_bl_part_id": 179431,
  "null_boid": 181652,
  "null_weight": 104280,
  "null_bk_part_id": 74,
  "null_bk_part_key": 74,
  "null_api_item_type": 74,
  "null_brikick_name": 74,
  "null_part_name": 106111,
  "null_element_id": 176595,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181652`
- null_weight: `104280`
- corruption_pattern_count: `0`
