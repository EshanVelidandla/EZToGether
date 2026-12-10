# Income, Poverty, Grocery Access and Diabetes and Obesity in U.S. Counties

IS 477 Data Management, Fall 2026, University of Illinois Urbana-Champaign.

## Contributors

- Timothy George
- Grace Devathala
- Eshan Velidandla
- Zahi Rahman

## Summary

Diabetes and obesity rates vary a lot from one U.S. county to the next. We wanted to see whether counties with fewer economic resources also tend to have higher rates of these conditions, and whether access to grocery stores explains any of the difference. We asked four questions:

1. Are lower median household incomes associated with higher estimated diabetes and obesity prevalence?
2. How are county poverty rates related to these health outcomes?
3. Does grocery store availability show a relationship with diabetes or obesity after considering income and poverty?
4. How much county coverage and data quality do we lose when combining information from three agencies?

To answer them we combined three public federal datasets: CDC PLACES (2024 release) for age-adjusted diabetes and obesity prevalence, the Census Bureau's American Community Survey 2018-2022 5-year estimates for median household income and poverty, and the USDA Food Environment Atlas for grocery stores per 1,000 residents. All three report values by county, so we joined them on the five-digit county FIPS code.

Because IS 477 is a data curation course, most of the project is about getting from three raw downloads to one table we can trust, in a way someone else can rerun. Each source has its own script that downloads the raw file once, records its SHA-256 checksum, runs pre-integration quality checks and writes a cleaned table. A merge script joins the three tables, reports which counties did not match and why, and runs a second round of checks. Two more scripts produce summary tables and figures, and run_all.sh runs all six steps in order. Every check result is saved as a CSV, so the numbers in this report can be traced back to a file.

The merged table covers 3,135 counties in the 50 states and DC. Each cleaned source had 3,144 counties, so we kept 99.7% of them. The 18 county codes that did not match are almost all from Connecticut: in 2022 the Census Bureau replaced Connecticut's 8 counties with 9 planning regions, so the ACS and PLACES use the new codes while the 2016 grocery data uses the old ones. The other unmatched code is Alaska's former Valdez-Cordova Census Area, which was split in 2019. After the merge, one county is missing income (Loving County, Texas, where the Census suppressed the estimate) and 78 are missing grocery data.

Income and poverty were both clearly associated with the two health outcomes. The Spearman correlation between median household income and diabetes prevalence was -0.650, and between poverty rate and diabetes it was 0.724. The relationships with obesity were in the same direction but weaker (-0.566 for income, 0.506 for poverty). Grocery store availability was only weakly related to either outcome (-0.154 with diabetes, -0.067 with obesity).

These are county-level associations, not causes, and they do not describe individual people. The three sources also cover different years (health data from 2022, ACS from 2018-2022, grocery stores from 2016), and the PLACES estimates are themselves modeled partly from ACS data, which can make the income and poverty relationships look stronger than they are. We discuss these limits in the Findings and Future work sections.

## Data profile

All raw inputs are committed under [data/raw/](data/raw). None is larger than 50 MB, so no external storage is needed. Each source folder has a manifest.json that records the download URL, query parameters, access date (2026-11-19) and SHA-256 checksum. Source URLs, license terms and attribution are documented in more detail in [docs/data_sources.md](docs/data_sources.md), and every column of the cleaned and merged tables is defined in [docs/data_dictionary.md](docs/data_dictionary.md).

### CDC PLACES: Local Data for Better Health, County Data 2024 release

- File: [data/raw/places/places_county_2024.csv](data/raw/places/places_county_2024.csv) (3.2 MB), [manifest.json](data/raw/places/manifest.json)
- Source: https://data.cdc.gov/d/fu4u-a9bh, Socrata API endpoint https://data.cdc.gov/resource/fu4u-a9bh.csv
- Script: [scripts/places.py](scripts/places.py)

PLACES publishes model-based estimates of health measures for every U.S. county. We request only the DIABETES and OBESITY measures. The file is in long format: one row per county, measure and value type, with 12,580 rows and 22 columns. The columns we use are locationid (county FIPS), stateabbr, locationname, totalpopulation, year, measureid, datavaluetypeid and data_value. Each county appears with two value types, crude prevalence (CrdPrv) and age-adjusted prevalence (AgeAdjPrv). We use the age-adjusted values so that counties with older populations can be compared with younger ones. The file also contains a national row (locationid 59).

The 2024 release is modeled from 2022 Behavioral Risk Factor Surveillance System (BRFSS) survey data, and both of our measures carry year = 2022. Two things about how these numbers are made matter for our questions. They are based on self-reported height, weight and diagnosis, and self-reported weight tends to understate obesity. And the PLACES model uses ACS 2018-2022 data among its inputs, the same ACS period we use for income and poverty. The dataset's license field is Public Domain.

### U.S. Census Bureau: American Community Survey 5-Year Estimates, 2018-2022

- File: [data/raw/acs/acs5_2022_county.json](data/raw/acs/acs5_2022_county.json) (0.2 MB), [manifest.json](data/raw/acs/manifest.json)
- Source: https://api.census.gov/data/2022/acs/acs5
- Script: [scripts/acs.py](scripts/acs.py)

The ACS API returns JSON as a list of rows, with column names in the first row. Our query returns 3,222 rows: 3,144 counties and county equivalents in the 50 states and DC, plus 78 Puerto Rico municipios. The columns are NAME, state, county and four estimates:

- B19013_001E, median household income in 2022 dollars, and B19013_001M, its margin of error
- B17001_001E, the population for whom poverty status is determined
- B17001_002E, the number of people below the poverty level

We calculate the poverty rate ourselves from the last two. The API uses large negative numbers (such as -666666666) as annotation codes meaning an estimate is not available. These are 5-year estimates, so each value pools survey responses from 2018 through 2022, and estimates for small counties have wide margins of error.

The data are a U.S. Government work and not under copyright. Use of the API is governed by the Census Data API Terms of Service, which ask that products credit the API and not imply endorsement (see References). The API asks for a free key with each query; [scripts/acs.py](scripts/acs.py) reads it from the CENSUS_API_KEY environment variable and never writes it to a file. A key is not needed to reproduce our results because the raw response is committed.

### USDA Economic Research Service: Food Environment Atlas

- File: [data/raw/atlas/food_environment_atlas_csv.zip](data/raw/atlas/food_environment_atlas_csv.zip) (6.3 MB), [manifest.json](data/raw/atlas/manifest.json)
- Source: https://www.ers.usda.gov/data-products/food-environment-atlas, CSV files last updated 2025-07-30
- Script: [scripts/atlas.py](scripts/atlas.py)

The zip holds StateAndCountyData.csv, VariableList.csv and the ERS readme. StateAndCountyData.csv is in long format with columns FIPS, State, County, Variable_Code and Value: 957,753 rows covering 304 variables. We read it straight from the zip and use two variables, GROCPTH16 (grocery stores per 1,000 residents, 2016) and GROC16 (number of grocery stores, 2016). The Atlas marks unavailable values as blank, N/A or -9999, and uses -8888 for counties that did not exist in a given year.

The Atlas has grocery data for 2016 (GROCPTH16) and 2020 (GROCPTH20). We chose the year with a fixed rule: take the most recent year whose number of counties with a real value (a number of 0 or more) is at least 90% of the best year's count. GROCPTH16 has values for 3,066 counties and GROCPTH20 for only 2,234, below the 2,759 threshold, so we use 2016.

The ERS grocery count excludes convenience stores, supercenters and warehouse clubs, so it can understate food access in rural counties where a supercenter is the main place to buy food. It says nothing about distance to stores, prices or car access. The data.gov catalog record lists the Atlas license as Creative Commons Attribution 4.0.

### How the committed raw copies were obtained

The ACS file is the exact API response, and a later live download by Eshan matched it byte for byte. The PLACES and Atlas copies were prepared differently, because the network where our early baseline run was done blocked both sites. The PLACES file was built from CDC's website export of the same 2024 release: it was filtered to the two measures, given the API's lowercase column names, had the thousands separators removed from the population columns and was sorted the way the API query sorts. The Atlas zip was rebuilt from the official extracted CSV files. The data values are the same, but these two files are not byte-identical to what the download scripts would fetch today, so a fresh download will not match the recorded checksums.

### Derived data

[data/processed/county_merged.csv](data/processed/county_merged.csv) has one row per county: 3,135 rows and 17 columns (FIPS, names, the two health measures, population, income and its margin of error, poverty counts and rate, grocery rate and count, and the reference year and variable for the grocery data). The three per-source cleaned files are in [data/processed/](data/processed). Project-level metadata is in [metadata.json](metadata.json).

### Ethical and legal considerations

All three sources are public federal data, and all of our data are county-level aggregates with no information about individual people. Because of this, our results cannot be read as statements about individuals: a county with high poverty and high diabetes prevalence does not mean that the poor residents are the ones with diabetes. We redistribute the raw files and our cleaned tables under each source's terms and cite all three. Our derived values, such as the poverty rate, are our own calculations and are labeled that way. The software license in [LICENSE](LICENSE) covers our code only and does not relicense any of the data.

### How the data relate to our questions

PLACES gives the outcomes for all four questions. ACS gives income (question 1) and poverty (question 2), and both serve as context for question 3. The Atlas gives grocery availability (question 3). Question 4 is answered by the join itself and the checks around it.

## Data quality

We checked each source before integration and checked the merged table again afterward. Every check is saved as a row (dimension, check, count, example) in [outputs/quality/](outputs/quality): [pre_places_checks.csv](outputs/quality/pre_places_checks.csv), [pre_acs_checks.csv](outputs/quality/pre_acs_checks.csv), [pre_atlas_checks.csv](outputs/quality/pre_atlas_checks.csv) and [post_merged_checks.csv](outputs/quality/post_merged_checks.csv). [all_checks.csv](outputs/quality/all_checks.csv) stacks all 39 of them in one table. [merge_coverage.csv](outputs/quality/merge_coverage.csv) and [unmatched_counties.csv](outputs/quality/unmatched_counties.csv) describe the join.

### Accuracy

No PLACES prevalence value is outside 0-100. Four PLACES rows have a locationid that is not five characters; all four are the national row (59), which looks like a county once it is padded to 00059. No ACS below-poverty count is larger than its universe, and no poverty rate falls outside 0-100. In 857 counties the margin of error on median income is more than 10% of the estimate (Bibb County, Alabama is the first), which tells us small-county income values are noisy. The Atlas has no negative grocery rates other than its own missing-value codes. After the merge, there are no percentages outside 0-100, no income at or below zero and no negative grocery rates. We also spot-checked five randomly sampled merged rows ([spot_check.csv](outputs/quality/spot_check.csv)) and compared two of them with the raw files: Hooker County, Nebraska (diabetes 9.2%, income $43,333) and Fulton County, Ohio (11.5%, $71,453) match exactly.

### Completeness

PLACES has no missing values and covers 52 state codes (the 50 states, DC and the national total). The ACS returned 3,222 rows; two values were suppressed with annotation codes, both for Loving County, Texas (income and its margin of error), and the 78 Puerto Rico rows are outside our scope. In the Atlas, 3,066 counties have a 2016 grocery rate and count, and 78 have -9999, -8888 or blank. The two -8888 counties are Alaska's Chugach and Copper River census areas, which did not exist in 2016. After the merge, 9 counties from each source are not in the merged table. In the merged table, diabetes, obesity and poverty are complete, income is missing for 1 county and grocery rate for 78 (2.5%).

### Timeliness

The sources describe different periods: PLACES 2022, ACS 2018-2022 and the Atlas 2016 (the Atlas files themselves were last updated 2025-07-30). The six-year gap between the grocery data and the health data is the largest timeliness issue, and we chose 2016 over 2020 only because 2020 covers too few counties. The post-merge check records the reference years of each source in the merged table.

### Consistency

No source has duplicate FIPS codes after cleaning, and every FIPS code in the merged table is five digits. The Atlas file has 380 rows with a duplicated FIPS and variable code, but all of them are farm-related rows with a blank FIPS, not county rows we use. The biggest consistency problem is geographic: the Atlas has 17 Connecticut codes (the 8 old counties and the 9 new planning regions), while ACS and PLACES use only the planning regions. One county name disagrees between PLACES and ACS: CDC's data stores Doña Ana County, New Mexico as "DoÃ±a Ana", an encoding error in the source. We join on FIPS, so the values are not affected.

## Data cleaning

Each source script has a clean() step (in [scripts/acs.py](scripts/acs.py) the same steps run in order in the script body), and [scripts/merge.py](scripts/merge.py) does the join. Every operation responds to something the checks found or to a known property of the source. Missing values are always left as missing (NaN), never set to zero.

### PLACES ([places.py](scripts/places.py))

We keep only age-adjusted rows, so every county is measured the same way for both conditions. We drop rows whose locationid is not five characters, which removes the national row flagged by the accuracy check. The long table is pivoted to one row per county with diabetes_pct and obesity_pct columns, and columns are renamed to our naming scheme. FIPS codes are kept as five-character text and territories are dropped. The result is 3,144 counties.

### ACS ([acs.py](scripts/acs.py))

The five-digit FIPS code is built by joining the two-digit state and three-digit county codes as text, so leading zeros are kept. The four estimate columns are converted to numbers, and every negative value is set to missing. This handles the annotation codes, since none of these four quantities can be negative. The 78 Puerto Rico rows are dropped because PLACES does not cover territories. We then compute poverty_rate_pct as people below poverty divided by the poverty universe, times 100, rounded to two decimals. The result is 3,144 counties.

### Atlas ([atlas.py](scripts/atlas.py))

We keep only the GROCPTH16 and GROC16 rows chosen by the 90% rule. Values below zero (-9999 and -8888) become missing; zero stays, because a county with no grocery stores is a real value. The table is pivoted to one row per county, FIPS codes are padded to five characters, and state-level rows (FIPS ending in 000) and territories are dropped. We add grocery_year (2016) and grocery_var (GROCPTH16) so the merged table records which Atlas variable it came from. The result is 3,144 counties.

### Merge ([merge.py](scripts/merge.py))

The three cleaned tables are inner-joined on FIPS, with pandas checking that each join is one-to-one, so a duplicated county would stop the script instead of silently duplicating rows. Before joining, the script lists every county that is not in all three sources, with a likely reason, in [unmatched_counties.csv](outputs/quality/unmatched_counties.csv). Connecticut is then dropped from the merged table, because its 2016 grocery data uses county boundaries that no longer exist in the 2022 data and the two cannot be matched without a town-level crosswalk. The merged table has 3,135 counties.

We did not change the Doña Ana name, impute any missing values or remove counties with wide income margins of error. Those decisions are listed under Future work.

## Findings

The analysis uses the 3,135 counties in [county_merged.csv](data/processed/county_merged.csv). [scripts/summarize.py](scripts/summarize.py) writes [summary_stats.csv](outputs/tables/summary_stats.csv) and [correlations_spearman.csv](outputs/tables/correlations_spearman.csv), and [scripts/plot.py](scripts/plot.py) draws the figures. A longer write-up is in [docs/analysis.md](docs/analysis.md).

| Variable | Counties | Mean | Median | Min | Max |
|---|---|---|---|---|---|
| Diabetes, age-adjusted (%) | 3,135 | 11.14 | 10.8 | 6.0 | 21.5 |
| Obesity, age-adjusted (%) | 3,135 | 37.93 | 38.4 | 17.7 | 53.0 |
| Median household income ($) | 3,134 | 63,236 | 60,851 | 17,900 | 170,463 |
| Poverty rate (%) | 3,135 | 14.37 | 13.42 | 1.6 | 55.78 |
| Grocery stores per 1,000 residents | 3,057 | 0.253 | 0.19 | 0.013 | 3.252 |

We used Spearman rank correlations because income and grocery rates are skewed, and ranks keep a handful of extreme counties from driving the result.

| Spearman correlation | Median income | Poverty rate | Grocery stores per 1,000 |
|---|---|---|---|
| Diabetes | -0.650 | 0.724 | -0.154 |
| Obesity | -0.566 | 0.506 | -0.067 |

### Question 1 (income)

Counties with higher median household income tend to have lower diabetes and obesity prevalence. The association is stronger for diabetes (-0.650) than for obesity (-0.566).

![Median household income vs. diabetes prevalence by county](outputs/figures/fig1_income_diabetes.png)

*Figure 1. Each point is a county. Diabetes prevalence falls as median household income rises, with wide spread among lower-income counties.*

### Question 2 (poverty)

Counties with higher poverty rates tend to have higher prevalence of both conditions. Poverty and diabetes (0.724) is the strongest relationship we found. Poverty and obesity (0.506) is weaker, and [Figure 2](outputs/figures/fig2_poverty_obesity.png) shows wide spread at low poverty rates. Income and poverty are themselves strongly related (-0.811), so questions 1 and 2 largely describe the same economic gradient rather than two separate effects.

### Question 3 (grocery stores)

On their own, grocery store rates are only weakly related to diabetes (-0.154) and obesity (-0.067), and [Figure 3](outputs/figures/fig3_grocery_diabetes.png) shows no clear pattern. Most counties have fewer than 0.5 stores per 1,000 residents. We did not fit a model that holds income and poverty constant, so we cannot say whether grocery availability is related to the outcomes once those are taken into account. What we can say is that its simple association is much weaker than theirs.

### Question 4 (coverage and quality)

Combining the three agencies cost 9 counties per source, 0.3% of coverage, almost all because of the Connecticut boundary change. Grocery data is the main source of missing values in the merged table (78 counties, 2.5%).

Two cautions apply to all of these results. First, PLACES estimates are produced by a model that uses ACS data as an input, so part of the link between poverty or income and the health estimates may come from how the estimates were made. Second, these are associations across counties. They do not show that income or poverty cause diabetes or obesity, and they do not describe individuals.

## Future work

The most useful next step is to answer question 3 more fully. Grocery availability needs to be tested alongside income and poverty, for example with a regression of diabetes or obesity prevalence on all three. Because income and poverty are so strongly correlated with each other (-0.811), a model would need to handle that, either by keeping only one of them or by checking how stable the coefficients are. Neighboring counties also tend to resemble each other, so standard errors from an ordinary regression would be too small; a spatial model or clustering by state would be more honest.

The grocery measure itself could be improved. The 2016 data is six years older than the health data, and the count leaves out supercenters and warehouse clubs. Using the 2020 Atlas variables for the counties that have them, adding supercenter counts from the Atlas, or adding a distance-based access measure such as the USDA Food Access Research Atlas would give a fuller picture of food access, particularly in rural counties.

Connecticut could be brought back in. The Census Bureau publishes a crosswalk from Connecticut towns to the new planning regions, which would let us rebuild 2016 grocery counts for the planning regions. That would recover 9 of the 18 unmatched codes.

The quality work also left a few decisions open. We could repair the Doña Ana name for display, and we could weight or flag counties whose income margin of error is large relative to the estimate (857 counties exceed 10%). We would also like to confirm the PLACES and Atlas checksums against fresh downloads from a network that can reach both sites, and update the manifests if the files differ.

Several lessons came out of the process.

The first was to agree on a file contract early. Our scripts share fixed file names and column names, and when one cleaned file used different column names the merge failed with a KeyError. Writing the expected columns for every file into the project instructions before anyone started coding would have caught this sooner.

The second was that quality checks only help if they are saved and reviewed. The national PLACES row, the Atlas duplicate rows and the Doña Ana encoding problem were all found by checks we wrote down in advance, not by looking at the data by hand.

The third was to keep the raw data's history simple. Because two of our raw files were rebuilt by hand outside the download scripts, their checksums describe our copies rather than what the sources serve today, and we had to explain that separately. Next time every raw file should come straight from its download script, so the manifest is the full record of where it came from.

The fourth was that reproducibility problems show up only on a different machine. Two of our biggest fixes, the line-ending rule and the Census API key, came from the fresh-clone test, not from running the pipeline where it was written. We would run that test earlier and more often next time.

## Challenges

### Connecticut's new geography

The Census Bureau replaced Connecticut's counties with planning regions starting with 2022 data. ACS and PLACES use the new codes, the 2016 Atlas uses the old ones, and the boundaries do not line up. We considered a town-based crosswalk but did not have time to build and validate one, so we excluded Connecticut and listed every affected code in [unmatched_counties.csv](outputs/quality/unmatched_counties.csv).

### Choosing the grocery year

The Atlas offers 2016 and 2020 grocery data, and the newer year would match the health data better. But 2020 has values for only 2,234 counties. We wrote a fixed rule (most recent year with at least 90% of the best coverage) so the choice was not made by eye, and it selected 2016.

### The national row in PLACES

PLACES includes a United States total with locationid 59. Padded to five characters it looked like a county and showed up as unmatched, which overstated coverage loss by one. places.py now keeps only five-character codes, and the pre-check still records the four rows.

### Blank FIPS codes in the Atlas

475 farm-related Atlas rows have no FIPS code. Under pandas 3 these stayed as missing values and crashed a text check in atlas.py, which we fixed by treating missing values as non-matches. The same rows explain the 380 duplicate rows in the consistency check; none of them are grocery variables.

### A cleaned file that did not match the contract

The first version of atlas.py named its columns differently from what merge.py expected and left out the year and variable columns, so the merge crashed with KeyError: 'grocery_year'. We replaced it with a version that follows the agreed columns and checks and reran the merge.

### Git on Windows

Local copies of files that teammates had also pushed blocked git pull until we moved them aside. Git on Windows also rewrote line endings in the raw data files, which changed their checksums. A [.gitattributes](.gitattributes) rule now keeps everything under data/raw/ byte for byte.

### The Census API key

During the fresh-clone test, re-downloading the ACS file returned a "Missing Key" page instead of data. acs.py now reads a key from the CENSUS_API_KEY environment variable, keeps it out of the manifest and stops with a clear message if the API returns an error page. A key is not needed to rerun the project from the committed data.

### Figures that differ by machine

The PNG figures come out slightly different on different operating systems and library versions even when the data are identical, so a fresh run can show the figures as modified in git status. All CSV outputs reproduce exactly.

## Reproducing

These steps rerun the whole workflow, from the committed raw data through the figures. No API key or account is needed.

1. Install Python 3.10 or newer and Git. On Windows, use Git Bash for the commands below, because run_all.sh is a bash script.
2. Clone the repository and enter it:
   ```bash
   git clone https://github.com/EshanVelidandla/EZToGether.git
   cd EZToGether
   ```
3. Create a virtual environment and install the dependencies:
   ```bash
   python -m venv .venv
   source .venv/Scripts/activate   # Windows (Git Bash)
   source .venv/bin/activate       # macOS or Linux
   pip install -r requirements.txt
   ```
   [requirements.txt](requirements.txt) lists minimum versions. [requirements-lock.txt](requirements-lock.txt) lists the exact versions of every package from a clean install on which the workflow was tested; use pip install -r requirements-lock.txt instead to match it exactly.
4. Run the workflow:
   ```bash
   bash run_all.sh
   ```
   [run_all.sh](run_all.sh) runs places.py, acs.py, atlas.py, merge.py, summarize.py and plot.py in that order and stops at the first error. Each source script finds its raw file already in data/raw/, skips the download and checks the file against the SHA-256 in its manifest.json, printing a warning if they differ. The run should end with Merged 3135 counties; 18 counties missing from at least one source and Wrote 3 figures.
5. Check the results. git status should show no changes to any CSV file. The three PNG files in outputs/figures/ may show as modified, because image output varies slightly across systems.

To re-download a source from scratch, delete its raw file and rerun its script. The ACS download needs a free Census API key (https://api.census.gov/data/key_signup.html):

```bash
export CENSUS_API_KEY=your_key
rm data/raw/acs/acs5_2022_county.json
python scripts/acs.py
```

A re-downloaded file that does not match its recorded checksum is a different version of the source (see "How the committed raw copies were obtained"), and results may differ slightly.

Repository layout

| Path | Contents |
|---|---|
| scripts/ | places.py, acs.py, atlas.py (one per source: download, check, clean), merge.py, summarize.py, plot.py, and utils.py (shared paths, download with checksum, FIPS helpers) |
| data/raw/ | Raw files and manifest.json per source, never edited after download |
| data/processed/ | Cleaned file per source and county_merged.csv |
| outputs/quality/ | Pre- and post-merge checks, coverage and unmatched counties, spot check |
| outputs/tables/ | Summary statistics and Spearman correlations |
| outputs/figures/ | The three scatter plots |
| docs/ | Analysis, data dictionary and data sources |
| metadata.json | Machine-readable project metadata |
| requirements.txt, requirements-lock.txt | Minimum and exact package versions |
| run_all.sh | Runs the six scripts in order |
| LICENSE | License for our code |
| ProjectPlan.md, StatusReport.md | Milestone 2 plan and Milestone 3 interim report |

## Contributions

### Timothy George
I wrote places.py to pull and clean the CDC PLACES data for diabetes and obesity. I ran six quality checks before the merge to make sure the data was ready to use. I also wrote summarize.py, which calculates summary statistics and Spearman correlations and puts together the 38 data quality checks. For the final submission, I wrote docs/analysis.md, where I went through our results, explained how they related to our research questions, and talked about some limitations of our data.

### Grace Devathala
I explored the Atlas zip, counted real values for each GROCPTH year and applied the 90% rule. I also wrote [atlas.py](scripts/atlas.py), which reads the county file straight from the zip, runs nine pre-checks and converts -9999 and -8888 to NaN. I also wrote [plot.py](scripts/plot.py) and reviewed each figure.

### Eshan Velidandla

I wrote [acs.py](scripts/acs.py), which pulls income and poverty counts, counts annotation codes, converts negatives to NaN, builds five-character FIPS and computes poverty rates. I also created the repository and wrote the proposal's data lifecycle and timeline sections. During the first fresh-clone test on Windows, I found and fixed two reproducibility problems: Git was rewriting line endings in the raw data, so I added a [.gitattributes](.gitattributes) rule to keep those files byte for byte, and the Census API had started requiring a key, so acs.py now reads one from CENSUS_API_KEY without saving it. For the final submission, I checked each source's reuse terms and documented them, along with access and attribution, in [docs/data_sources.md](docs/data_sources.md). I then ran the final fresh-clone test and recorded the results in [docs/reproducibility.md](docs/reproducibility.md).

I used Claude (Anthropic) to help me research each source's licensing and reuse terms, and to review my drafts of docs/data_sources.md and docs/reproducibility.md for errors. I made sure to check each license claim against the source wibsites and ran all workflows myself. 

### Zahi Rahman

I set up the repository scaffold ([utils.py](scripts/utils.py), [merge.py](scripts/merge.py) and [run_all.sh](run_all.sh)), ran the merge and reviewed the post-merge checks. When the first Atlas script broke the merge, I replaced it and reran the merge, and produced the first figures with [plot.py](scripts/plot.py). For this final submission I recorded the package versions in [requirements-lock.txt](requirements-lock.txt), and then wrote most of this README.

## Use of AI tools

We used AI tools to research the topic, find relevant datasets, understand their context, and help with programming syntax and ideas for structuring the repository. We reviewed all AI-assisted work, ran the code ourselves, and checked every reported number against our own outputs.

## License

Our code is released under the license in [LICENSE](LICENSE). The data are not covered by that license. CDC PLACES is public domain, ACS data are a U.S. Government work used under the Census Data API Terms of Service, and the Food Environment Atlas is listed under CC BY 4.0. Anyone reusing our raw or derived data should cite all three sources below.

## References

Centers for Disease Control and Prevention, National Center for Chronic Disease Prevention and Health Promotion, Division of Population Health. (2024). *PLACES: Local Data for Better Health, County Data 2024 release* [Data set]. https://data.cdc.gov/d/fu4u-a9bh. Accessed November 19, 2026.

U.S. Census Bureau. (2023). *American Community Survey 5-Year Estimates, 2018-2022*, tables B19013 and B17001 [Data set]. Census Data API. https://api.census.gov/data/2022/acs/acs5. Accessed November 19, 2026. This product uses the Census Bureau Data API but is not endorsed or certified by the Census Bureau.

U.S. Department of Agriculture, Economic Research Service. (2025). *Food Environment Atlas* [Data set], CSV files last updated July 30, 2025. https://www.ers.usda.gov/data-products/food-environment-atlas. Accessed November 19, 2026.

Python Software Foundation. *Python* (version 3.10 or later). https://www.python.org

The pandas development team. *pandas*. Zenodo. https://doi.org/10.5281/zenodo.3509134

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90-95. https://doi.org/10.1109/MCSE.2007.55

Reitz, K., et al. *Requests: HTTP for Humans*. https://requests.readthedocs.io
