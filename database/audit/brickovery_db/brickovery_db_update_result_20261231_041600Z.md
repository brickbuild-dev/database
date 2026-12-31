# Brikick DB Post-Update Report

- created_at_utc: `20261231_041600Z`
- db_path: `database/brickovery.db`
- db_sha256: `f8415868d533708fece45b71cc4104512fae77793d705af6f5b6082f2502417c`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261231_041548Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261231_041548Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "82fd7b00be345cf09872c1043827d5e7d6c2bde26bec19ca676389efd561e07b",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261231_041548Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 213473,
    "items_db": 215259,
    "items_missing_in_db": 211,
    "codes_upstream": 87669,
    "codes_db": 260273,
    "codes_missing_in_db": 330,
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
  "csv_sha256": "41aea5ebd00bce2e672e7d74f3f091463aa48008af1256551ca49fe3be6d553c",
  "csv_size_bytes": 27009056,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261231_041548Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 213473,
  "items_db": 215259,
  "items_missing_in_db": 211,
  "codes_upstream": 87669,
  "codes_db": 260273,
  "codes_missing_in_db": 330,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 211,
  "db_inserted_codes": 330
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 260814,
  "distinct_bl_part_id": 180011,
  "null_boid": 182634,
  "null_weight": 105249,
  "null_bk_part_id": 541,
  "null_bk_part_key": 541,
  "null_api_item_type": 541,
  "null_brikick_name": 541,
  "null_part_name": 107093,
  "null_element_id": 177577,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `182634`
- null_weight: `105249`
- corruption_pattern_count: `0`
