# Data Sources, Licensing and Access

This project combines three public U.S. federal datasets at the county level. This page records where each one comes from, how to get it, how to credit it and what its reuse terms allow. Terms were checked on the source websites on 2026-12-08.

## Summary

| Source | Publisher | Terms | Raw copy in repo | Size |
|---|---|---|---|---|
| CDC PLACES, County Data 2024 release | CDC | Public Domain (dataset license field) | `data/raw/places/places_county_2024.csv` | 3.2 MB |
| ACS 5-Year Estimates, 2018-2022 | U.S. Census Bureau | U.S. Government work; Census Data API Terms of Service | `data/raw/acs/acs5_2022_county.json` | 0.2 MB |
| Food Environment Atlas | USDA Economic Research Service | CC BY 4.0 (data.gov catalog record) | `data/raw/atlas/food_environment_atlas_csv.zip` | 6.3 MB |

All raw inputs are committed to GitHub. No file is over 50 MB, so no Box folder or other external storage is needed. Each source folder has a `manifest.json` recording the download URL, query parameters, access date (2026-11-19) and SHA-256 checksum.

## 1. CDC PLACES: Local Data for Better Health, County Data 2024 release

- **Dataset page:** https://data.cdc.gov/d/fu4u-a9bh (dataset ID `fu4u-a9bh`)
- **Endpoint used:** `https://data.cdc.gov/resource/fu4u-a9bh.csv` with `$where=measureid in('DIABETES','OBESITY')`, `$order=locationid,measureid,datavaluetypeid`, `$limit=50000`
- **Fields used:** diabetes and obesity prevalence, age-adjusted (`datavaluetypeid = AgeAdjPrv`), plus county FIPS, name, state and total population
- **Data years:** The 2024 release uses 2022 BRFSS data for most measures and 2021 BRFSS data for a few. Our two measures carry `year = 2022`.
- **Access:** Public, no account or key needed. `scripts/places.py` downloads it.
- **License:** The dataset's metadata license is **"Public Domain"**.
- **Attribution:** Centers for Disease Control and Prevention, National Center for Chronic Disease Prevention and Health Promotion, Division of Population Health. *PLACES: Local Data for Better Health, County Data 2024 release.* https://data.cdc.gov/d/fu4u-a9bh. Accessed 2026-11-19.
- **Redistribution:** Allowed. We redistribute the filtered raw extract and our cleaned version.

## 2. U.S. Census Bureau: American Community Survey 5-Year Estimates (2018-2022)

- **Endpoint used:** `https://api.census.gov/data/2022/acs/acs5` with `get=NAME,B19013_001E,B19013_001M,B17001_001E,B17001_002E`, `for=county:*`, `in=state:*`
- **Variables used:** `B19013_001E` median household income and its margin of error `B19013_001M`; `B17001_001E` poverty status universe; `B17001_002E` population below the poverty level
- **Access:** The Census Data API asks for a free key with every query (sign up at https://api.census.gov/data/key_signup.html). `scripts/acs.py` reads it from the `CENSUS_API_KEY` environment variable and never writes it to a file or manifest. **A key is not needed to reproduce this project**, because the raw response is committed and `scripts/utils.py` skips the download when the file already exists. A key is needed only to re-download the data:
  ```bash
  export CENSUS_API_KEY=your_key
  rm data/raw/acs/acs5_2022_county.json
  python scripts/acs.py
  ```
- **License:** Works of the U.S. Government are not protected by copyright (17 U.S.C. § 105). Use of the API is governed by the Census Data API Terms of Service: https://www.census.gov/data/developers/about/terms-of-service.html
- **Terms we follow:**
  - The Terms of Service require this notice: *This product uses the Census Bureau Data API but is not endorsed or certified by the Census Bureau.*
  - Do not use the data to identify any individual person, household, business or other entity. Our data are published county-level aggregates only.
  - Do not modify or misrepresent the content while still naming the Census Bureau as the source. Our derived values (such as poverty rate) are labeled as our own calculations.
- **Attribution** (Census API citation format, https://www.census.gov/about/policies/citation.html): U.S. Census Bureau, "American Community Survey 5-Year Estimates," 2022, <https://api.census.gov/data/2022/acs/acs5>, accessed on November 19, 2026.
- **Redistribution:** We redistribute the raw API response and cleaned tables with the notice and citation above.

## 3. USDA Economic Research Service: Food Environment Atlas

- **Product page:** https://www.ers.usda.gov/data-products/food-environment-atlas
- **Download page:** https://www.ers.usda.gov/data-products/food-environment-atlas/data-access-and-documentation-downloads (current CSV files last updated 7/30/2025)
- **File used:** `https://www.ers.usda.gov/media/5570/food-environment-atlas-csv-files.zip?v=71038`, member `StateAndCountyData.csv`
- **Variables used:** `GROCPTH16` (grocery stores per 1,000 population, 2016) and `GROC16` (grocery store count, 2016). Values of -9999 and -8888 are treated as missing.
- **Access:** Public, no account or key needed. `scripts/atlas.py` downloads it.
- **License:** The data.gov catalog record lists the license as **Creative Commons Attribution 4.0 (CC BY 4.0)**: https://catalog.data.gov/dataset/food-environment-atlas. The ERS site itself does not state a license, and as a U.S. Government work the Atlas is also covered by 17 U.S.C. § 105. Some Atlas indicators come from other public sources, but the variables we use are store counts and rates that ERS publishes in the Atlas.
- **Attribution** (ERS recommended citation, plus the version we used): U.S. Department of Agriculture, Economic Research Service. *Food Environment Atlas.* CSV files last updated 7/30/2025. Accessed 2026-11-19.
- **Redistribution:** Allowed under CC BY 4.0 with attribution. We redistribute the unmodified zip and a cleaned extract, and we say that the cleaned extract is modified.

## Our redistributed and derived data

The files in `data/processed/` and `outputs/` are derived from these three sources. They are subject to the source terms above, and anyone reusing them should cite all three sources. The project's code license (if one is added in `LICENSE`) covers our code only. It does not relicense any third-party data.

## Verifying the raw files

The pipeline checks each raw file against the SHA-256 in its `manifest.json` and prints a warning if they differ. To check by hand:

```bash
sha256sum data/raw/places/places_county_2024.csv data/raw/acs/acs5_2022_county.json data/raw/atlas/food_environment_atlas_csv.zip
```

Expected values:

| File | SHA-256 |
|---|---|
| `places_county_2024.csv` | `74f285b95402399ed8d3f6853a555241fd7573ba2b6ebba7a664fb7e29475f39` |
| `acs5_2022_county.json` | `45a9688df7b8c6640a6e61bebfadab5f0df7224f2f342d2ab2a4ddec1ab64ad2` |
| `food_environment_atlas_csv.zip` | `beedccf049f81036143527a59f6160ef52fa716cc6e8bc1605036d8abab12c3d` |

Source data may be revised after our access date. A re-download that does not match these checksums is considered a different version, its results may differ from the ones reported here.
