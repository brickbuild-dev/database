# Brikick DB Post-Update Report

- created_at_utc: `20261225_125931Z`
- db_path: `database/brickovery.db`
- db_sha256: `b043f0eb14315fed87e82935d547f4f24a2c425397271d375d64dc19d5f50009`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261225_125920Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261225_125920Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "0df4729cab0dbc49fb460ae0fd8f3e276438abbd2c4f070aa7811a24757d7ae3",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261225_125920Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212863,
    "items_db": 214774,
    "items_missing_in_db": 6,
    "codes_upstream": 87315,
    "codes_db": 259752,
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
  "csv_sha256": "4efeac865a05426b0fdc2fd28cccb2c20a4f41fd3ef6e0e43d913d16cb34a082",
  "csv_size_bytes": 26980134,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261225_125920Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212863,
  "items_db": 214774,
  "items_missing_in_db": 6,
  "codes_upstream": 87315,
  "codes_db": 259752,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 6,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259758,
  "distinct_bl_part_id": 179367,
  "null_boid": 181578,
  "null_weight": 104206,
  "null_bk_part_id": 6,
  "null_bk_part_key": 6,
  "null_api_item_type": 6,
  "null_brikick_name": 6,
  "null_part_name": 106037,
  "null_element_id": 176521,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181578`
- null_weight: `104206`
- corruption_pattern_count: `0`
