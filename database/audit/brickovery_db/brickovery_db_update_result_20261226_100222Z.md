# Brikick DB Post-Update Report

- created_at_utc: `20261226_100222Z`
- db_path: `database/brickovery.db`
- db_sha256: `b3478ced51f9c914184631043bc1620839f82c41e4530ba5a04c19a90f586f47`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261226_100211Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261226_100211Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "5b266135603743d657bbc4349716b36a0d2ab9abf2faef01a85e105a9f4e4f30",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261226_100211Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212941,
    "items_db": 214854,
    "items_missing_in_db": 4,
    "codes_upstream": 87315,
    "codes_db": 259832,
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
  "csv_sha256": "800840242a573404859fd5f997abce407c85fae9147f6f6fe426560b74a178dd",
  "csv_size_bytes": 26984569,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261226_100211Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212941,
  "items_db": 214854,
  "items_missing_in_db": 4,
  "codes_upstream": 87315,
  "codes_db": 259832,
  "codes_missing_in_db": 0,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 4,
  "db_inserted_codes": 0
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259836,
  "distinct_bl_part_id": 179435,
  "null_boid": 181656,
  "null_weight": 104284,
  "null_bk_part_id": 4,
  "null_bk_part_key": 4,
  "null_api_item_type": 4,
  "null_brikick_name": 4,
  "null_part_name": 106115,
  "null_element_id": 176599,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181656`
- null_weight: `104284`
- corruption_pattern_count: `0`
