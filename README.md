# Bitcoin Historical Prices and Returns by Month and Year (Maketo)

Bitcoin daily prices since July 2010 and returns by month and year, from Maketo's daily price record.

**This copy ends on 30 Nov 2026.** Today's price and this month's return are on the live page:
**[Bitcoin Historical Returns by Month and Year](https://maketo.com/bitcoin/historical-returns)** at maketo.com, updated every day.

## Files

| File | Rows | What each row is |
|---|---|---|
| `bitcoin_daily_prices.csv` | 5,981 | One UTC day: open, high, low and close in US dollars, and the change from the day before. |
| `bitcoin_monthly_returns.csv` | 197 | One calendar month: open, high, low, close and the month's return. |
| `bitcoin_yearly_returns.csv` | 17 | One calendar year: first open, last close and the year's return. |

Every row has a `source_url`: the Maketo page that shows the same numbers, with the latest days added.

## Columns

- `date`: the UTC day, as YYYY-MM-DD.
- `open_usd`, `high_usd`, `low_usd`, `close_usd`: Bitcoin's price in US dollars. A day runs from 00:00 to 24:00 UTC.
- `change_pct`: the close against the day before's close, in percent. Empty on the first day.
- `return_pct`: in the monthly file, the month's first open to its last close, in percent. In the yearly file, the year's first open to its last close, in percent. A year's return is not the sum of its monthly returns.
- `full_year`: `no` for the year that is still running; its return covers only the months in this copy.

## How it is made

Every day is Maketo's own figure, worked out from exchange prices: the middle (median) price of the
exchanges trading that day, leaving out any exchange more than 2% away from the others.

- From 1 January 2020: Binance, Coinbase, Bitstamp and OKX, with Kraken added from June 2026.
- 2010 to 2019: the exchanges of that time, from their public trade records and daily prices:
  Mt. Gox (until it halted withdrawals in February 2014), TradeHill, BTC-e, Bitstamp, Bitfinex,
  Coinbase, Binance and OKX. Until mid-2011 Mt. Gox was the only large exchange, so those days are its
  prices alone. When fewer than three exchanges agree within 2%, the middle of all of them is used; on
  days with only two exchanges, the busier one.

Early exchanges often disagreed by several percent, so a day's price before 2015 can differ from other
published histories. Before each copy is published, every monthly and yearly return is checked against
the numbers on the live page. The method is also explained at [maketo.com/methodology](https://maketo.com/methodology).

## Licence and credit

CC BY 4.0 ([https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/)). You may copy, share and build on this data, including for commercial use,
as long as you credit Maketo with a link. A single price is a fact that nobody owns; the licence covers
Maketo's record as a whole. Suggested credit:

> Source: Maketo, Bitcoin Historical Returns by Month and Year, https://maketo.com/bitcoin/historical-returns

## Updates

A new copy is published at the start of each month, ending on the last day of the month before.
The same data is on GitHub ([Maketocom/bitcoin-historical-returns](https://github.com/Maketocom/bitcoin-historical-returns)),
Hugging Face ([Maketocom/bitcoin-historical-returns](https://huggingface.co/datasets/Maketocom/bitcoin-historical-returns))
and Kaggle ([maketocom/bitcoin-historical-returns](https://www.kaggle.com/datasets/maketocom/bitcoin-historical-returns)).


## Permanent copy (DOI)

Every three months a copy is archived at Zenodo, under one permanent DOI: [10.5281/zenodo.24523486](https://doi.org/10.5281/zenodo.24523486). Researchers can cite that DOI; it always leads to the latest version.

This data is for learning and research. It is not financial advice.
