# Brikick DB Post-Update Report

- created_at_utc: `20261205_110351Z`
- db_path: `database/brickovery.db`
- db_sha256: `1eda3ff35d0c6ee5ae7201abab2a4ba00f96ffc66447628f02b0e23f59bfff70`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261205_110339Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261205_110339Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "3bf75ece7d554fa22bc88df5bb5c907b58d7296061f08a9cb5c9dc9d7c99f469",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261205_110339Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212528,
    "items_db": 214423,
    "items_missing_in_db": 2,
    "codes_upstream": 87249,
    "codes_db": 259342,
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
  "csv_sha256": "ca9e50f30866b9b3b77acd923c8aea1518ab3e02f2224e13299df1c5c72443f9",
  "csv_size_bytes": 26956522,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261205_110339Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212528,
  "items_db": 214423,
  "items_missing_in_db": 2,
  "codes_upstream": 87249,
  "codes_db": 259342,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 2,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259344,
  "distinct_bl_part_id": 179085,
  "null_boid": 181164,
  "null_weight": 103839,
  "null_bk_part_id": 2,
  "null_bk_part_key": 2,
  "null_api_item_type": 2,
  "null_brikick_name": 2,
  "null_part_name": 105623,
  "null_element_id": 176107,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181164`
- null_weight: `103839`
- corruption_pattern_count: `0`
