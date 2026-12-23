# Brikick DB Post-Update Report

- created_at_utc: `20261223_040050Z`
- db_path: `database/brickovery.db`
- db_sha256: `d9ac99d8621a29ec5ed6a75cd1742ccefda5d1dc278d85fd6ee8654c644eb69e`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261223_040041Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261223_040041Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "1d6682b20a6999bf08fec80eaa7ee4a6d9d91c40e6f1d87ce8b3a819b201870e",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261223_040041Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212801,
    "items_db": 214706,
    "items_missing_in_db": 11,
    "codes_upstream": 87288,
    "codes_db": 259658,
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
  "csv_sha256": "4a111bc20ceec4413b60011568d1e6b4c92c34ae971ebdb32cdf4b88c6462509",
  "csv_size_bytes": 26974683,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261223_040041Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212801,
  "items_db": 214706,
  "items_missing_in_db": 11,
  "codes_upstream": 87288,
  "codes_db": 259658,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 11,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259669,
  "distinct_bl_part_id": 179325,
  "null_boid": 181489,
  "null_weight": 104138,
  "null_bk_part_id": 11,
  "null_bk_part_key": 11,
  "null_api_item_type": 11,
  "null_brikick_name": 11,
  "null_part_name": 105948,
  "null_element_id": 176432,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181489`
- null_weight: `104138`
- corruption_pattern_count: `0`
