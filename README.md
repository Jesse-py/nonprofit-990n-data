# 990-N checker data

Lookup files for https://simpletoolshop.com/simple-money-sheets/nonprofit-990n-checker/ , built by `scripts/build-990n.py`
from the IRS [Tax Exempt Organization Search bulk data](https://www.irs.gov/charities-non-profits/tax-exempt-organization-search-bulk-data-downloads)
(e-Postcard file + Automatic Revocation List, public IRS data, updated monthly). Officer names and street addresses are not included.

- `e/<first 3 EIN digits>.txt`: `ein|tax year|period end MM-DD-YYYY|T if terminated|revocation date|reinstatement date|name|city|state`
- `s/<state>.txt`: `ein|name|city` for name search
- `meta.json`: source file dates and counts
