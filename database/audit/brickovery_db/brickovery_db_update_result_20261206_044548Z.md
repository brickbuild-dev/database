# Brikick DB Post-Update Report

- created_at_utc: `20261206_044548Z`
- db_path: `database/brickovery.db`
- db_sha256: `0f26e566f818e27fc09073d839c6ff221f33c451bcbd9ddf8f9c28385df125a3`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261206_044538Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261206_044538Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "d9566b53ba973ad0d9fccfda91a353e2736037f4ff72581e6e856b48ddf158f4",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261206_044538Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212564,
    "items_db": 214425,
    "items_missing_in_db": 37,
    "codes_upstream": 87263,
    "codes_db": 259344,
    "codes_missing_in_db": 13,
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
  "csv_sha256": "00f1c21a8c2ee42a85b626181f38d8f6aae24fea47867daea9a00548fa257b54",
  "csv_size_bytes": 26956631,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261206_044538Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212564,
  "items_db": 214425,
  "items_missing_in_db": 37,
  "codes_upstream": 87263,
  "codes_db": 259344,
  "codes_missing_in_db": 13,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 37,
  "db_inserted_codes": 13
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259394,
  "distinct_bl_part_id": 179122,
  "null_boid": 181214,
  "null_weight": 103889,
  "null_bk_part_id": 50,
  "null_bk_part_key": 50,
  "null_api_item_type": 50,
  "null_brikick_name": 50,
  "null_part_name": 105673,
  "null_element_id": 176157,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181214`
- null_weight: `103889`
- corruption_pattern_count: `0`
