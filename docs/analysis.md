Final Analysis and Results

Summary Statistics:
After combining all three datasets, we were left with 3,135 counties to work with. Across these counties, the average diabetes rate was 11.14%, and the average obesity rate was 37.93%. The average median household income was around $63,236, while the average poverty rate was 14.37%. For counties with available grocery store data, there were about 0.253 grocery stores per 1,000 residents.

Income and Health Outcomes:
We wanted to see if there was a relationship between household income and health outcomes. We found negative Spearman correlations between income and both diabetes (-0.650) and obesity (-0.566). In general, counties with higher household incomes tended to have lower diabetes and obesity rates. The relationship was stronger for diabetes than it was for obesity.

Poverty and Health Outcomes:
Similar to our findings with income, poverty also had a noticeable relationship with health outcomes. We found positive correlations with both diabetes (0.724) and obesity (0.506). Counties with higher poverty rates tended to have higher rates of both conditions. Out of the relationships we looked at between socioeconomic factors and health outcomes, poverty and diabetes had the strongest correlation.

Grocery Store Availability:
Something we found interesting was how weak the correlations were between grocery store availability and both diabetes (-0.154) and obesity (-0.067), especially compared to income and poverty.
Having more grocery stores in a county does not necessarily mean that residents have better access to healthy food. Things like food prices, transportation, and the types of food sold could also make a difference. Since our correlations do not account for income and poverty, we cannot fully answer how grocery store availability relates to health outcomes independently of these factors.

Data Quality and Integration:
The merging process went fairly well. We were able to retain 3,135 out of 3,144 counties from each dataset, meaning we kept about 99.71% of the original county coverage.
After running our quality checks, we found the following:
Nine counties from each dataset were left out of the merge.
78 counties were missing grocery store data.
One county was missing median household income.
There were no missing diabetes, obesity, or poverty values.
There were no duplicate FIPS codes or invalid percentage values.
There was one county name mismatch for Doña Ana County, which appeared to be an encoding issue.
Most of the missing data came from the grocery store variable, but this only affected about 2.49% of our merged dataset.

Limitations:
One limitation we ran into was that our datasets were collected during different years. The PLACES data is from 2022, the ACS data covers 2018–2022, and the grocery store data is from 2016. A lot could have changed in terms of grocery store availability between 2016 and 2022.
We are also looking at data at the county level rather than the individual level. Because of this, we cannot assume that the relationships we found apply to every person living in a particular county.
Another important thing to keep in mind is that correlation does not imply causation. Although we found some noticeable relationships, we cannot say that one variable directly causes another.

Conclusion:
Overall, income and poverty had much stronger relationships with diabetes and obesity than grocery store availability did. While grocery store availability was one of the main factors we initially wanted to explore, our results showed that socioeconomic conditions had stronger associations with county-level health outcomes. It would be interesting to build on this project in the future by looking at more recent grocery store data and other factors related to food accessibility.