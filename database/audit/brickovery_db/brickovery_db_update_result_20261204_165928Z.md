# Brikick DB Post-Update Report

- created_at_utc: `20261204_165928Z`
- db_path: `database/brickovery.db`
- db_sha256: `2bdfbc1080d178b7b7f56ebafeab16bac10708fd0b51c00ff9433ed0bc614cc0`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261204_165920Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261204_165920Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "b60d776524228fc21dfc0d8cc0149c6711a81cea4be32e95e50f47b3b8af8d23",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261204_165920Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212526,
    "items_db": 214420,
    "items_missing_in_db": 3,
    "codes_upstream": 87251,
    "codes_db": 259339,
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
  "csv_sha256": "e17d9f4f3f80744b19c8aa4a5714ed9f97e96cf2404c64f2497cf6cfd54391e2",
  "csv_size_bytes": 26956339,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261204_165920Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212526,
  "items_db": 214420,
  "items_missing_in_db": 3,
  "codes_upstream": 87251,
  "codes_db": 259339,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 3,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259342,
  "distinct_bl_part_id": 179083,
  "null_boid": 181162,
  "null_weight": 103837,
  "null_bk_part_id": 3,
  "null_bk_part_key": 3,
  "null_api_item_type": 3,
  "null_brikick_name": 3,
  "null_part_name": 105621,
  "null_element_id": 176105,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181162`
- null_weight: `103837`
- corruption_pattern_count: `0`
