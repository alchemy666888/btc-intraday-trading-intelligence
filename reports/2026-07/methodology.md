# Backtest methodology and source ledger

## Chronology

- HKT analysis cycle: 06:00 to 04:30 the following calendar day.
- Requested timestamps: 06:00, 09:00, 10:00, 12:00, 16:00, 20:30, 21:30 and 23:00 HKT.
- Market data: only 5-minute candles with `close_time <= cutoff`.
- News/data: only events whose verified or conservatively assigned `available` time is `<= cutoff`.
- A 06:00 candle's open is known at 06:00; its high, low, close and volume are not used until the candle closes.

## Calculations

- Cycle VWAP = sum Binance spot quote volume / sum base volume from 06:00 HKT through the cutoff.
- Perpetual basis = (Binance USD-M perpetual 5-minute close / Binance spot 5-minute close − 1) × 100.
- OI change = change in Binance USD-M OI USD value from the latest snapshot at/before 06:00 HKT.
- Timeframes are UTC-aligned Binance-style 5m/15m/1h/4h/1d buckets. Partial 1h/4h/daily buckets use only already closed 5-minute bars and are labeled partial.
- Trend classifications combine disclosed lookback return, range position and rising/falling close balance. They are descriptive, not signals.
- Zone width is ±0.08% around verified prior/current swing or open references; contacts count closed 5-minute bars in a 48-hour lookback.

## Principal sources

- [Repository prompt](https://github.com/alchemy666888/btc-intraday-trading-intelligence/blob/main/prompt/btc-intradaymarket-intelligence.md)
- [Binance public archive](https://data.binance.vision/)
- [Binance spot kline documentation](https://developers.binance.com/docs/binance-spot-api-docs/rest-api/market-data-endpoints#klinecandlestick-data)
- [Binance funding documentation](https://developers.binance.com/docs/derivatives/usds-margined-futures/market-data/rest-api/Get-Funding-Rate-History)
- [Binance OI documentation](https://developers.binance.com/docs/derivatives/usds-margined-futures/market-data/rest-api/Open-Interest-Statistics)
- [NYSE hours](https://www.nyse.com/markets/hours-calendars)
- [Deribit expiry policy](https://support.deribit.com/hc/en-us/articles/25944688876957-Contract-Introduction-Policy)
- [Deribit settlement](https://support.deribit.com/hc/en-us/articles/29734325712413-Settlement)
- [FOMC calendar](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)
- [IMF crypto-equity relationship study](https://www.imf.org/en/blogs/articles/2022/01/11/crypto-prices-move-more-in-sync-with-stocks-posing-new-risks)
- [BIS March 2026 market review](https://www.bis.org/publ/qtrpdf/r_qt2603a.htm)
- [Federal Reserve stablecoin note](https://www.federalreserve.gov/econres/notes/feds-notes/stablecoins-in-2025-developments-and-financial-stability-implications-20260408.html)
- [The Conference Board LEI](https://www.conference-board.org/topics/us-leading-indicators/)
- [U.S. Department of Labor claims](https://www.dol.gov/ui/data.pdf)
- [S&P Global PMI](https://www.pmi.spglobal.com/Public/Home/PressRelease/04dad02019414e5ebc89ec6a04b300bd)
- [U.S. Census/HUD new-home sales](https://www.census.gov/construction/nrs/pdf/newressales.pdf)

## Known limitations

No historical options surface, liquidation replay, order book, composite spot, dated-futures curve, on-chain flow series or synchronized intraday cross-asset dataset was available. Those fields remain unavailable rather than estimated.
