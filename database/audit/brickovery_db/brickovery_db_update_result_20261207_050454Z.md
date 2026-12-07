# Brikick DB Post-Update Report

- created_at_utc: `20261207_050454Z`
- db_path: `database/brickovery.db`
- db_sha256: `aefd7addd01f37f14665d5a44ab7e9ae68ed6a4498ddb02b0197425697cde997`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261207_050444Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261207_050444Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "535ecf69a5fc63c5b754830b1e3fc1cc3160f73a0bbc5a13182a52edbcf43b28",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261207_050444Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212595,
    "items_db": 214464,
    "items_missing_in_db": 29,
    "codes_upstream": 87264,
    "codes_db": 259396,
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
  "csv_sha256": "ab3c4f6627eb4463d090a932b1f49464c99f305af19e98e3d12df5e29cdb7e09",
  "csv_size_bytes": 26959606,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261207_050444Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212595,
  "items_db": 214464,
  "items_missing_in_db": 29,
  "codes_upstream": 87264,
  "codes_db": 259396,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 29,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259425,
  "distinct_bl_part_id": 179152,
  "null_boid": 181245,
  "null_weight": 103908,
  "null_bk_part_id": 29,
  "null_bk_part_key": 29,
  "null_api_item_type": 29,
  "null_brikick_name": 29,
  "null_part_name": 105704,
  "null_element_id": 176188,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181245`
- null_weight: `103908`
- corruption_pattern_count: `0`
