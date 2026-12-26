# Indoor water leaks in US homes, 2015 to 2023

How many occupied homes had a water leak from inside in the past 12 months, what caused it, and how 20 metropolitan areas compare. Calculated from the public microdata of the American Housing Survey (US Census Bureau and HUD), with 90% margins of error.

Tables, causes and notes for the Atlanta metro area: [How common are water leaks inside Atlanta homes?](https://waterdamagedekalbga.com/guides/atlanta-home-water-leak-statistics)

## Main figures

- In 2023, 8.4% (±0.3) of occupied US homes, about 11.2 million, had an indoor leak in the past 12 months. In 2015 it was 8.5% (±0.3).
- Leaking pipes were the most common cause (3.7% of homes), then fixtures that backed up or overflowed (2.0%) and broken water heaters (0.8%).
- The Atlanta metro area went from 12.0% (±1.3) in 2015 to 6.0% (±1.0) in 2023. Washington rose from 10.6% (±0.9) to 13.5% (±1.2).
- Homes built in 2010 or later: 4.7% (±0.6). Homes built before 1940: 10.3% (±0.8).

Metros with close percentages may not really differ. Check the margins before ranking them.

## Files

| File | Rows |
|---|---|
| `data/indoor-water-leaks-by-metro-2015-2023.csv` | 33: the United States, 20 metros, and national groups by tenure, home type and year built. Leak shares for 2015 and 2023, causes for 2023 |
| `data/indoor-water-leaks-atlanta-by-year.csv` | 10: Atlanta metro and the United States for 2015, 2017, 2019, 2021 and 2023, with causes |

| Column | Meaning |
|---|---|
| `pct_2015`, `pct_2023`, `pct_any_leak` | Percent of occupied homes with any indoor leak in the past 12 months |
| `change_points`, `clear_change` | Difference in percentage points, and whether it is larger than its margin of error |
| `pct_..._pipe_leaked` | A pipe leaked, including pipes in other apartments |
| `pct_..._fixture_backed_up` | The home's own plumbing fixtures backed up or overflowed |
| `pct_..._water_heater`, `pct_..._other` | Broken water heater; any other source |
| columns starting with `moe90` | Margin of error in percentage points, 90% confidence |
| `homes_interviewed`, `estimated_homes_2023` | Interviews behind the row; estimated number of homes with a leak |

A home can have more than one cause, so the causes do not add up to the total.

## Method

1. Occupied homes only (`TENURE` not blank).
2. `LEAKI` gives any indoor leak. `LEAKIPIPE`, `LEAKIPLUM`, `LEAKIWATH` and `LEAKIOTH` give the causes. Homes with no answer are left out.
3. Shares use the survey weight (`WEIGHT`). Margins use the 160 replicate weights: variance is 4/160 times the sum of squared differences, and the margin is 1.645 times the standard error.
4. Fifteen metros come from the national file. New Orleans, Cincinnati, Cleveland, Denver and Milwaukee come from the metropolitan file.
5. The margin for each change treats the two years as separate samples. The survey has followed many of the same homes since 2015, so that margin is probably on the cautious side.

## Limits

- These are answers from residents, not inspections. The survey does not record how bad a leak was or what it cost.
- The survey does not explain why a share moved. In Atlanta, leaks from outside fell as well, so some of the change may come from which homes were interviewed or how people answered.
- Metro areas cover many counties. There are no figures for a single county or city.
- The Census Bureau and HUD have not reviewed this analysis.

## Sources

- [2023 American Housing Survey public use file](https://www.census.gov/programs-surveys/ahs/data/2023/ahs-2023-public-use-file--puf-.html) and [2015 public use file](https://www.census.gov/programs-surveys/ahs/data/2015/ahs-2015-public-use-file--puf-.html), US Census Bureau and HUD. The 2017, 2019 and 2021 files are on the [survey data page](https://www.census.gov/programs-surveys/ahs/data.html). Analysed December 26, 2026.

## License and who made this

The tables are shared under CC BY 4.0. The survey itself is US government data; please credit the American Housing Survey for it.

Compiled by DeKalb Water Damage Restoration, [waterdamagedekalbga.com](https://waterdamagedekalbga.com). It is a referral service that connects callers with independent local restoration companies and may be paid for calls. It is not a contractor or a government office.
