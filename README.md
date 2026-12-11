# Stock trend analysis

A rule-based stock screener, packaged as a Claude skill (`SKILL.md`) with a standalone Python script (`stock_trend.py`). Give it any list of tickers (any market, Yahoo Finance format) and it prints one compact row per stock with the trend, alpha, beta, R² and a Buy/Sell/Hold call.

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

Options: `--years 1`, `--freq daily|weekly|monthly`, `--rf auto|0.04`, `--rf-tenor 10y|3m`, `--strictness lenient|standard|strict`, `--benchmark ^GSPC`, `--csv out.csv`.

Needs network access to Yahoo Finance and `fred.stlouisfed.org`.

## Using it as a Claude skill

Copy `SKILL.md` into a skill folder (for example `~/.claude/skills/stock-trend-analysis/SKILL.md`). The skill embeds the full script, so the file works on its own.
