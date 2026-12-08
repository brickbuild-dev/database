# Brikick DB Post-Update Report

- created_at_utc: `20261208_090214Z`
- db_path: `database/brickovery.db`
- db_sha256: `5153836144a2c42a02ea858ab124e9d4a376213f08e0938392a8690ae2da0844`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261208_090202Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261208_090202Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "612b2f91f6aa394fad348b5e611cffa34e1b25552527eadb128aab2325a4a15a",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261208_090202Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212600,
    "items_db": 214493,
    "items_missing_in_db": 5,
    "codes_upstream": 87266,
    "codes_db": 259425,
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
  "csv_sha256": "7c4b5a22b5c54519eaadb06b7246d1fcce2c6a3aab1fdb30457a02d118504aa8",
  "csv_size_bytes": 26961244,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261208_090202Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212600,
  "items_db": 214493,
  "items_missing_in_db": 5,
  "codes_upstream": 87266,
  "codes_db": 259425,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 5,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259430,
  "distinct_bl_part_id": 179157,
  "null_boid": 181250,
  "null_weight": 103913,
  "null_bk_part_id": 5,
  "null_bk_part_key": 5,
  "null_api_item_type": 5,
  "null_brikick_name": 5,
  "null_part_name": 105709,
  "null_element_id": 176193,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181250`
- null_weight: `103913`
- corruption_pattern_count: `0`
