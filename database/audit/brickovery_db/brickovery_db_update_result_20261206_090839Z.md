# Brikick DB Post-Update Report

- created_at_utc: `20261206_090839Z`
- db_path: `database/brickovery.db`
- db_sha256: `7cf7300db0a4cfb7294fa58f20eed298105e8cc632924e2bc596c9f8977f5c53`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261206_090828Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261206_090828Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "222d675dfe914ea5bb62205be5a2e3e54322fa1c4205ba4129295013c4aec528",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261206_090828Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212566,
    "items_db": 214462,
    "items_missing_in_db": 2,
    "codes_upstream": 87263,
    "codes_db": 259394,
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
  "csv_sha256": "fd97387c7869094f2edd8e3744902897bd47ce19e9ea57376d3131e87524c580",
  "csv_size_bytes": 26959483,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261206_090828Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212566,
  "items_db": 214462,
  "items_missing_in_db": 2,
  "codes_upstream": 87263,
  "codes_db": 259394,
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
  "brickovery_db_rows": 259396,
  "distinct_bl_part_id": 179123,
  "null_boid": 181216,
  "null_weight": 103879,
  "null_bk_part_id": 2,
  "null_bk_part_key": 2,
  "null_api_item_type": 2,
  "null_brikick_name": 2,
  "null_part_name": 105675,
  "null_element_id": 176159,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181216`
- null_weight: `103879`
- corruption_pattern_count: `0`
