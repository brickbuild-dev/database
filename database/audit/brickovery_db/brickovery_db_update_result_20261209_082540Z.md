# Brikick DB Post-Update Report

- created_at_utc: `20261209_082540Z`
- db_path: `database/brickovery.db`
- db_sha256: `b3bd904d904f2c12ef233294af3566244b309daea4e24582c8a9ac7612ecb344`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261209_082531Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261209_082531Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "0677daa02a3895eb058c108da3232d4e79c6c7526c378e4f3468a2ad1ea3c1fb",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261209_082531Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212603,
    "items_db": 214498,
    "items_missing_in_db": 10,
    "codes_upstream": 87268,
    "codes_db": 259430,
    "codes_missing_in_db": 4,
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
  "csv_sha256": "517591a24e2783d234088d99f77b9262c1a7ea7fcaaab3733d4dbba89178b1fa",
  "csv_size_bytes": 26961539,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261209_082531Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212603,
  "items_db": 214498,
  "items_missing_in_db": 10,
  "codes_upstream": 87268,
  "codes_db": 259430,
  "codes_missing_in_db": 4,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 10,
  "db_inserted_codes": 4
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259444,
  "distinct_bl_part_id": 179167,
  "null_boid": 181264,
  "null_weight": 103927,
  "null_bk_part_id": 14,
  "null_bk_part_key": 14,
  "null_api_item_type": 14,
  "null_brikick_name": 14,
  "null_part_name": 105723,
  "null_element_id": 176207,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181264`
- null_weight: `103927`
- corruption_pattern_count: `0`
