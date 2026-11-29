# Brikick DB Post-Update Report

- created_at_utc: `20261129_042441Z`
- db_path: `database/brickovery.db`
- db_sha256: `09dacfc342d527e228afb3da84fc0eab89768cc5040b03af4063a1a5292488d5`
- db_size_bytes: `58519552`
- reason: `semantic_delta`
- pre_meta_path: `database/backups/brickovery_db/brickovery_db_backup_20261129_042433Z.meta.json`
- apply_json_path: `.semantic_apply.json`

## Pre-Update Backup Meta (JSON)

```json
{
  "created_at_utc": "20261129_042433Z",
  "reason": "semantic_delta",
  "db_path": "database/brickovery.db",
  "db_sha256": "2a7a8ea8edbc6341fb7c14346f1313f62841aa007b9f2bd2f35821b37bd319f7",
  "db_size_bytes": 58519552,
  "backup_file": "database/backups/brickovery_db/brickovery_db_backup_20261129_042433Z.sqlite.gz",
  "backup_file_format": "sqlite.gz",
  "context_json": ".semantic_check.json",
  "context": {
    "semantic_new_data": true,
    "items_upstream": 212256,
    "items_db": 214115,
    "items_missing_in_db": 28,
    "codes_upstream": 87208,
    "codes_db": 258988,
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
  "csv_sha256": "49c79554348420195eb9be9d773a16290d2152d7cf110d834159dcc845aaaf89",
  "csv_size_bytes": 26936634,
  "csv_backup_file": "database/backups/brickovery_db/brickovery_db_csv_backup_20261129_042433Z.csv.gz"
}
```

## Apply Delta Result (JSON)

```json
{
  "semantic_new_data": true,
  "items_upstream": 212256,
  "items_db": 214115,
  "items_missing_in_db": 28,
  "codes_upstream": 87208,
  "codes_db": 258988,
  "codes_missing_in_db": 1,
  "unknown_color_tokens": [
    "Royal Blue",
    "Speckle Copper",
    "Speckle Gold",
    "Speckle Silver"
  ],
  "unknown_color_tokens_count": 4,
  "copied_upstream_files": true,
  "db_inserted_items": 28,
  "db_inserted_codes": 1
}
```

## DB Metrics

```json
{
  "tables_count": 2,
  "brickovery_db_rows": 259017,
  "distinct_bl_part_id": 178821,
  "null_boid": 180837,
  "null_weight": 103543,
  "null_bk_part_id": 29,
  "null_bk_part_key": 29,
  "null_api_item_type": 29,
  "null_brikick_name": 29,
  "null_part_name": 105296,
  "null_element_id": 175780,
  "corruption_pattern_count": 0,
  "corruption_samples": []
}
```

## Critical Signals

- null_boid: `180837`
- null_weight: `103543`
- corruption_pattern_count: `0`
