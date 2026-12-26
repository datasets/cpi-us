<a className="gh-badge" href="https://datahub.io/core/cpi-us"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Consumer Price Index for *All Urban Consumers (CPI-U)* from U.S. Department
Of Labor Bureau of Labor Statistics. This is a monthly time series from January 1913. Values are U.S. city averages for all items and
1982-84=100. Note that there are many price indices and this is only one of
them (albeit the most standard and with the longest set of data).

## What stands out

- **Prices rose 3.7% in the year to November 2026.** The rate was 2.4% in January and February and 4.2% in May.
- **They are 30% above January 2020** and about twice their level of January 2000.
- **Inflation in June 2022 was the worst since November 1981**, with prices 9.1% higher than a year before.
- **Prices used to fall as well.** They rose 23.7% in the year to June 1920, then dropped 15.8% in the year to June 1921, the fastest rise and fall in this record.
- **October 2025 has no row**, so the monthly change shown for November 2025 covers two months.

Figures quoted are as of November 2026.

## Preparation

Run the following script to get the final data at `data/` folder:
```
# Install libraries
pip install -r scripts/requirements.txt

# Run the script
python scripts/process.py
```

## Data

Data is sourced from [bls.gov](https://api.bls.gov/publicAPI/v2/timeseries/data/) and combined with previous data from 2014 which is now outdated and requires an API for this case.

## Data notes

- All `Date` values are formatted as `YYYY-MM-DD` and are always the first day of the month (e.g. `1913-01-01` represents January 1913).
- The `Inflation` field is empty for the first row (1913-01-01) because month-on-month percent change requires a prior month value.

## Automation
Up-to-date (auto-updates every month) cpi-us dataset could be found on the datahub.io: https://datahub.io/core/cpi-us
Automated using Github Actions

## License

This Data Package is made available under the Public Domain Dedication and License v1.0 whose full text can be found at: http://www.opendatacommons.org/licenses/pddl/1.0/
