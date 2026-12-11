---
name: stock-trend-analysis
description: Screen any list of stock tickers with a 100-day moving-average trend filter and a benchmark regression (alpha, beta, R²), then give a rule-based Buy/Sell/Hold call, with risk (Sharpe, volatility, max drawdown) and valuation (P/E, PEG, P/B, EV/EBITDA vs sector) as context.
---

# Stock trend analysis

Use this when the user gives one or more stock tickers (any market) and wants trend, alpha/beta, or a Buy/Sell/Hold screen.

## Steps

1. Collect tickers in Yahoo Finance format: US plain (`AAPL`), Korea `005930.KS` / `035720.KQ`, Japan `7203.T`, UK `HSBA.L`, Hong Kong `0700.HK`, Singapore `D05.SI`, etc. If the user gives a company name, look up the Yahoo symbol and say which one you used.
2. Install deps if missing: `pip install -q yfinance statsmodels pandas numpy`.
3. Write the script below to `stock_trend.py` (in a scratch dir) and run:
   `python stock_trend.py TICKER1 TICKER2 ...`
   Options: `--years 1` (regression window), `--freq daily|weekly|monthly`, `--rf auto|0.04` (risk-free rate), `--rf-tenor 10y|3m`, `--strictness lenient|standard|strict`, `--benchmark ^GSPC` (force one benchmark), `--no-context` (skip the risk + valuation table), `--no-sector` (skip the sector-median lookup), `--csv out.csv`.
   If Yahoo hosts are blocked by the network, tell the user which host was refused; never invent prices.
4. Reply with the compact table the script prints (one row per stock), the second small "Risk & valuation" table, the benchmark line, then 1 short sentence per stock only where something stands out (e.g. strong trend vs. negative alpha, high beta, low R², deep drawdown, expensive vs sector). Keep it uncluttered: the user wants a summary of the regression, not full stats output.
5. Always end with: "Not financial advice. This is a mechanical screen on past prices only."

## Defaults (user-confirmed: 1-year window, 5% significance, country bond yield as risk-free, compact summary)

- Data: Yahoo Finance adjusted close via `yfinance`.
- Regression: 1 year of daily returns (about 250 observations; the stock and its home index share a trading calendar, so daily lines up). Weekly is the robustness check. Monthly over 1 year is only 12 points, too few. Annual returns can't be used for a regression.
- Risk-free rate (`--rf auto`): the country's 10-year government bond yield from FRED (OECD series `IRLTLT01{CC}M156N`, monthly, ~2-month lag), forward-filled and converted to the return period. Covers US, KR, JP, GB, AU, CA, DE, FR, NL, CH, IT, ES, SE, MX, NZ. For markets FRED lacks (SG, HK, TW, CN, IN, BR, ID), web-search the current 10y government bond yield and pass it as `--rf 0.0xx`; say which yield you used. If FRED is unreachable, say so and do the same.
- Alpha shown annualised, with p-value; "significant" = p < 0.05.
- Strictness: user chose **standard** (trend + alpha sign must agree; p-value shown but not required).

## Filter 1: trend (100-day MA)

| Condition | Trend |
|---|---|
| Price > MA100 by more than 3% AND MA100 higher than 20 trading days ago | Uptrend |
| Price < MA100 by more than 3% AND MA100 lower than 20 trading days ago | Downtrend |
| Anything else | Neutral (above MA) / Neutral (below MA) |

## Filter 2: benchmark regression

Excess stock return = alpha + beta × excess benchmark return. Benchmark is chosen by ticker suffix: none → S&P 500 (^GSPC), .KS → KOSPI (^KS11), .KQ → KOSDAQ (^KQ11), .T → Nikkei 225, .L → FTSE 100, .HK → Hang Seng, .SI → STI, .TW → TAIEX, .AX → ASX 200, .TO → TSX, .DE → DAX, .PA → CAC 40, and more in `BENCHMARKS`. Unknown suffix: ask the user for the benchmark and pass `--benchmark`.

## Recommendation rules (default = standard)

| Strictness | BUY | SELL | Otherwise |
|---|---|---|---|
| lenient | Uptrend and alpha not significantly negative | Downtrend and alpha not significantly positive | HOLD |
| **standard** | Uptrend and alpha > 0 | Downtrend and alpha < 0 | HOLD |
| strict | Uptrend and alpha > 0 with p < 0.05 | Downtrend and alpha < 0 with p < 0.05 | HOLD |

Flags (do not change the call): beta > 1.3 → "high beta"; R² < 0.20 → "low R² (benchmark explains little)".
To change thresholds, edit the SETTINGS block at the top of the script (MA_WINDOW, BAND, SLOPE_LOOKBACK, ALPHA_P, HIGH_BETA, LOW_R2) or the `recommend()` function.

## Context: risk and valuation (never changes the call)

A second small table, shown as context and flags only. The Buy/Sell/Hold rules above ignore it.

- Risk, from the same 1-year daily prices and the same country risk-free rate: Sharpe (annualised excess return / volatility), annualised volatility, max drawdown.
- Valuation, from Yahoo Finance (`yfinance` `.info`): trailing P/E, forward P/E, PEG, price to book, EV/EBITDA. Missing or negative values show as "–" (common for non-US tickers, e.g. Korean stocks often lack trailing P/E and P/B).
- Sector comparison: median trailing P/E, forward P/E and P/B of the 50 largest stocks in the same country and sector (Yahoo screener), shown in brackets. Needs at least 5 peer values; peers reporting in another currency are skipped. No sector median for PEG or EV/EBITDA (the screener doesn't return them).

Flags (thresholds are guesses, not user-confirmed; edit them in SETTINGS): max drawdown worse than -30% → "deep drawdown"; volatility above 40% → "high volatility"; P/E (trailing, else forward) ≥ 1.5× sector median → "expensive vs sector", ≤ 0.67× → "cheap vs sector"; PEG above 2 → "high PEG".

## Script

```python
#!/usr/bin/env python3
"""Stock trend + benchmark regression screener. NOT financial advice.

Usage:
  python stock_trend.py AAPL MSFT 005930.KS 7203.T [--years 1] [--freq daily]
        [--rf auto|0.04] [--rf-tenor 10y|3m] [--strictness standard] [--benchmark ^GSPC]
        [--no-context] [--no-sector] [--csv out.csv]
"""
import argparse, sys, datetime as dt
import numpy as np, pandas as pd

# ---------------------------------------------------------------- SETTINGS
MA_WINDOW      = 100     # trading days for the moving average
BAND           = 0.03    # price must be >3% above/below the MA to count as a trend
SLOPE_LOOKBACK = 20      # MA slope = MA today vs MA 20 trading days ago
ALPHA_P        = 0.05    # p-value threshold for "significant" alpha (5%)
HIGH_BETA      = 1.3     # flag only, does not change the call
LOW_R2         = 0.20    # flag only: benchmark explains little, alpha/beta less reliable
# Risk & valuation flags: context only, they never change the Buy/Sell/Hold call. Thresholds are guesses.
HIGH_VOL       = 0.40    # annualised volatility above 40% -> "high volatility"
DEEP_DD        = -0.30   # max drawdown worse than -30% over the window -> "deep drawdown"
EXPENSIVE_X    = 1.5     # P/E (trailing, else forward) >= 1.5x sector median -> "expensive vs sector"
CHEAP_X        = 0.67    # P/E <= 0.67x sector median -> "cheap vs sector"
HIGH_PEG       = 2.0     # PEG above 2 -> "high PEG"
PEER_N         = 50      # sector peers = largest N by market cap in the same country and sector
MIN_PEERS      = 5       # need at least this many valid peer values for a sector median

# Benchmark by ticker suffix ('' = no suffix = US). Override with --benchmark.
BENCHMARKS = {
    '': '^GSPC',   # S&P 500
    '.KS': '^KS11', # KOSPI
    '.KQ': '^KQ11', # KOSDAQ
    '.T': '^N225',  # Nikkei 225
    '.L': '^FTSE',  # FTSE 100
    '.HK': '^HSI',  # Hang Seng
    '.SI': '^STI',  # Straits Times
    '.TW': '^TWII', '.TWO': '^TWII',
    '.SS': '000001.SS', '.SZ': '399001.SZ',
    '.NS': '^NSEI', '.BO': '^BSESN',
    '.AX': '^AXJO', '.TO': '^GSPTSE', '.V': '^GSPTSE',
    '.DE': '^GDAXI', '.F': '^GDAXI', '.PA': '^FCHI', '.AS': '^AEX',
    '.SW': '^SSMI', '.MI': 'FTSEMIB.MI', '.MC': '^IBEX', '.ST': '^OMX',
    '.SA': '^BVSP', '.MX': '^MXX', '.NZ': '^NZ50', '.JK': '^JKSE',
}

# Risk-free rate: country's government bond yield from FRED (OECD data, monthly, ~2-month lag).
# 10y = IRLTLT01{CC}M156N, 3m = IR3TIB01{CC}M156N. Suffix -> country code.
RF_COUNTRY = {
    '': 'US', '.KS': 'KR', '.KQ': 'KR', '.T': 'JP', '.L': 'GB', '.AX': 'AU', '.TO': 'CA', '.V': 'CA',
    '.DE': 'DE', '.F': 'DE', '.PA': 'FR', '.AS': 'NL', '.SW': 'CH', '.MI': 'IT', '.MC': 'ES',
    '.ST': 'SE', '.MX': 'MX', '.NZ': 'NZ',
}   # Not on FRED (SG, HK, TW, CN, IN, BR, ID): pass --rf with a yield you looked up.
_RF_CACHE = {}

# Yahoo screener region code by suffix, for the sector-median comparison.
REGION = {
    '': 'us', '.KS': 'kr', '.KQ': 'kr', '.T': 'jp', '.L': 'gb', '.HK': 'hk', '.SI': 'sg',
    '.TW': 'tw', '.TWO': 'tw', '.SS': 'cn', '.SZ': 'cn', '.NS': 'in', '.BO': 'in', '.AX': 'au',
    '.TO': 'ca', '.V': 'ca', '.DE': 'de', '.F': 'de', '.PA': 'fr', '.AS': 'nl', '.SW': 'ch',
    '.MI': 'it', '.MC': 'es', '.ST': 'se', '.SA': 'br', '.MX': 'mx', '.NZ': 'nz', '.JK': 'id',
}
_PEER_CACHE = {}

def suffix_of(ticker):
    if '.' in ticker and not ticker.startswith('^'):
        suf = '.' + ticker.rsplit('.', 1)[1].upper()
        if suf in BENCHMARKS or suf in RF_COUNTRY or len(suf) > 2:
            return suf
        return ''   # BRK.B style class share -> US
    return ''

def rf_series(ticker, tenor='10y'):
    """Annual yield (decimal) as a monthly pd.Series, or None if not available."""
    cc = RF_COUNTRY.get(suffix_of(ticker))
    if not cc:
        return None, None
    sid = ('IRLTLT01' if tenor == '10y' else 'IR3TIB01') + cc + 'M156N'
    if sid not in _RF_CACHE:
        try:
            d = pd.read_csv(f'https://fred.stlouisfed.org/graph/fredgraph.csv?id={sid}',
                            index_col=0, parse_dates=True, na_values='.')
            _RF_CACHE[sid] = d.iloc[:, 0].dropna() / 100
        except Exception as e:
            print(f'warning: could not fetch {sid}: {e}', file=sys.stderr)
            _RF_CACHE[sid] = None
    return _RF_CACHE[sid], f'{cc} {tenor}'

def benchmark_for(ticker, override=None):
    if override:
        return override
    if '.' in ticker and not ticker.startswith('^'):
        suf = '.' + ticker.rsplit('.', 1)[1].upper()
        if suf in BENCHMARKS:
            return BENCHMARKS[suf]
        if len(suf) <= 3 and suf[1:].isalpha() and len(suf) == 2:  # e.g. BRK.B style US class shares
            return BENCHMARKS['']
        return None
    return BENCHMARKS['']

# ---------------------------------------------------------------- FILTER 1: TREND
def trend_filter(close: pd.Series):
    close = close.dropna()
    if len(close) < MA_WINDOW + SLOPE_LOOKBACK:
        return dict(trend='n/a', note='not enough history')
    ma = close.rolling(MA_WINDOW).mean()
    price, ma_now, ma_then = close.iloc[-1], ma.iloc[-1], ma.iloc[-1 - SLOPE_LOOKBACK]
    dist = price / ma_now - 1
    slope = ma_now / ma_then - 1
    if dist > BAND and slope > 0:
        trend = 'Uptrend'
    elif dist < -BAND and slope < 0:
        trend = 'Downtrend'
    elif dist > 0:
        trend = 'Neutral (above MA)'
    else:
        trend = 'Neutral (below MA)'
    return dict(price=price, ma100=ma_now, pct_vs_ma=dist, ma_slope_20d=slope, trend=trend,
                last_date=close.index[-1].date())

# ---------------------------------------------------------------- FILTER 2: REGRESSION
def regression_filter(stock: pd.Series, bench: pd.Series, years, freq, rf_annual):
    """rf_annual: float, or a pd.Series of annual yields (decimal) indexed by date."""
    import statsmodels.api as sm
    df = pd.concat([stock, bench], axis=1, keys=['s', 'b']).dropna()
    start = df.index[-1] - pd.DateOffset(years=years)
    df = df[df.index >= start]
    if freq == 'weekly':
        df = df.resample('W-FRI').last().dropna()
        ppy = 52
    elif freq == 'monthly':
        df = df.resample('ME').last().dropna()
        ppy = 12
    else:
        ppy = 252
    r = df.pct_change().dropna()
    if isinstance(rf_annual, pd.Series):
        rf_y = rf_annual.reindex(rf_annual.index.union(r.index)).ffill().reindex(r.index).bfill()
        rf_y = rf_y.fillna(rf_annual.iloc[-1])
    else:
        rf_y = pd.Series(float(rf_annual), index=r.index)
    rf = (1 + rf_y) ** (1 / ppy) - 1
    y, x = r['s'] - rf, r['b'] - rf
    if len(r) < 20:
        return dict(note='too few return observations')
    m = sm.OLS(y, sm.add_constant(x)).fit()
    a, b = m.params.iloc[0], m.params.iloc[1]
    return dict(alpha_ann=(1 + a) ** ppy - 1, alpha_t=m.tvalues.iloc[0], alpha_p=m.pvalues.iloc[0],
                beta=b, beta_p=m.pvalues.iloc[1], r2=m.rsquared, n_obs=int(m.nobs), rf_avg=float(rf_y.mean()))

def alpha_signal(reg):
    if 'alpha_ann' not in reg:
        return 'n/a'
    if reg['alpha_p'] < ALPHA_P:
        return 'Positive (sig)' if reg['alpha_ann'] > 0 else 'Negative (sig)'
    return 'Positive (not sig)' if reg['alpha_ann'] > 0 else 'Negative (not sig)'

# ---------------------------------------------------------------- CONTEXT: RISK RATIOS (same price window)
def risk_ratios(close: pd.Series, years, rf_annual):
    """Sharpe (excess return over the country rf), annualised volatility, max drawdown. Daily data."""
    c = close.dropna()
    c = c[c.index >= c.index[-1] - pd.DateOffset(years=years)]
    r = c.pct_change().dropna()
    if len(r) < 20:
        return {}
    if isinstance(rf_annual, pd.Series):
        rf_y = rf_annual.reindex(rf_annual.index.union(r.index)).ffill().reindex(r.index).bfill().fillna(rf_annual.iloc[-1])
    else:
        rf_y = pd.Series(float(rf_annual), index=r.index)
    ex = r - ((1 + rf_y) ** (1 / 252) - 1)
    vol = r.std() * np.sqrt(252)
    sharpe = ex.mean() / ex.std() * np.sqrt(252) if ex.std() > 0 else np.nan
    max_dd = (c / c.cummax() - 1).min()
    return dict(sharpe=sharpe, vol_ann=vol, max_dd=max_dd)

# ---------------------------------------------------------------- CONTEXT: VALUATION RATIOS
def _num(v):
    try:
        v = float(v)
        return v if np.isfinite(v) else None
    except (TypeError, ValueError):
        return None

def sector_medians(region, sector):
    """Median trailing P/E, forward P/E and P/B of the largest PEER_N stocks in the same country and
    sector (Yahoo screener). Peers reporting in another currency or with negative values are skipped."""
    key = (region, sector)
    if key in _PEER_CACHE:
        return _PEER_CACHE[key]
    out = {}
    try:
        import yfinance as yf
        from yfinance import EquityQuery as Q
        res = yf.screen(Q('and', [Q('eq', ['region', region]), Q('eq', ['sector', sector])]),
                        size=PEER_N, sortField='intradaymarketcap', sortAsc=False)
        quotes = [q for q in res.get('quotes', []) if q.get('currency') == q.get('financialCurrency', q.get('currency'))]
        for f in ('trailingPE', 'forwardPE', 'priceToBook'):
            vals = [v for v in (_num(q.get(f)) for q in quotes) if v is not None and v > 0]
            if len(vals) >= MIN_PEERS:
                out[f] = float(np.median(vals))
        out['n_peers'] = len(quotes)
    except Exception as e:
        print(f'warning: sector screen failed for {region}/{sector}: {e}', file=sys.stderr)
    _PEER_CACHE[key] = out
    return out

def valuation_ratios(ticker, compare_sector=True):
    """Trailing/forward P/E, PEG, P/B, EV/EBITDA from Yahoo, plus sector medians. Missing fields -> None."""
    try:
        import yfinance as yf
        info = yf.Ticker(ticker).info or {}
    except Exception as e:
        print(f'warning: no fundamentals for {ticker}: {e}', file=sys.stderr)
        return {}
    pos = lambda v: v if v is not None and v > 0 else None   # negative P/E etc. is not meaningful
    v = dict(pe=pos(_num(info.get('trailingPE'))), fwd_pe=pos(_num(info.get('forwardPE'))),
             peg=pos(_num(info.get('trailingPegRatio') or info.get('pegRatio'))),
             pb=pos(_num(info.get('priceToBook'))), ev_ebitda=pos(_num(info.get('enterpriseToEbitda'))),
             sector=info.get('sector'))
    region = REGION.get(suffix_of(ticker))
    if compare_sector and region and v['sector']:
        med = sector_medians(region, v['sector'])
        v.update(sec_pe=med.get('trailingPE'), sec_fwd_pe=med.get('forwardPE'), sec_pb=med.get('priceToBook'))
    return v

def context_flags(row):
    """Flags only. They do not change the call."""
    f = []
    g = lambda k: row.get(k) if row.get(k) is not None and not (isinstance(row.get(k), float) and np.isnan(row.get(k))) else None
    if g('max_dd') is not None and row['max_dd'] < DEEP_DD: f.append('deep drawdown')
    if g('vol_ann') is not None and row['vol_ann'] > HIGH_VOL: f.append('high volatility')
    pe, sec = (g('pe'), g('sec_pe')) if g('pe') and g('sec_pe') else (g('fwd_pe'), g('sec_fwd_pe'))
    if pe and sec:
        if pe >= EXPENSIVE_X * sec: f.append('expensive vs sector')
        elif pe <= CHEAP_X * sec: f.append('cheap vs sector')
    if g('peg') is not None and row['peg'] > HIGH_PEG: f.append('high PEG')
    return '; '.join(f)

# ---------------------------------------------------------------- RECOMMENDATION RULES
def recommend(trend, asig, strictness):
    up, down = trend == 'Uptrend', trend == 'Downtrend'
    a_pos_sig, a_neg_sig = asig == 'Positive (sig)', asig == 'Negative (sig)'
    a_pos, a_neg = asig.startswith('Positive'), asig.startswith('Negative')
    if strictness == 'lenient':      # trend decides unless alpha is significantly against it
        if up and not a_neg_sig: return 'BUY'
        if down and not a_pos_sig: return 'SELL'
    elif strictness == 'strict':     # trend AND significant alpha must agree
        if up and a_pos_sig: return 'BUY'
        if down and a_neg_sig: return 'SELL'
    else:                            # standard: trend AND alpha sign must agree
        if up and a_pos: return 'BUY'
        if down and a_neg: return 'SELL'
    return 'HOLD'

# ---------------------------------------------------------------- MAIN
def download(tickers, start):
    import yfinance as yf
    data = yf.download(sorted(set(tickers)), start=start, auto_adjust=True, progress=False,
                       group_by='column', threads=True)
    close = data['Close']
    if isinstance(close, pd.Series):
        close = close.to_frame(tickers[0])
    return close

def run(tickers, years=1, freq='daily', rf='auto', rf_tenor='10y', strictness='standard', bench_override=None, close=None,
        context=True, compare_sector=True):
    tickers = [t.strip().upper() for t in tickers if t.strip()]
    bmap = {t: benchmark_for(t, bench_override) for t in tickers}
    if close is None:
        start = (dt.date.today() - dt.timedelta(days=int(365 * years + 250))).isoformat()
        close = download(tickers + [b for b in bmap.values() if b], start)
    rows = []
    for t in tickers:
        row = dict(ticker=t, benchmark=bmap[t] or '?')
        if t not in close or close[t].dropna().empty:
            row.update(trend='n/a', alpha_signal='n/a', rec='N/A', notes='no price data (check ticker/suffix)')
            rows.append(row); continue
        row.update(trend_filter(close[t]))
        b = bmap[t]
        if rf == 'auto':
            rfs, row['rf_src'] = rf_series(t, rf_tenor)
            if rfs is None:
                rfs, row['rf_src'] = 0.0, 'n/a, used'
        else:
            rfs, row['rf_src'] = float(rf), 'manual'
        reg = regression_filter(close[t], close[b], years, freq, rfs) if b and b in close and not close[b].dropna().empty else {'note': 'no benchmark'}
        row.update(reg)
        row['alpha_signal'] = alpha_signal(reg)
        row['rec'] = recommend(row['trend'], row['alpha_signal'], strictness)
        notes = [reg.get('note', ''), row.get('note', '')]
        if 'beta' in reg and reg['beta'] > HIGH_BETA: notes.append('high beta')
        if 'r2' in reg and reg['r2'] < LOW_R2: notes.append('low R² (benchmark explains little)')
        row['notes'] = '; '.join(n for n in notes if n)
        if context:   # risk + valuation: shown as context and flags only, never used in recommend()
            row.update(risk_ratios(close[t], years, rfs))
            row.update(valuation_ratios(t, compare_sector))
            row['flags'] = context_flags(row)
        rows.append(row)
    return pd.DataFrame(rows)

def to_markdown(df):
    """Compact summary: one row per stock."""
    ok = lambda v: v is not None and not (isinstance(v, float) and np.isnan(v))
    out = ['| Ticker | Trend (price vs MA100) | Alpha ann. (p) | Beta | R² | Call |', '|---|---|---|---|---|---|']
    for _, r in df.iterrows():
        g = lambda k: r[k] if k in r and ok(r[k]) else None
        trend = r['trend'] + (f" ({g('pct_vs_ma'):+.1%})" if g('pct_vs_ma') is not None else '')
        alpha = f"{g('alpha_ann'):+.1%} ({g('alpha_p'):.2f})" if g('alpha_ann') is not None else '–'
        beta = f"{g('beta'):.2f}" if g('beta') is not None else '–'
        r2 = f"{g('r2'):.2f}" if g('r2') is not None else '–'
        call = f"**{r['rec']}**" + (f" ⚠ {r['notes']}" if r.get('notes') else '')
        out.append(f"| {r['ticker']} | {trend} | {alpha} | {beta} | {r2} | {call} |")
    return '\n'.join(out)

def context_markdown(df):
    """Second small table: risk + valuation context. Sector median in brackets where available."""
    if 'sharpe' not in df and 'pe' not in df:
        return ''
    def f(r, k, fmt):
        v = r.get(k)
        return fmt.format(v) if v is not None and not (isinstance(v, float) and np.isnan(v)) else '–'
    def vs(r, k, sk):
        s = f(r, k, '{:.1f}')
        return s + (f" ({f(r, sk, '{:.1f}')})" if f(r, sk, '{:.1f}') != '–' else '')
    out = ['| Ticker | Sharpe | Vol | Max DD | P/E ttm (sector) | Fwd P/E (sector) | PEG | P/B (sector) | EV/EBITDA | Flags |',
           '|---|---|---|---|---|---|---|---|---|---|']
    for _, r in df.iterrows():
        r = r.to_dict()
        out.append(f"| {r['ticker']} | {f(r, 'sharpe', '{:.2f}')} | {f(r, 'vol_ann', '{:.0%}')} | {f(r, 'max_dd', '{:.0%}')} | "
                   f"{vs(r, 'pe', 'sec_pe')} | {vs(r, 'fwd_pe', 'sec_fwd_pe')} | {f(r, 'peg', '{:.2f}')} | "
                   f"{vs(r, 'pb', 'sec_pb')} | {f(r, 'ev_ebitda', '{:.1f}')} | {r.get('flags') or ''} |")
    return '\n'.join(out)

if __name__ == '__main__':
    ap = argparse.ArgumentParser()
    ap.add_argument('tickers', nargs='+')
    ap.add_argument('--years', type=float, default=1)
    ap.add_argument('--freq', choices=['daily', 'weekly', 'monthly'], default='daily')
    ap.add_argument('--rf', default='auto', help="'auto' = country bond yield from FRED, or a number like 0.04")
    ap.add_argument('--rf-tenor', choices=['10y', '3m'], default='10y')
    ap.add_argument('--strictness', choices=['lenient', 'standard', 'strict'], default='standard')
    ap.add_argument('--benchmark', default=None, help='force one benchmark for all tickers')
    ap.add_argument('--no-context', action='store_true', help='skip the risk + valuation table')
    ap.add_argument('--no-sector', action='store_true', help='skip the sector-median lookup (faster)')
    ap.add_argument('--csv', default=None)
    a = ap.parse_args()
    df = run(a.tickers, a.years, a.freq, a.rf, a.rf_tenor, a.strictness, a.benchmark,
             context=not a.no_context, compare_sector=not a.no_sector)
    print(to_markdown(df))
    ctx = '' if a.no_context else context_markdown(df)
    if ctx:
        print('\nRisk & valuation (context only, does not change the call):\n' + ctx)
    rfp = lambda r: f"rf {r['rf_src']} {r['rf_avg']:.2%}" if 'rf_avg' in r and pd.notna(r['rf_avg']) else f"rf {r.get('rf_src', '?')}"
    print("\nBenchmark / risk-free: " + ', '.join(f"{r['ticker']}→{r['benchmark']} ({rfp(r)})" for _, r in df.iterrows()))
    print(f"Settings: MA {MA_WINDOW}d, band ±{BAND:.0%}, slope lookback {SLOPE_LOOKBACK}d, "
          f"{a.years:g}y {a.freq} returns, rf {a.rf} ({a.rf_tenor}), alpha sig p<{ALPHA_P}, strictness {a.strictness}.")
    if ctx:
        print(f"Context: Sharpe/vol/max DD on the same {a.years:g}y daily prices and rf. Sector = median of the largest {PEER_N} "
              f"stocks in the same country and sector (Yahoo screener). Flags (guesses): max DD < {DEEP_DD:.0%}, vol > {HIGH_VOL:.0%}, "
              f"P/E >= {EXPENSIVE_X}x or <= {CHEAP_X}x sector, PEG > {HIGH_PEG}.")
    print("Not financial advice. Mechanical screen on historical prices only.")
    if a.csv:
        df.to_csv(a.csv, index=False); print(f'Saved {a.csv}')
```
