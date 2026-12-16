# MAS exchange rates for 21 currencies, since 1988

[![Chart of MAS exchange rates for 21 currencies, since 1988, from Numbers.sg](https://numbers.sg/charts/singapore-dollar-against-21-currencies.png)](https://numbers.sg/currency/)

MAS's own figures for the Singapore dollar against 21 currencies, exactly as MAS publishes them: as of noon each working day from 2003, and the end-of-week figure from 1988 to 2002. S$ per one euro, pound or US dollar, and per 100 units of the other 18.

**The question it answers:** What was MAS's exchange rate for the Singapore dollar on any day since 1988?

| | |
|---|---|
| Rows | 6,796 |
| Each row | One day MAS published (one week before 2003) |
| Covers | 8 Jan 1988 to 16 Dec 2026 |
| Rows last changed here | 16 Dec 2026 |
| Source | Monetary Authority of Singapore (MAS) |
| Licence | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Live page | [numbers.sg/currency/](https://numbers.sg/currency/) |

## Download

- CSV: [`mas-exchange-rates.csv`](mas-exchange-rates.csv) · raw: `https://raw.githubusercontent.com/numbers-sg/data/main/datasets/mas-exchange-rates/mas-exchange-rates.csv`
- JSON, with the field list, sources and notices: [`mas-exchange-rates.json`](mas-exchange-rates.json)
- The freshest copy, from the free API (no key), which reads the source on its own schedule: `https://numbers.sg/api/v1/mas-exchange-rates` (newest rows), `https://numbers.sg/api/v1/mas-exchange-rates/history` (every row), `https://numbers.sg/api/v1/mas-exchange-rates.csv`

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/numbers-sg/data/main/datasets/mas-exchange-rates/mas-exchange-rates.csv")
```

```r
df <- read.csv("https://raw.githubusercontent.com/numbers-sg/data/main/datasets/mas-exchange-rates/mas-exchange-rates.csv")
```

In Google Sheets: `=IMPORTDATA("https://numbers.sg/api/v1/mas-exchange-rates.csv")`

## The last row

| Field | Value |
|---|---|
| `date` | 2026-12-16 |
| `frequency` | daily |
| `sgd_per_eur` | 1.3979 |
| `sgd_per_gbp` | 1.6685 |
| `sgd_per_usd` | 1.3014 |
| `sgd_per_100_aud` | 83.64 |
| `sgd_per_100_cad` | 90.11 |
| `sgd_per_100_cny` | 19.39 |
| `sgd_per_100_hkd` | 16.61 |
| `sgd_per_100_inr` | 1.4136 |
| `sgd_per_100_idr` | 0.007066 |
| `sgd_per_100_jpy` | 0.8036 |
| `sgd_per_100_krw` | 0.0963 |
| `sgd_per_100_myr` | 31.14 |
| `sgd_per_100_twd` | 3.9293 |
| `sgd_per_100_nzd` | 69.62 |
| `sgd_per_100_php` | 2.0326 |
| `sgd_per_100_qar` | 35.72 |
| `sgd_per_100_sar` | 34.68 |
| `sgd_per_100_chf` | 149.55 |
| `sgd_per_100_thb` | 3.8269 |
| `sgd_per_100_aed` | 35.43 |
| `sgd_per_100_vnd` | 0.004996 |

## Fields

| Field | Type | Meaning |
|---|---|---|
| `date` | date | The day MAS's figure is for: a Singapore working day from 2003; before 2003, the Friday that ends the week. |
| `frequency` | string | daily (MAS's figure as of noon that day, from 2 Jan 2003) or weekly (MAS's end-of-week figure, 1988 to 2002). |
| `sgd_per_eur` | number | Singapore dollars for one euro, exactly as MAS publishes it (from 1999-01-08). Unit: S$ per 1 euro. Empty when the source gave no figure. |
| `sgd_per_gbp` | number | Singapore dollars for one British pound, exactly as MAS publishes it. Unit: S$ per 1 pound. |
| `sgd_per_usd` | number | Singapore dollars for one US dollar, exactly as MAS publishes it. Unit: S$ per 1 US dollar. |
| `sgd_per_100_aud` | number | Singapore dollars for 100 Australian dollars, exactly as MAS publishes it. Unit: S$ per 100 Australian dollars. |
| `sgd_per_100_cad` | number | Singapore dollars for 100 Canadian dollars, exactly as MAS publishes it (from 2008-01-02). Unit: S$ per 100 Canadian dollars. Empty when the source gave no figure. |
| `sgd_per_100_cny` | number | Singapore dollars for 100 Chinese yuan, exactly as MAS publishes it (from 1993-06-04). Unit: S$ per 100 Chinese yuan. Empty when the source gave no figure. |
| `sgd_per_100_hkd` | number | Singapore dollars for 100 Hong Kong dollars, exactly as MAS publishes it. Unit: S$ per 100 Hong Kong dollars. |
| `sgd_per_100_inr` | number | Singapore dollars for 100 Indian rupees, exactly as MAS publishes it (from 2006-01-03). Unit: S$ per 100 Indian rupees. Empty when the source gave no figure. |
| `sgd_per_100_idr` | number | Singapore dollars for 100 Indonesian rupiah, exactly as MAS publishes it (from 2003-01-02). Unit: S$ per 100 Indonesian rupiah. Empty when the source gave no figure. |
| `sgd_per_100_jpy` | number | Singapore dollars for 100 Japanese yen, exactly as MAS publishes it. Unit: S$ per 100 Japanese yen. |
| `sgd_per_100_krw` | number | Singapore dollars for 100 Korean won, exactly as MAS publishes it (from 2003-01-02). Unit: S$ per 100 Korean won. Empty when the source gave no figure. |
| `sgd_per_100_myr` | number | Singapore dollars for 100 Malaysian ringgit, exactly as MAS publishes it. Unit: S$ per 100 Malaysian ringgit. |
| `sgd_per_100_twd` | number | Singapore dollars for 100 New Taiwan dollars, exactly as MAS publishes it (from 2003-01-02). Unit: S$ per 100 New Taiwan dollars. Empty when the source gave no figure. |
| `sgd_per_100_nzd` | number | Singapore dollars for 100 New Zealand dollars, exactly as MAS publishes it (from 2003-01-02). Unit: S$ per 100 New Zealand dollars. Empty when the source gave no figure. |
| `sgd_per_100_php` | number | Singapore dollars for 100 Philippine pesos, exactly as MAS publishes it (from 2003-01-02). Unit: S$ per 100 Philippine pesos. Empty when the source gave no figure. |
| `sgd_per_100_qar` | number | Singapore dollars for 100 Qatari riyals, exactly as MAS publishes it (from 2008-01-02). Unit: S$ per 100 Qatari riyals. Empty when the source gave no figure. |
| `sgd_per_100_sar` | number | Singapore dollars for 100 Saudi riyals, exactly as MAS publishes it (from 2008-01-02). Unit: S$ per 100 Saudi riyals. Empty when the source gave no figure. |
| `sgd_per_100_chf` | number | Singapore dollars for 100 Swiss francs, exactly as MAS publishes it. Unit: S$ per 100 Swiss francs. |
| `sgd_per_100_thb` | number | Singapore dollars for 100 Thai baht, exactly as MAS publishes it (from 2003-01-02). Unit: S$ per 100 Thai baht. Empty when the source gave no figure. |
| `sgd_per_100_aed` | number | Singapore dollars for 100 UAE dirhams, exactly as MAS publishes it (from 2008-01-02). Unit: S$ per 100 UAE dirhams. Empty when the source gave no figure. |
| `sgd_per_100_vnd` | number | Singapore dollars for 100 Vietnamese dong, exactly as MAS publishes it (from 2008-01-02). Unit: S$ per 100 Vietnamese dong. Empty when the source gave no figure. |

## Where the numbers come from

- [Monetary Authority of Singapore (MAS)](https://www.mas.gov.sg/statistics), under the [MAS Terms of Use of Datasets](https://www.mas.gov.sg/terms-of-use)

How each figure is read and checked: [numbers.sg/currency/#method](https://numbers.sg/currency/#method). Every fix is listed on [numbers.sg/corrections](https://numbers.sg/corrections/). Changes as a feed: [`https://numbers.sg/api/v1/mas-exchange-rates/changes.atom`](https://numbers.sg/api/v1/mas-exchange-rates/changes.atom).

## Corrections

Each mistake found in this dataset or on its page, newest first. The same list is on [numbers.sg/corrections](https://numbers.sg/corrections/).

- **7 Nov 2026:** Some large converted amounts on the currency pages were a cent off: RMB 1,000,000 showed S$192,000.01, not S$192,000.00. The yen, yuan, rupee, rupiah, euro and baht pages now work from the rate exactly as the central bank published it.
- **7 Nov 2026:** The exchange rates hub’s search description said the history went back to 1988; the US dollar and baht records go back to 1981. The year now comes from the data, so it stays right.

Found a wrong number? [Report it](https://github.com/numbers-sg/data/issues/new?template=wrong-number.yml) with where you read the right one, or email hello@numbers.sg.

## Credit and citation

Free to use, in paid products too, under [CC BY 4.0](https://numbers.sg/data/licence/). Credit:

> Source: Monetary Authority of Singapore, compiled by Numbers.sg (numbers.sg/currency/), CC BY 4.0

The publishers ask for this notice wherever you use their figures. Copy it as it is:

> Contains information from MAS Exchange Rates accessed on 2026-12-16 from Monetary Authority of Singapore which is made available under the terms of the Monetary Authority of Singapore’s Terms of Use of Datasets (https://www.mas.gov.sg/terms-of-use)

To cite it:

```
Numbers.sg (2026). MAS exchange rates for 21 currencies, since 1988 [Data set]. https://numbers.sg/currency/
Part of: Say, J. (2026). Singapore Interest Rates, COE Prices, CPF, Income Tax, Inflation and SGD Exchange Rates (Numbers.sg Open Data) [Data set]. Numbers.sg. https://doi.org/10.5281/zenodo.24576628
```

```bibtex
@misc{numberssg_mas_exchange_rates,
  author = {{Numbers.sg}},
  title = {{MAS exchange rates for 21 currencies, since 1988}},
  year = {2026},
  howpublished = {\url{https://numbers.sg/currency/}},
  note = {Rows last changed 2026-12-16; CC BY 4.0; archived in https://doi.org/10.5281/zenodo.24576628}
}
```

For a copy that never changes, cite the API's dated copy: `https://numbers.sg/api/v1/mas-exchange-rates/as-of/YYYY-MM-DD`.
