# Brikick DB Post-Update Report

- created_at_utc: `20261224_040400Z`
- db_path: `database/brickovery.db`
- db_sha256: `ab6431be7ac7171d609674737c03a09561bab60b34cedc3dff1f6d76c1c2746c`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261224_040350Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261224_040350Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "f713f98856ccfa5f93f6a7016f7b1fcf43fa57f017e80035ed683865fb97b4b1",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261224_040350Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212854,
    "items_db": 214717,
    "items_missing_in_db": 53,
    "codes_upstream": 87305,
    "codes_db": 259669,
    "codes_missing_in_db": 17,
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
  "csv_sha256": "2667bd18acbdf6773ab1252b53a4748f91f3227d62bcd04df269d58b72df8b13",
  "csv_size_bytes": 26975328,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261224_040350Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212854,
  "items_db": 214717,
  "items_missing_in_db": 53,
  "codes_upstream": 87305,
  "codes_db": 259669,
  "codes_missing_in_db": 17,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 53,
  "db_inserted_codes": 17
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259739,
  "distinct_bl_part_id": 179358,
  "null_boid": 181559,
  "null_weight": 104208,
  "null_bk_part_id": 70,
  "null_bk_part_key": 70,
  "null_api_item_type": 70,
  "null_brikick_name": 70,
  "null_part_name": 106018,
  "null_element_id": 176502,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `181559`
- null_weight: `104208`
- corruption_pattern_count: `0`
