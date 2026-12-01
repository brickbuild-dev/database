# Brikick DB Post-Update Report

- created_at_utc: `20261201_130547Z`
- db_path: `database/brickovery.db`
- db_sha256: `96340640b03ef4e392099f1bb9f035aa56a638d472f783b42792bb67ebc9eb10`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261201_130536Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261201_130536Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "533fba627e9c77a93c9f3dba7c4652144b1e15c5744815ec601db675cf8ec6bd",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261201_130536Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212502,
    "items_db": 214394,
    "items_missing_in_db": 4,
    "codes_upstream": 87247,
    "codes_db": 259308,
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
  "csv_sha256": "d5cc205ff9919ae1c93bb97f6b0671fa75674eee060208551b0e55157082b8c9",
  "csv_size_bytes": 26954520,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261201_130536Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212502,
  "items_db": 214394,
  "items_missing_in_db": 4,
  "codes_upstream": 87247,
  "codes_db": 259308,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 4,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259312,
  "distinct_bl_part_id": 179069,
  "null_boid": 181132,
  "null_weight": 103810,
  "null_bk_part_id": 4,
  "null_bk_part_key": 4,
  "null_api_item_type": 4,
  "null_brikick_name": 4,
  "null_part_name": 105591,
  "null_element_id": 176075,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181132`
- null_weight: `103810`
- corruption_pattern_count: `0`
