<a className="gh-badge" href="https://datahub.io/core/cpi-us"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

US prices took 26 years to get back to their 1920 peak, and have risen 16-fold since. This is the monthly Consumer Price Index for all urban consumers (CPI-U) since January 1913, from the US Bureau of Labor Statistics: U.S. city averages for all items, with 1982-84=100. It is the most standard of many US price indices and has the longest run of data.

## What stands out

- **Prices rose 3.7% in the year to November 2026.** The rate was 2.4% in January and February and 4.2% in May.
- **They are 30% above January 2020** and about twice their level of January 2000.
- **Inflation in June 2022 was the worst since November 1981**, with prices 9.1% higher than a year before.
- **Prices used to fall as well.** They rose 23.7% in the year to June 1920, then dropped 15.8% in the year to June 1921, the fastest rise and fall in this record.
- **October 2025 has no row**, so the monthly change shown for November 2025 covers two months.

Figures quoted are as of November 2026.

## Stories from this data

- [Why did US inflation rise in 2026? Almost all energy](https://datahub.io/blog/us-inflation-components): US inflation rose from 2.4% in February 2026 to 3.7% in September, and energy accounts for almost all of the rise. Gasoline cost 34% more than a year earlier. Everything else together added no more to inflation than it had in February.

## Preparation

Run the following script to get the final data at `data/` folder:
```
# Install libraries
pip install -r scripts/requirements.txt

# Run the script
python scripts/process.py
```

## Data

Months from February 2014 come from the [BLS API](https://api.bls.gov/publicAPI/v2/timeseries/data/) (series CUUR0000SA0, not seasonally adjusted). Earlier months come from a saved copy of the same index in `archive/cpiai_archived.csv`.

## Data notes

- All `Date` values are formatted as `YYYY-MM-DD` and are always the first day of the month (e.g. `1913-01-01` represents January 1913).
- The `Inflation` field is empty for the first row (1913-01-01) because month-on-month percent change requires a prior month value.

## Automation
Up-to-date (auto-updates every month) cpi-us dataset could be found on the datahub.io: https://datahub.io/core/cpi-us
Automated using Github Actions

## License

This Data Package is made available under the Public Domain Dedication and License v1.0 whose full text can be found at: http://www.opendatacommons.org/licenses/pddl/1.0/
