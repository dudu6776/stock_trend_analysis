# Stock trend analysis

A rule-based stock screener, packaged as a Claude skill (`SKILL.md`) with a standalone Python script (`stock_trend.py`). Give it any list of tickers (any market, Yahoo Finance format) and it prints one compact row per stock with the trend, alpha, beta, R² and a Buy/Sell/Hold call, followed by a small risk and valuation table and a last-week news sentiment table for context.

> **Not financial advice.** This is a mechanical screen on past prices only.

## How it works

**Filter 1: trend (100-day moving average)**
- Uptrend: price more than 3% above MA100 and MA100 higher than 20 trading days ago.
- Downtrend: price more than 3% below MA100 and MA100 lower than 20 trading days ago.
- Anything else: Neutral.

**Filter 2: benchmark regression**
Excess stock return = alpha + beta × excess benchmark return, against the stock's home index (S&P 500 for US tickers, KOSPI for `.KS`, Nikkei 225 for `.T`, FTSE 100 for `.L`, ASX 200 for `.AX`, and so on).

**Recommendation (standard strictness, the default)**
- BUY: uptrend and alpha > 0
- SELL: downtrend and alpha < 0
- HOLD: everything else

Flags that don't change the call: beta > 1.3 ("high beta"), R² < 0.20 ("low R²").

**Context: risk and valuation (does not change the call)**
- Risk, on the same 1-year daily prices and risk-free rate: Sharpe ratio, annualised volatility, max drawdown.
- Valuation from Yahoo Finance: trailing P/E, forward P/E, PEG, price to book, EV/EBITDA. Missing fields show as "–".
- Sector median (in brackets) for P/E, forward P/E and P/B: the 50 largest stocks in the same country and sector, via the Yahoo screener.
- Flags (thresholds are guesses): max drawdown < -30% "deep drawdown", volatility > 40% "high volatility", P/E ≥ 1.5× sector "expensive vs sector" or ≤ 0.67× "cheap vs sector", PEG > 2 "high PEG".

**Context: news sentiment (does not change the call)**
- Headlines from the last 7 days, from established sources only (`NEWS_SOURCES` in the script, about 75 outlets: The Straits Times, The Business Times, WSJ, The Economist, Yahoo Finance/News, Reuters, Bloomberg, FT, CNBC, NYT, Nikkei Asia, SCMP, CNA, Korea Herald, Yonhap and others). Blogs and content farms are excluded.
- Fetched from Yahoo Finance search (`yfinance`) and Google News RSS, both free. A headline must name the company.
- Scored with VADER plus finance terms; average ≥ +0.10 positive, ≤ -0.10 negative (guesses). Shows article count and the top 2 headlines with source and date.
- Flags: "bullish trend but negative news", "bearish trend but positive news". No matching news shows "no news".

## Default settings

| Setting | Value |
|---|---|
| Regression window | 1 year |
| Return frequency | Daily (weekly available as a check) |
| Significance level | 5% (alpha p-value shown, not required for standard calls) |
| Risk-free rate | Country's 10-year government bond yield from FRED (OECD `IRLTLT01{CC}M156N`); for markets FRED doesn't cover (SG, HK, TW, CN, IN, BR, ID), pass it with `--rf` |
| Trend filter | MA100, ±3% band, 20-day MA slope |

Thresholds live in the SETTINGS block at the top of `stock_trend.py`.

## Usage

```bash
pip install -r requirements.txt
python stock_trend.py AAPL MSFT 005930.KS 7203.T
```

Options: `--years 1`, `--freq daily|weekly|monthly`, `--rf auto|0.04`, `--rf-tenor 10y|3m`, `--strictness lenient|standard|strict`, `--benchmark ^GSPC`, `--no-context`, `--no-sector`, `--no-news`, `--news-days 7`, `--csv out.csv`.

Needs network access to Yahoo Finance, `fred.stlouisfed.org` and `news.google.com` (news falls back to Yahoo only without it).

## Using it as a Claude skill

Copy `SKILL.md` into a skill folder (for example `~/.claude/skills/stock-trend-analysis/SKILL.md`). The skill embeds the full script, so the file works on its own.
