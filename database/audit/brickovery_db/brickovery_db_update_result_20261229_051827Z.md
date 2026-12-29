# Brikick DB Post-Update Report

- created_at_utc: `20261229_051827Z`
- db_path: `database/brickovery.db`
- db_sha256: `5e119f6ec5e66ccaa0d1c591a7b2409809d88d5bdba2b0f0af63f18d25c01cfb`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261229_051815Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261229_051815Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "e1fb5a5f546fb9942fc6a9f258f0227f9bba3812127b001ac220cc84d0ef9f6a",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261229_051815Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 213255,
    "items_db": 215116,
    "items_missing_in_db": 134,
    "codes_upstream": 87338,
    "codes_db": 260115,
    "codes_missing_in_db": 14,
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
  "csv_sha256": "95b14b020dfedf027361ac40e088d894aa878c8d7b2db71fcd79095617a2bc66",
  "csv_size_bytes": 27000120,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261229_051815Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 213255,
  "items_db": 215116,
  "items_missing_in_db": 134,
  "codes_upstream": 87338,
  "codes_db": 260115,
  "codes_missing_in_db": 14,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 134,
  "db_inserted_codes": 14
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 260263,
  "distinct_bl_part_id": 179808,
  "null_boid": 182083,
  "null_weight": 104699,
  "null_bk_part_id": 148,
  "null_bk_part_key": 148,
  "null_api_item_type": 148,
  "null_brikick_name": 148,
  "null_part_name": 106542,
  "null_element_id": 177026,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `182083`
- null_weight: `104699`
- corruption_pattern_count: `0`
