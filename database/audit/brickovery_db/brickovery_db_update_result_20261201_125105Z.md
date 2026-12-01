# Brikick DB Post-Update Report

- created_at_utc: `20261201_125105Z`
- db_path: `database/brickovery.db`
- db_sha256: `95f25cd055a50c142bb1cf69403271f176ef87e2451cba7a1567ef704a93c1ce`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261201_125057Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261201_125057Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "1d603e133847e2850beefab3c1578564cfebcb2018c6424521a86e767daf91e9",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261201_125057Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212498,
    "items_db": 214265,
    "items_missing_in_db": 129,
    "codes_upstream": 87247,
    "codes_db": 259178,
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
  "csv_sha256": "755d6a0af5ecbc5a39c7d4b646a2d77db17426ee323af140dc7835ef7e4b1687",
  "csv_size_bytes": 26947302,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261201_125057Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212498,
  "items_db": 214265,
  "items_missing_in_db": 129,
  "codes_upstream": 87247,
  "codes_db": 259178,
  "codes_missing_in_db": 1,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 129,
  "db_inserted_codes": 1
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259308,
  "distinct_bl_part_id": 179067,
  "null_boid": 181128,
  "null_weight": 103807,
  "null_bk_part_id": 130,
  "null_bk_part_key": 130,
  "null_api_item_type": 130,
  "null_brikick_name": 130,
  "null_part_name": 105587,
  "null_element_id": 176071,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181128`
- null_weight: `103807`
- corruption_pattern_count: `0`
