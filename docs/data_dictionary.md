# Data Dictionary
Our final dataset, `county_merged.csv`, contains data on 3,135 counties across the United States. We combined three datasets to look at how income, poverty, and grocery store availability relate to diabetes and obesity.Each row represents one county.

## County Identifier
| Column | Description | Unit |
| --- | --- | --- |
| fips | County ID used to merge all three datasets | 5-digit code |
FIPS codes are stored as text to preserve leading zeros.

## CDC PLACES
Source: CDC PLACES, 2024 release (2022 data)
| Column | Description | Unit |
| --- | --- | --- |
| state_abbr | State abbreviation | Text |
| county_name | Name of the county | Text |
| diabetes_pct | Age-adjusted diabetes prevalence | Percent |
| obesity_pct | Age-adjusted obesity prevalence | Percent |
| total_pop | Total county population | People |
| places_data_year | Year of the health data | Year |

## American Community Survey (ACS)
Source: U.S. Census Bureau, 2018-2022 ACS
| Column | Description | Unit |
| --- | --- | --- |
| acs_county_name | County and state name | Text |
| median_hh_income | Median household income | Dollars |
| median_hh_income_moe | Margin of error for household income | Dollars |
| poverty_universe | Population for whom poverty status is determined | People |
| below_poverty | Number of people below the poverty threshold | People |
| poverty_rate_pct | Percentage of the poverty universe below the poverty threshold | Percent |
We calculated the poverty rate by dividing the number of people below poverty by the poverty universe and multiplying by 100. This was rounded to two decimal places.

## USDA Food Environment Atlas
Source: USDA Food Environment Atlas (2016 data)
| Column | Description | Unit |
| --- | --- | --- |
| grocery_per_1k | Grocery stores per 1,000 residents | Stores per 1,000 people |
| grocery_count | Total number of grocery stores | Stores |
| grocery_year | Year of the grocery store data | Year |
| grocery_var | Original variable code (GROCPTH16) | Text |

## Missing Values
We kept missing values blank rather than replacing them with zero. These values appear as NaN when using pandas. Negative values in the ACS and USDA datasets were also treated as missing.
- 78 counties were missing grocery store rate data.
- One county was missing median household income.
- No counties were missing diabetes, obesity, or poverty rates.

## Notes
We merged the datasets using FIPS codes and only kept counties that appeared in all three sources. Connecticut and U.S. territories were excluded.
One limitation of our dataset is that the sources use different years. Grocery store data is from 2016, while the health data is from 2022. This is something to keep in mind when interpreting our results.

## Figures
**Figure 1:** We noticed that counties with higher household incomes generally had lower rates of diabetes.

**Figure 2:** Counties with higher poverty rates also tended to have higher obesity rates.

**Figure 3:** Unlike income and poverty, grocery store availability did not seem to have as strong of a relationship with diabetes rates.
Each point on the graphs represents a county. Counties with missing data for the variables being compared were left out of the graphs.