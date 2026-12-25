# Brikick DB Post-Update Report

- created_at_utc: `20261225_035054Z`
- db_path: `database/brickovery.db`
- db_sha256: `79261c7415cdef37dfdbbf28ff38908c2f86ed04d4847e75aa4ff1c07813871e`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261225_035044Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261225_035044Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "962edaafd9f652479abfe9b1cf15ec15cd6b5d74c7ca3220e5cfa5c18e116bc2",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261225_035044Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212857,
    "items_db": 214770,
    "items_missing_in_db": 4,
    "codes_upstream": 87315,
    "codes_db": 259739,
    "codes_missing_in_db": 10,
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
  "csv_sha256": "33de09a1936f59f1d6c9b14d7d0a32518fc5eda2392f0215d7a4f88cec44d9e5",
  "csv_size_bytes": 26979377,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261225_035044Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212857,
  "items_db": 214770,
  "items_missing_in_db": 4,
  "codes_upstream": 87315,
  "codes_db": 259739,
  "codes_missing_in_db": 10,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 4,
  "db_inserted_codes": 9
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259752,
  "distinct_bl_part_id": 179362,
  "null_boid": 181572,
  "null_weight": 104206,
  "null_bk_part_id": 13,
  "null_bk_part_key": 13,
  "null_api_item_type": 13,
  "null_brikick_name": 13,
  "null_part_name": 106031,
  "null_element_id": 176515,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181572`
- null_weight: `104206`
- corruption_pattern_count: `0`
