# Fresh-Clone Reproducibility Test

**Result: Passed.** The full workflow ran from a fresh clone with no cached inputs and no Census API key. All 14 committed CSV outputs were reproduced byte for byte. The 3 figures were regenerated with the same content but are not byte-identical to the committed PNGs (see below).

## Test details

| Item | Value |
|---|---|
| Date | 2026-12-09 |
| Tester | Eshan Velidandla |
| Commit tested | `a0cf940528ba2b369103323f47f3acbef3534c10` |
| OS | Windows 11 (10.0.26200) |
| Shell | Git Bash (GNU bash 5.2.37, git 2.47.1) |
| Python | 3.14.6 |
| Packages installed from `requirements.txt` | pandas 3.1.2, requests 2.34.2, matplotlib 3.11.2 |
| Census API key | Not set |

## Steps run

Run in a new folder outside the working checkout, following the README:

```bash
git clone https://github.com/EshanVelidandla/EZToGether.git EZToGether-test
cd EZToGether-test
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
bash run_all.sh
git status --short
```

## Outcome

`run_all.sh` exited with code 0. Its output:

```
==> places
Wrote outputs\quality\pre_places_checks.csv
Dropped 0 territory rows
==> acs
Dropped 78 territory rows
Wrote outputs\quality\pre_acs_checks.csv
Wrote data/processed/acs_clean.csv with 3144 counties
==> atlas
Wrote outputs\quality\pre_atlas_checks.csv
Dropped 0 territory rows
==> merge
Wrote outputs\quality\post_merged_checks.csv
Merged 3135 counties; 18 counties missing from at least one source
==> summarize
Wrote summary tables and all_checks.csv (4 check files)
==> plot
Wrote 3 figures
```

- **Input access:** All three raw files were found in `data/raw/`, so nothing was downloaded. No checksum warnings were printed, so each raw file matches the SHA-256 in its `manifest.json`.
- **No credentials needed:** The ACS step ran without `CENSUS_API_KEY` because the raw API response is committed.
- **Expected result:** The run ended with "Merged 3135 counties; 18 counties missing from at least one source" and "Wrote 3 figures", matching the README.
- **Tables:** `git status --short` showed no changes to any of the 14 committed CSVs: the 4 files in `data/processed/`, the 8 files in `outputs/quality/` and the 2 files in `outputs/tables/`. They are byte-identical to the committed versions.
- **Figures:** The 3 PNGs in `outputs/figures/` showed as modified. A visual comparison of `fig1_income_diabetes.png` showed the same points, axes, labels and titles. Pixel differences were spread across the plot area, consistent with anti-aliasing and text rendering, not data changes. Regenerating with matplotlib 3.10.9 (the version in `requirements-lock.txt`) still gave small pixel differences, so they likely come from the operating system, not the package version. Byte-identical PNGs across operating systems are not expected. Everything the figures plot comes from `county_merged.csv`, which matched exactly.

## Note on `requirements-lock.txt`

`pip install -r requirements-lock.txt` failed on Python 3.14 on Windows. The pinned `contourpy==1.3.2` has no prebuilt wheel for Python 3.14, and pip's fallback build from source requires Microsoft Visual Studio build tools. The lock file was tested on Python 3.10.12 (Linux), so use it with that Python version. `requirements.txt` installs on Python 3.14, and it is the file used for this test.
