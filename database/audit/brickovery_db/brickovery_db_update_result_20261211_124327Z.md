# Brikick DB Post-Update Report

- created_at_utc: `20261211_124327Z`
- db_path: `database/brickovery.db`
- db_sha256: `fa6a555aeb18484b869772b680a2cfb03e2e63e04368707428bbd2db5db7726c`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261211_124317Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261211_124317Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "9d12bcc29a6ffa887db0c8db2c1fd36576b476d136de41a5eae03223501ffddd",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261211_124317Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212653,
    "items_db": 214536,
    "items_missing_in_db": 21,
    "codes_upstream": 87268,
    "codes_db": 259472,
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
  "csv_sha256": "bd42e9e441e58de5ffa0831533379d4d690ba9b7e68ada84b286fd5ae27510bb",
  "csv_size_bytes": 26963993,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261211_124317Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212653,
  "items_db": 214536,
  "items_missing_in_db": 21,
  "codes_upstream": 87268,
  "codes_db": 259472,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 21,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259493,
  "distinct_bl_part_id": 179196,
  "null_boid": 181313,
  "null_weight": 103975,
  "null_bk_part_id": 21,
  "null_bk_part_key": 21,
  "null_api_item_type": 21,
  "null_brikick_name": 21,
  "null_part_name": 105772,
  "null_element_id": 176256,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181313`
- null_weight: `103975`
- corruption_pattern_count: `0`
