# Telangana Transport Vehicle Online Sales Data (2016–2026)

A longitudinal dataset of transport vehicle online sales registrations for the state of Telangana, sourced from the Telangana State Transport Department's official data portal. The dataset contains monthly records spanning January 2016 through early 2026.

## Dataset Overview

| Attribute | Detail |
|---|---|
| Source | Telangana State Transport Department — online sales portal |
| Coverage | January 2016 – February 2026 |
| Granularity | Monthly |
| Format | CSV |
| File Count | 80+ monthly files |

## Repository Structure

All raw data files are located in the `raw_data/` directory.

## File Naming Convention

Files follow two naming patterns reflecting changes in the portal's export format across different time periods:

**2016–2024:**
```
Transport Vehicle Online Sales Data DD-MM-YYYY to DD-MM-YYYY.csv
```

**2025–2026:**
```
ts_transport_online_sales_DD_MM_YYYY_to_DD_MM_YYYY.csv
tg_transport_online_sales_DD_MM_YYYY_to_DD_MM_YYYY.csv
```

## Intended Use

This dataset is suited for:

- Time-series analysis of vehicle registration trends in Telangana
- Seasonal decomposition of transport demand patterns
- Year-over-year comparison of vehicle category registrations
- Policy impact analysis (e.g. EV adoption incentives, scrappage schemes, COVID-period disruptions)
- Regional transport infrastructure planning and demand forecasting

## Loading the Data

To load and concatenate all monthly files in Python:

```python
import pandas as pd
import glob
import os

files = glob.glob("raw_data/*.csv")
df = pd.concat([pd.read_csv(f) for f in sorted(files)], ignore_index=True)
```

## Notes

- Data is sourced directly from the official state transport portal and has not been modified or cleaned
- Some months may have partial records depending on portal availability at the time of collection
- File encoding is predominantly UTF-8; a small number of older files may use Windows-1252 encoding

## License

The raw data is sourced from a public government portal. Any derived analyses or processing code in this repository are released under the MIT License.
