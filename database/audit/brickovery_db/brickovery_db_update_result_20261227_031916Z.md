# Brikick DB Post-Update Report

- created_at_utc: `20261227_031916Z`
- db_path: `database/brickovery.db`
- db_sha256: `d3163312385f8af766f60f0c760134f55273749b1aad3abab83b9d2ae813080b`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261227_031906Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261227_031906Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "ba85f8b9f8bfe15c5d0115e9a461d4538bae55a9495cac43b628d9f00b9efc66",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261227_031906Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 213074,
    "items_db": 214858,
    "items_missing_in_db": 142,
    "codes_upstream": 87320,
    "codes_db": 259836,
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
  "csv_sha256": "e3295b4c9cbed0681334b9fe476cfc811a6166efbc6247794f8756f53396e47f",
  "csv_size_bytes": 26984787,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261227_031906Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 213074,
  "items_db": 214858,
  "items_missing_in_db": 142,
  "codes_upstream": 87320,
  "codes_db": 259836,
  "codes_missing_in_db": 5,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 142,
  "db_inserted_codes": 4
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259982,
  "distinct_bl_part_id": 179573,
  "null_boid": 181802,
  "null_weight": 104430,
  "null_bk_part_id": 146,
  "null_bk_part_key": 146,
  "null_api_item_type": 146,
  "null_brikick_name": 146,
  "null_part_name": 106261,
  "null_element_id": 176745,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181802`
- null_weight: `104430`
- corruption_pattern_count: `0`
