# Gold price in Singapore dollars a gram, monthly since 1988

[![Chart of Gold price in Singapore dollars a gram, monthly since 1988, from Numbers.sg](https://numbers.sg/charts/gold-price-singapore-chart.png)](https://numbers.sg/prices/gold/)

The World Bank's monthly average gold price in US$ a troy ounce, converted to Singapore dollars a gram at SingStat's monthly average S$ per US$ rate, every month since January 1988. The conversion is ours; both inputs are open data.

**The question it answers:** What was the world gold price in Singapore dollars a gram, every month since 1988?

| | |
|---|---|
| Rows | 467 |
| Each row | One month |
| Covers | Jan 1988 to Nov 2026 |
| Rows last changed here | 15 Dec 2026 |
| Source | World Bank, Department of Statistics (SingStat) |
| Licence | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Live page | [numbers.sg/prices/gold/](https://numbers.sg/prices/gold/) |

## Download

- CSV: [`gold-monthly.csv`](gold-monthly.csv) · raw: `https://raw.githubusercontent.com/numbers-sg/data/main/datasets/gold-monthly/gold-monthly.csv`
- JSON, with the field list, sources and notices: [`gold-monthly.json`](gold-monthly.json)
- The freshest copy, from the free API (no key), which reads the source on its own schedule: `https://numbers.sg/api/v1/gold-monthly` (newest rows), `https://numbers.sg/api/v1/gold-monthly/history` (every row), `https://numbers.sg/api/v1/gold-monthly.csv`

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/numbers-sg/data/main/datasets/gold-monthly/gold-monthly.csv")
```

```r
df <- read.csv("https://raw.githubusercontent.com/numbers-sg/data/main/datasets/gold-monthly/gold-monthly.csv")
```

In Google Sheets: `=IMPORTDATA("https://numbers.sg/api/v1/gold-monthly.csv")`

## The last row

| Field | Value |
|---|---|
| `month` | 2026-11 |
| `sgd_per_gram` | 157.96 |
| `usd_per_troy_ounce` | 3821 |
| `sgd_per_usd` | 1.2858 |

## Fields

| Field | Type | Meaning |
|---|---|---|
| `month` | month | The month the averages are for. |
| `sgd_per_gram` | number | The world gold price in Singapore dollars a gram: the World Bank's US$ an ounce times SingStat's S$ per US$, divided by 31.1034768 grams in a troy ounce, rounded to the cent. A guide to the world price, not a shop's price: shops sell above it and buy below it. Unit: S$ a gram. |
| `usd_per_troy_ounce` | number | The World Bank's monthly average gold price (Commodity Price Data, the Pink Sheet). Unit: US$ a troy ounce. |
| `sgd_per_usd` | number | SingStat's monthly average exchange rate (table M700051). Unit: S$ per US$1. |

## Where the numbers come from

- [World Bank](https://www.worldbank.org/en/research/commodity-markets), under the [World Bank Terms of Use for Datasets (CC BY 4.0)](https://www.worldbank.org/ext/en/legal/terms-conditions/datasets)
- [Department of Statistics (SingStat)](https://www.singstat.gov.sg/), under the [SingStat terms of use](https://www.singstat.gov.sg/terms-of-use)

How each figure is read and checked: [numbers.sg/prices/gold/#method](https://numbers.sg/prices/gold/#method). Every fix is listed on [numbers.sg/corrections](https://numbers.sg/corrections/). Changes as a feed: [`https://numbers.sg/api/v1/gold-monthly/changes.atom`](https://numbers.sg/api/v1/gold-monthly/changes.atom).

## Corrections

None so far for this dataset or its page. Every correction on the site is listed on [numbers.sg/corrections](https://numbers.sg/corrections/).

Found a wrong number? [Report it](https://github.com/numbers-sg/data/issues/new?template=wrong-number.yml) with where you read the right one, or email hello@numbers.sg.

## Credit and citation

Free to use, in paid products too, under [CC BY 4.0](https://numbers.sg/data/licence/). Credit:

> Source: World Bank and Department of Statistics, compiled by Numbers.sg (numbers.sg/prices/gold/), CC BY 4.0

The publishers ask for this notice wherever you use their figures. Copy it as it is:

> Source: World Bank, Gold price in Singapore dollars a gram, monthly since 1988, CC BY 4.0

> Source: Singapore Department of Statistics

To cite it:

```
Numbers.sg (2026). Gold price in Singapore dollars a gram, monthly since 1988 [Data set]. https://numbers.sg/prices/gold/
Part of: Say, J. (2026). Singapore Interest Rates, COE Prices, CPF, Income Tax, Inflation and SGD Exchange Rates (Numbers.sg Open Data) [Data set]. Numbers.sg. https://doi.org/10.5281/zenodo.24576628
```

```bibtex
@misc{numberssg_gold_monthly,
  author = {{Numbers.sg}},
  title = {{Gold price in Singapore dollars a gram, monthly since 1988}},
  year = {2026},
  howpublished = {\url{https://numbers.sg/prices/gold/}},
  note = {Rows last changed 2026-12-15; CC BY 4.0; archived in https://doi.org/10.5281/zenodo.24576628}
}
```

For a copy that never changes, cite the API's dated copy: `https://numbers.sg/api/v1/gold-monthly/as-of/YYYY-MM-DD`.
