# Brikick DB Post-Update Report

- created_at_utc: `20261220_024856Z`
- db_path: `database/brickovery.db`
- db_sha256: `57f1cce87d8d7a0ff99f1fc87bc7c57386b73cbea09872fa363036b345646dc3`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261220_024844Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261220_024844Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "42f2eb7c123b881d7218a5c7067674a3398760f467d0bdec082d01427874ce11",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261220_024844Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212768,
    "items_db": 214680,
    "items_missing_in_db": 1,
    "codes_upstream": 87270,
    "codes_db": 259617,
    "codes_missing_in_db": 1,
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
  "csv_sha256": "223943533f52f97da8e014c8bf050137f2c0e86fb06cbbe39e5bd155aa0e29eb",
  "csv_size_bytes": 26972381,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261220_024844Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212768,
  "items_db": 214680,
  "items_missing_in_db": 1,
  "codes_upstream": 87270,
  "codes_db": 259617,
  "codes_missing_in_db": 1,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 1,
  "db_inserted_codes": 1
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259619,
  "distinct_bl_part_id": 179294,
  "null_boid": 181439,
  "null_weight": 104100,
  "null_bk_part_id": 2,
  "null_bk_part_key": 2,
  "null_api_item_type": 2,
  "null_brikick_name": 2,
  "null_part_name": 105898,
  "null_element_id": 176382,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181439`
- null_weight: `104100`
- corruption_pattern_count: `0`
