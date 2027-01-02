# Brikick DB Post-Update Report

- created_at_utc: `20270102_040241Z`
- db_path: `database/brickovery.db`
- db_sha256: `9b7e16a4662f3a8cee8303b1b1b785d30d65c53ec3a180fad439f6dbff0665a3`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20270102_040230Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20270102_040230Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "7b75856b509e00681bfad3884a52a81f4bbd7fc0c3ec310eb4ae13608ce23335",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20270102_040230Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 214172,
    "items_db": 215470,
    "items_missing_in_db": 699,
    "codes_upstream": 87798,
    "codes_db": 260814,
    "codes_missing_in_db": 129,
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
  "csv_sha256": "1fb390ad5115439d4c5250b1a2c7639a5a7bae5a6fac2b955dc5fcb4a72ea070",
  "csv_size_bytes": 27039764,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20270102_040230Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 214172,
  "items_db": 215470,
  "items_missing_in_db": 699,
  "codes_upstream": 87798,
  "codes_db": 260814,
  "codes_missing_in_db": 129,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 699,
  "db_inserted_codes": 127
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 261640,
  "distinct_bl_part_id": 180317,
  "null_boid": 183460,
  "null_weight": 105785,
  "null_bk_part_id": 826,
  "null_bk_part_key": 826,
  "null_api_item_type": 826,
  "null_brikick_name": 826,
  "null_part_name": 107919,
  "null_element_id": 178403,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `183460`
- null_weight: `105785`
- corruption_pattern_count: `0`
