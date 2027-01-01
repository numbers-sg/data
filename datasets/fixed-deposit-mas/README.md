# Singapore fixed deposit rates, MAS bank average, 1983 to 2021

[![Chart of Singapore fixed deposit rates, MAS bank average, 1983 to 2021, from Numbers.sg](https://numbers.sg/charts/singapore-fixed-deposit-rates-chart.png)](https://numbers.sg/rates/fixed-deposit-rates/)

MAS's monthly average of the rates 10 leading banks quoted for 3, 6 and 12-month Singapore-dollar fixed deposits and savings accounts, January 1983 to June 2021, when MAS stopped the series. Not the same measure as the Numbers.sg average from October 2026: don't join the two.

**The question it answers:** What did Singapore's leading banks pay on fixed deposits and savings, monthly from 1983 to 2021?

| | |
|---|---|
| Rows | 462 |
| Each row | One month |
| Covers | Jan 1983 to Jun 2021 |
| Rows last changed here | 14 Dec 2026 |
| Source | Monetary Authority of Singapore (MAS) |
| Licence | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Live page | [numbers.sg/rates/fixed-deposit-rates/](https://numbers.sg/rates/fixed-deposit-rates/) |

## Download

- CSV: [`fixed-deposit-mas.csv`](fixed-deposit-mas.csv) · raw: `https://raw.githubusercontent.com/numbers-sg/data/main/datasets/fixed-deposit-mas/fixed-deposit-mas.csv`
- JSON, with the field list, sources and notices: [`fixed-deposit-mas.json`](fixed-deposit-mas.json)
- The freshest copy, from the free API (no key), which reads the source on its own schedule: `https://numbers.sg/api/v1/fixed-deposit-mas` (newest rows), `https://numbers.sg/api/v1/fixed-deposit-mas/history` (every row), `https://numbers.sg/api/v1/fixed-deposit-mas.csv`

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/numbers-sg/data/main/datasets/fixed-deposit-mas/fixed-deposit-mas.csv")
```

```r
df <- read.csv("https://raw.githubusercontent.com/numbers-sg/data/main/datasets/fixed-deposit-mas/fixed-deposit-mas.csv")
```

In Google Sheets: `=IMPORTDATA("https://numbers.sg/api/v1/fixed-deposit-mas.csv")`

## The last row

| Field | Value |
|---|---|
| `month` | 2021-06 |
| `fd_3m_pct` | 0.12 |
| `fd_6m_pct` | 0.15 |
| `fd_12m_pct` | 0.24 |
| `savings_pct` | 0.07 |

## Fields

| Field | Type | Meaning |
|---|---|---|
| `month` | month | The month the average rates are for. |
| `fd_3m_pct` | number | Average rate quoted by 10 leading banks for a 3-month Singapore-dollar fixed deposit. Unit: percent a year. |
| `fd_6m_pct` | number | Average rate quoted by 10 leading banks for a 6-month Singapore-dollar fixed deposit. Unit: percent a year. |
| `fd_12m_pct` | number | Average rate quoted by 10 leading banks for a 12-month Singapore-dollar fixed deposit. Unit: percent a year. |
| `savings_pct` | number | Average rate quoted by 10 leading banks for a savings account. Unit: percent a year. |

## Where the numbers come from

- [Monetary Authority of Singapore (MAS)](https://www.mas.gov.sg/statistics), under the [MAS Terms of Use of Datasets](https://www.mas.gov.sg/terms-of-use)

How each figure is read and checked: [numbers.sg/rates/fixed-deposit-rates/#method](https://numbers.sg/rates/fixed-deposit-rates/#method). Every fix is listed on [numbers.sg/corrections](https://numbers.sg/corrections/). Changes as a feed: [`https://numbers.sg/api/v1/fixed-deposit-mas/changes.atom`](https://numbers.sg/api/v1/fixed-deposit-mas/changes.atom).

## Corrections

Each correction to these rows or how they are described, newest first. Corrections to the rest of the page are on [numbers.sg/corrections](https://numbers.sg/corrections/).

- **1 Jan 2027:** A first Vivid Fixed Deposit is placed on Singapura Finance’s website; the SFL Go app takes the ones after it. Our list had called it an app deposit.
- **1 Jan 2027:** An app-only UOB deposit offer that finished on New Year’s Eve was still in our bank-by-bank list this morning. It’s gone, and the list now drops any offer once its last day has passed. CIMB’s 12-month 2.30% was due to end the same night, but CIMB has run it on to 31 January.
- **31 Dec 2026:** Citibank’s Citigold and new-customer deposit rates were marked “online” in our lists. Citi’s terms say to place them through a Client Advisor, not in Citibank Online or the app, so both the Singapore dollar and US dollar lists now say that. The rates were right, and each now shows its end date too.

Found a wrong number? [Report it](https://github.com/numbers-sg/data/issues/new?template=wrong-number.yml) with where you read the right one, or email hello@numbers.sg.

## Credit and citation

Free to use, in paid products too, under [CC BY 4.0](https://numbers.sg/data/licence/). Credit:

> Source: Monetary Authority of Singapore, compiled by Numbers.sg (numbers.sg/rates/fixed-deposit-rates/), CC BY 4.0

The publishers ask for this notice wherever you use their figures. Copy it as it is:

> Contains information from Singapore fixed deposit rates, MAS bank average, 1983 to 2021 accessed on 2026-12-14 from Monetary Authority of Singapore which is made available under the terms of the Monetary Authority of Singapore’s Terms of Use of Datasets (https://www.mas.gov.sg/terms-of-use)

To cite it:

```
Numbers.sg (2026). Singapore fixed deposit rates, MAS bank average, 1983 to 2021 [Data set]. https://numbers.sg/rates/fixed-deposit-rates/
Part of: Say, J. (2026). Singapore Interest Rates, COE Prices, CPF, Income Tax, Inflation and SGD Exchange Rates (Numbers.sg Open Data) [Data set]. Numbers.sg. https://doi.org/10.5281/zenodo.24576628
```

```bibtex
@misc{numberssg_fixed_deposit_mas,
  author = {{Numbers.sg}},
  title = {{Singapore fixed deposit rates, MAS bank average, 1983 to 2021}},
  year = {2026},
  howpublished = {\url{https://numbers.sg/rates/fixed-deposit-rates/}},
  note = {Rows last changed 2026-12-14; CC BY 4.0; archived in https://doi.org/10.5281/zenodo.24576628}
}
```

For a copy that never changes, cite the API's dated copy: `https://numbers.sg/api/v1/fixed-deposit-mas/as-of/YYYY-MM-DD`.
