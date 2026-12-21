# Brikick DB Post-Update Report

- created_at_utc: `20261221_030334Z`
- db_path: `database/brickovery.db`
- db_sha256: `6a43c7f1dc41fabbf297098e7b73816841b8595632f810fda1ebe418b19bc6f5`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261221_030326Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261221_030326Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "01a196638819b809b00c2e393dd01d7e9124685c119486dd3c8624307b1d9349",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261221_030326Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212785,
    "items_db": 214681,
    "items_missing_in_db": 20,
    "codes_upstream": 87288,
    "codes_db": 259619,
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
  "csv_sha256": "0814a447db83bced88b23275e5a6bee92edecafe5c4c06cbbc229aaf4ce0ccf3",
  "csv_size_bytes": 26972495,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261221_030326Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212785,
  "items_db": 214681,
  "items_missing_in_db": 20,
  "codes_upstream": 87288,
  "codes_db": 259619,
  "codes_missing_in_db": 14,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 20,
  "db_inserted_codes": 14
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259653,
  "distinct_bl_part_id": 179312,
  "null_boid": 181473,
  "null_weight": 104134,
  "null_bk_part_id": 34,
  "null_bk_part_key": 34,
  "null_api_item_type": 34,
  "null_brikick_name": 34,
  "null_part_name": 105932,
  "null_element_id": 176416,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181473`
- null_weight: `104134`
- corruption_pattern_count: `0`
