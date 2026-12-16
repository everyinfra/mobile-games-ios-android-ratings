# Mobile Games Cross-Platform Android & iOS Ratings Dataset

> Comparative iOS App Store and Google Play rating distributions across mobile game titles — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-101-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`101` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/mobile-games-ios-android-ratings/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `ratings.parquet` | 101 | 0.00 MB | [Download Parquet](https://github.com/everyinfra/mobile-games-ios-android-ratings/releases |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `ratings.parquet` | 101 | 0.00 MB | Game Name, Developer, Genre, Rating |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/mobile-games-ios-android-ratings/releases/download/v2026.12/ratings.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("ratings.parquet")
```

## Schema Preview (`ratings.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Game Name` | `VARCHAR` |
| `Developer` | `VARCHAR` |
| `Genre` | `VARCHAR` |
| `Rating` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-mgrate-b&utm_source=github&utm_medium=dataset&utm_campaign=mobile-games-ios-android-ratings) — Pull live cross-platform app ratings and reviews via EveryInfra API & MCP.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset dem0nking/mobile-games-android-and-ios-rating-dataset and original public platform records) and enriched with reproducible refresh tooling._
