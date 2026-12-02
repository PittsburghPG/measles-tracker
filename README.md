## Overview

This project checks the Pennsylvania Department of Health's (PDOH) website every day for new measles cases in each county, and keeps a running daily and weekly count of the outbreak.

## How it works

A scheduled job runs every day at 5:05pm ET:

1. The scraper checks PDOH's measles page and compares the numbers it finds there to what's already saved in `reported_cases_by_county.tsv`
2. If a county's case count changed, it adds a new row to `reported_cases_by_county.tsv` for that change, recording that county's running case total for the year as `cumulative_cases`
3. It then updates `reported_weekly.tsv`: for each week, it adds up that week's new cases from `reported_cases_by_county.tsv`, skipping any week we've corrected by hand, and recomputes `cumulative_cases` as a running total across all weeks
4. It also updates `reported_cases_by_age_group.tsv`: PDOH's dashboard only exposes a statewide year-to-date cumulative case count broken out by age group (not by day), so each run compares each age group's cumulative total (`cumulative_cases`) to what's already recorded and, for any group that changed, adds a row for the change (`new_cases`)
5. It also updates `reported_hospitalizations_by_age_group.tsv`: PDOH's Hospitalization tab exposes a statewide running total broken out into three cards — total, under 18 ("children"), and 18+ ("adult") — but not by day or county, so each run adds one row per category, recording that category's total as `cumulative_hospitalizations` and working out `new_hospitalizations` by diffing it against that category's most recent prior day's cumulative total on record
6. It also updates `reported_daily.tsv`: statewide totals only — `new_cases`/`cumulative_cases` rolled up across all counties, plus that day's `new_hospitalizations`/`cumulative_hospitalizations` from the "total" category above — so you can see where things stand at a glance without wading through the per-county or per-category files. A row is only added on a day PDOH actually reported a change in cases or hospitalizations; a day with neither isn't a real data point, just PDOH not having published an update yet. `cumulative_cases` is recomputed from scratch each run as the sum of every `new_cases` ever recorded in `reported_cases_by_county.tsv`, so it can't drift out of sync
7. It also rewrites `epidemic_curve.tsv` with the dashboard's Epidemic Curve: statewide cases per week (starting Monday) by date of rash onset, rather than the date PDOH reported them, which shows whether spread is speeding up or slowing down. PDOH revises past weeks as it learns onset dates, so each run replaces the whole file and git history keeps earlier versions. The most recent weeks are incomplete and usually rise over the following days
8. It rewrites the inlined data in the embeds under `visualizations/`. For `map-combined-embed.html` that includes the list of counties on the dashboard's Community Transmission tab, which the map hatches and labels. If that tab can't be read, the map keeps its previous list

You can also run it manually: **Actions → Scrape → Run workflow**

## Repo structure

```
measles-tracker/
├── scraper/
│   └── measles_scraper.R     
├── data/
│   ├── reported_cases_by_county.tsv
│   ├── reported_cases_by_age_group.tsv
│   ├── reported_hospitalizations_by_age_group.tsv
│   ├── reported_daily.tsv
│   ├── reported_weekly.tsv
│   └── epidemic_curve.tsv
└── .github/
    └── workflows/
        └── scrape.yml
```

Files starting with `reported_` count cases by the date PDOH reported them. `epidemic_curve.tsv` counts them by the date symptoms began (rash onset).

## Known limitations

PDOH changed how it displayed new cases on its website in early July 2026, which broke the scraper from July 8–24, 2026. That gap is filled in `reported_cases_by_county.tsv` as one row per county, all dated July 24, 2026 (the day the scraper caught up) rather than broken out day by day. In all, 38 cases were confirmed during this 16-day gap.  

Left alone, all cases  would land in the week of July 20, 2026 in `reported_weekly.tsv`, creating an artificial spike in cases. PDOH separately reported that 29 new cases were confirmed in the 7 days before July 24, so we used that number to split the 38 by hand: 29 cases to the week of July 20, and the remaining 9 (38 minus 29) to the week of July 13. Those two weeks' `new_cases` values are manually adjusted and excluded from the scraper's usual auto-sync (see `ADJUSTED_WEEKS` in `measles_scraper.R`) so they don't get overwritten on the next run.

Hospitalizations were originally tracked weekly (as a `hospitalizations` column on `reported_weekly.tsv`) before `reported_hospitalizations_by_age_group.tsv` started tracking them daily, by category, on August 28, 2026. That earlier weekly history wasn't carried over; `reported_hospitalizations_by_age_group.tsv` instead starts from a baseline of three rows (August 28, 2026: total 83, children 24, adult 59) and tracks each category day by day from there.

Age-group tracking started August 26, 2026. Each age group's first row in `reported_cases_by_age_group.tsv` (dated August 26, 2026) leaves `new_cases` blank rather than recording PDOH's full cumulative total as if all of it were new that day — it was just where each group's count already stood when tracking began. `cumulative_cases` on that row still carries the correct starting total.

From October 23 to December 1, 2026, `reported_cases_by_age_group.tsv` recorded hospitalizations by age instead of cases. On October 23, PDOH added an age chart to its Hospitalizations tab. The scraper looked for any chart broken out by age, and the hospitalization chart came first on the dashboard, so it read that chart instead of the cases chart. The two charts share most age-group names (0-4, 5-9, 10-17, 18-24), so the switch wasn't obvious from the labels. The signs were large negative `new_cases` on October 23 (0-4 fell from 164 to 59) and a `50+` group, which only the hospitalization chart uses. It was caught on December 2, 2026, when the file's age groups added up to 406 cases against 1,707 statewide. Hospitalization files and all other data files were not affected.

The fix (PR #32): the scraper now only accepts an age chart that counts cases, and it skips recording age data if the age groups' total is more than 10 cases or 5% away from the county total. The 54 hospitalization rows were deleted. Rows from August 26 to October 21 came from the cases chart and are correct. PDOH only publishes current totals by age, so the daily changes in the gap can't be recovered: each group's December 2, 2026 row is a catch-up whose `new_cases` is the net change since its last good row (October 21 for most groups). `cumulative_cases` on every remaining row is correct.

PDOH sometimes lowers a county's or age group's total, for example when a case is reclassified to another county or state or ruled out. The scraper records the drop as a row with a negative `new_cases` (and logs a `DECREASE` warning), so our totals keep matching PDOH's. The drop is dated the day PDOH made the change, not the day the case was first reported, so a week's `new_cases` in `reported_weekly.tsv` is a net figure and can occasionally be lower than the number of new cases actually confirmed that week. The first such drop was September 30, 2026: Snyder County went from 42 to 41.

`reported_daily.tsv` was backfilled for its full history (starting January 30, 2026, matching `reported_cases_by_county.tsv`'s earliest row) rather than starting from whenever this file was added. Its hospitalization columns are blank for any date before hospitalization tracking began (August 28, 2026), since there's no data to report yet — as opposed to a `0`, which would wrongly imply zero hospitalizations.

## Local development

```bash
Rscript scraper/measles_scraper.R
```

Requires the R packages listed at the top of `measles_scraper.R` (install once via
`install.packages(c("httr2", "rvest", "dplyr", "readr", "stringr", "jsonlite"))`).
