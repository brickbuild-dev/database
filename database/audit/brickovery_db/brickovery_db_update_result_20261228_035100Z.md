# Brikick DB Post-Update Report

- created_at_utc: `20261228_035100Z`
- db_path: `database/brickovery.db`
- db_sha256: `4b41bd46f128db730b402aabe1bc9492d3d96d192570ebbd0bf702d7a7aedd77`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261228_035051Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261228_035051Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "8493e7465783fb881a80673d63ce28fcb4aeac74d4650bcea3949390ef62a324",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261228_035051Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 213189,
    "items_db": 215000,
    "items_missing_in_db": 116,
    "codes_upstream": 87337,
    "codes_db": 259982,
    "codes_missing_in_db": 17,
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
  "csv_sha256": "ce403f55ce0ade1ac30593f063987355aac019ddf07aa9a3bdc15363f22980e5",
  "csv_size_bytes": 26992736,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261228_035051Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 213189,
  "items_db": 215000,
  "items_missing_in_db": 116,
  "codes_upstream": 87337,
  "codes_db": 259982,
  "codes_missing_in_db": 17,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 116,
  "db_inserted_codes": 17
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 260115,
  "distinct_bl_part_id": 179681,
  "null_boid": 181935,
  "null_weight": 104563,
  "null_bk_part_id": 133,
  "null_bk_part_key": 133,
  "null_api_item_type": 133,
  "null_brikick_name": 133,
  "null_part_name": 106394,
  "null_element_id": 176878,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181935`
- null_weight: `104563`
- corruption_pattern_count: `0`
