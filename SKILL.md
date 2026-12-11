---
name: stock-trend-analysis
description: Screen any list of stock tickers with a 100-day moving-average trend filter and a benchmark regression (alpha, beta, R²), then give a rule-based Buy/Sell/Hold call, with risk (Sharpe, volatility, max drawdown) and valuation (P/E, PEG, P/B, EV/EBITDA vs sector) and last-week news sentiment from established sources as context.
---

# Stock trend analysis

Use this when the user gives one or more stock tickers (any market) and wants trend, alpha/beta, or a Buy/Sell/Hold screen.

## Steps

1. Collect tickers in Yahoo Finance format: US plain (`AAPL`), Korea `005930.KS` / `035720.KQ`, Japan `7203.T`, UK `HSBA.L`, Hong Kong `0700.HK`, Singapore `D05.SI`, etc. If the user gives a company name, look up the Yahoo symbol and say which one you used.
2. Install deps if missing: `pip install -q yfinance statsmodels pandas numpy vaderSentiment`.
3. Write the script below to `stock_trend.py` (in a scratch dir) and run:
   `python stock_trend.py TICKER1 TICKER2 ...`
   Options: `--years 1` (regression window), `--freq daily|weekly|monthly`, `--rf auto|0.04` (risk-free rate), `--rf-tenor 10y|3m`, `--strictness lenient|standard|strict`, `--benchmark ^GSPC` (force one benchmark), `--no-context` (skip the risk + valuation table), `--no-sector` (skip the sector-median lookup), `--no-news` (skip news sentiment), `--news-days 7`, `--csv out.csv`.
   If Yahoo hosts are blocked by the network, tell the user which host was refused; never invent prices.
4. Reply with the compact table the script prints (one row per stock), the second small "Risk & valuation" table, the third small "News sentiment" table (see the news section for how to review it), the benchmark line, then 1 short sentence per stock only where something stands out (e.g. strong trend vs. negative alpha, high beta, low R², deep drawdown, expensive vs sector). Keep it uncluttered: the user wants a summary of the regression, not full stats output.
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

## Context: news sentiment, last 7 days, established sources only (never changes the call)

A third small table, shown as context and a flag only. The Buy/Sell/Hold rules above ignore it.

- Window: headlines published in the last 7 days (`NEWS_DAYS`, `--news-days`).
- Purpose: an overview of what the press is saying. The user does not want it to influence Buy/Sell/Hold.
- Sources: only publishers in `NEWS_SOURCES` (user asked for established outlets; the user named The Straits Times, The Business Times, WSJ, The Economist and Yahoo News). Default list (about 75 outlets): The Straits Times, The Business Times, WSJ, Barron's, MarketWatch, The Economist, Yahoo Finance / Yahoo News (Yahoo's own newsroom only, not the syndicated blogs it hosts), Reuters, Bloomberg, Financial Times, CNBC, AP, NYT, Washington Post, Investor's Business Daily, Fortune, Forbes, Axios, BBC, Guardian, Business Insider, Morningstar, Nikkei / Nikkei Asia, Japan Times, SCMP, The Standard (HK), Caixin, CNA, The Edge Singapore/Malaysia, Taipei Times, DigiTimes, Economic Times, Mint, AFR, Korea Herald, Korea JoongAng Daily, Yonhap, Korea Times, Chosun Ilbo, Maeil Business, Korea Economic Daily, Handelsblatt, Les Echos and more. Content farms and blogs (Motley Fool, 24/7 Wall St., Insider Monkey, Simply Wall St., GuruFocus, TIKR, Stocktwits, Benzinga, press releases) are excluded. Edit the dict to change it.
- Fetching (free, no keys): Yahoo Finance search news via `yfinance` (by ticker and company name; filtered by publisher name), plus Google News RSS search (`news.google.com`, which carries each item's source site; this is what finds Straits Times / Business Times / Korea Herald coverage for SG and KR stocks). If Google News is unreachable the script warns and uses Yahoo only, which is thin outside the US.
- Relevance: a headline must name the company (Yahoo short name, ticker, or `NEWS_ALIASES`), so market-wide stories merely tagged with the ticker are skipped. Names in `NEWS_ALIASES` are also used as search terms: add one when the press uses a short name the Yahoo name lacks (e.g. `O39.SI` → OCBC, `U11.SI` → UOB).
- Scoring (standalone script): VADER compound score of each headline, with finance terms added (`FIN_LEXICON`: beat/miss, upgrade/downgrade, surge/plunge, probe, lawsuit, buyback...). Average ≥ +0.10 → positive, ≤ -0.10 → negative, else neutral (thresholds are guesses). Headline text only; paywalls don't matter.
- Flag: Uptrend + negative news → "bullish trend but negative news"; Downtrend + positive news → "bearish trend but positive news".
- No matching headlines → "no news" with 0 articles. Never invent or paraphrase headlines into existence; only show what the script returned.

When running inside Claude: read the headlines the script returned (import the script and call `news_sentiment(ticker, company)` to see all of them in `news_all`) and check the lexicon label. If it is clearly wrong (sarcasm, "falls less than feared", a story where the company is only mentioned in passing), give your own label and write it as "Claude: negative (lexicon said neutral)" with a few words of reason. Don't fetch extra articles to fill a "no news" row unless the user asks; if you do, keep to the same allowlist and 7-day window and cite source and date.

## Script

```python
#!/usr/bin/env python3
"""Stock trend + benchmark regression screener. NOT financial advice.

Usage:
  python stock_trend.py AAPL MSFT 005930.KS 7203.T [--years 1] [--freq daily]
        [--rf auto|0.04] [--rf-tenor 10y|3m] [--strictness standard] [--benchmark ^GSPC]
        [--no-context] [--no-sector] [--no-news] [--news-days 7] [--csv out.csv]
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
# News sentiment: context and flag only, it never changes the Buy/Sell/Hold call.
NEWS_DAYS      = 7       # only headlines published in the last N days
NEWS_POS       = 0.10    # average headline score >= +0.10 -> positive (guess)
NEWS_NEG       = -0.10   # average headline score <= -0.10 -> negative (guess)
NEWS_TOP       = 2       # headlines shown per stock
# Established sources only. Matched against the publisher name (Yahoo) or the source site (Google News).
# Edit freely: publisher name (lower case) -> site domain.
NEWS_SOURCES = {
    'the straits times': 'straitstimes.com', 'straits times': 'straitstimes.com',
    'the business times': 'businesstimes.com.sg', 'business times': 'businesstimes.com.sg',
    'the wall street journal': 'wsj.com', 'wsj': 'wsj.com', 'barron\'s': 'barrons.com', 'marketwatch': 'marketwatch.com',
    'the economist': 'economist.com', 'economist': 'economist.com',
    'yahoo finance': 'finance.yahoo.com', 'yahoo news': 'news.yahoo.com', 'yahoo finance video': 'finance.yahoo.com',
    'reuters': 'reuters.com', 'bloomberg': 'bloomberg.com', 'financial times': 'ft.com', 'cnbc': 'cnbc.com',
    'associated press': 'apnews.com', 'ap news': 'apnews.com', 'the new york times': 'nytimes.com',
    'nikkei asia': 'asia.nikkei.com', 'south china morning post': 'scmp.com', 'cna': 'channelnewsasia.com',
    'the edge singapore': 'theedgesingapore.com', 'the korea herald': 'koreaherald.com', 'korea herald': 'koreaherald.com',
    'korea joongang daily': 'koreajoongangdaily.joins.com', 'yonhap news agency': 'yna.co.kr', 'the korea times': 'koreatimes.co.kr',
    # US / global
    'the washington post': 'washingtonpost.com', 'investor\'s business daily': 'investors.com', 'fortune': 'fortune.com',
    'forbes': 'forbes.com', 'axios': 'axios.com', 'bbc': 'bbc.com', 'bbc news': 'bbc.co.uk', 'the guardian': 'theguardian.com',
    'fox business': 'foxbusiness.com', 'cnn': 'cnn.com', 'cnn business': 'cnn.com', 'politico': 'politico.com',
    'business insider': 'businessinsider.com', 'the information': 'theinformation.com', 'dow jones newswires': 'dowjones.com',
    'morningstar': 'morningstar.com', 'kiplinger': 'kiplinger.com', 'the telegraph': 'telegraph.co.uk',
    # Asia
    'the edge malaysia': 'theedgemalaysia.com', 'the star': 'thestar.com.my', 'today': 'todayonline.com',
    'the japan times': 'japantimes.co.jp', 'nikkei': 'nikkei.com', 'kyodo news': 'kyodonews.net', 'caixin global': 'caixinglobal.com',
    'the standard': 'thestandard.com.hk', 'hong kong free press': 'hongkongfp.com', 'taipei times': 'taipeitimes.com',
    'focus taiwan': 'focustaiwan.tw', 'digitimes': 'digitimes.com', 'the economic times': 'economictimes.indiatimes.com',
    'mint': 'livemint.com', 'business standard': 'business-standard.com', 'the hindu businessline': 'thehindubusinessline.com',
    'the australian financial review': 'afr.com', 'the sydney morning herald': 'smh.com.au', 'abc news (au)': 'abc.net.au',
    'bangkok post': 'bangkokpost.com', 'the jakarta post': 'thejakartapost.com', 'vnexpress international': 'e.vnexpress.net',
    'chosun ilbo': 'chosun.com', 'the chosun daily': 'english.chosun.com', 'maeil business': 'mk.co.kr',
    'the korea economic daily': 'kedglobal.com', 'businesskorea': 'businesskorea.co.kr', 'pulse by maeil business news korea': 'pulsenews.co.kr',
    # Europe
    'handelsblatt': 'handelsblatt.com', 'les echos': 'lesechos.fr', 'le monde': 'lemonde.fr', 'dw': 'dw.com',
    'the times': 'thetimes.co.uk', 'city a.m.': 'cityam.com', 'politico europe': 'politico.eu',
}
# Extra names to look for in headlines when the Yahoo company name is not how the press writes it.
NEWS_ALIASES = {'005930.KS': ['Samsung'], 'D05.SI': ['DBS'], 'O39.SI': ['OCBC'], 'U11.SI': ['UOB'], 'GOOGL': ['Google', 'Alphabet'], 'GOOG': ['Google', 'Alphabet']}
# Google News edition by suffix (for the RSS search). Default US English.
NEWS_EDITION = {'.SI': ('en-SG', 'SG'), '.KS': ('en-US', 'US'), '.HK': ('en-HK', 'HK'), '.L': ('en-GB', 'GB'),
                '.AX': ('en-AU', 'AU'), '.NS': ('en-IN', 'IN'), '.BO': ('en-IN', 'IN'), '.TO': ('en-CA', 'CA')}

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
             sector=info.get('sector'), company=info.get('longName') or info.get('shortName'))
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

# ---------------------------------------------------------------- CONTEXT: NEWS SENTIMENT (last NEWS_DAYS, allowlisted sources)
# Finance words VADER's general lexicon misses or mis-scores. Scale -4..+4 like VADER. Guesses, edit freely.
FIN_LEXICON = {
    'beat': 2.0, 'beats': 2.0, 'tops': 1.5, 'record': 1.5, 'upgrade': 2.0, 'upgrades': 2.0, 'upgraded': 2.0,
    'outperform': 2.0, 'surge': 2.5, 'surges': 2.5, 'soar': 2.5, 'soars': 2.5, 'jump': 1.5, 'jumps': 1.5,
    'rally': 2.0, 'rallies': 2.0, 'climb': 1.2, 'climbs': 1.2, 'rise': 1.0, 'rises': 1.0, 'gain': 1.2, 'gains': 1.2,
    'buyback': 1.5, 'dividend': 1.0, 'raises': 1.0, 'expand': 1.0, 'expands': 1.0, 'bullish': 2.0, 'rebound': 1.5,
    'miss': -2.0, 'misses': -2.0, 'downgrade': -2.0, 'downgrades': -2.0, 'downgraded': -2.0, 'underperform': -2.0,
    'plunge': -2.5, 'plunges': -2.5, 'tumble': -2.0, 'tumbles': -2.0, 'slump': -2.0, 'slumps': -2.0, 'sink': -1.5,
    'sinks': -1.5, 'slide': -1.5, 'slides': -1.5, 'fall': -1.2, 'falls': -1.2, 'drop': -1.2, 'drops': -1.2,
    'sell-off': -2.0, 'selloff': -2.0, 'lawsuit': -1.5, 'probe': -1.5, 'investigation': -1.5, 'fine': -1.0,
    'fined': -1.5, 'recall': -1.5, 'layoffs': -1.5, 'cuts': -1.0, 'warning': -1.5, 'bearish': -2.0, 'halt': -1.5,
    'pause': -1.0, 'delay': -1.0, 'delays': -1.0, 'weak': -1.5, 'fears': -1.5, 'concerns': -1.0,
}
_VADER = None

def _vader():
    global _VADER
    if _VADER is None:
        from vaderSentiment.vaderSentiment import SentimentIntensityAnalyzer
        _VADER = SentimentIntensityAnalyzer()
        _VADER.lexicon.update(FIN_LEXICON)
    return _VADER

def _source_ok(name='', url=''):
    """Return the allowlisted source name, or None."""
    n = (name or '').strip().lower()
    if n in NEWS_SOURCES:
        return name.strip()
    u = (url or '').lower()
    for pub, dom in NEWS_SOURCES.items():
        if dom and dom in u:
            return name.strip() or pub.title()
    return None

def _clean_name(company):
    import re
    c = re.sub(r'[,.]', ' ', company or '')
    c = re.sub(r'\b(inc|corp|corporation|co|company|ltd|limited|plc|holdings?|group|the|class [a-z]|sa|ag|nv|se)\b', ' ',
               c, flags=re.I)
    return ' '.join(c.split())

def _name_keys(ticker, company):
    """Words a headline must contain to count as being about this company."""
    import re
    keys = set(NEWS_ALIASES.get(ticker, []))
    base = ticker.split('.')[0]
    if base.isalpha() and len(base) >= 2:
        keys.add(base)
    if company:
        c = _clean_name(company)
        if c:
            keys.add(c)
            first = c.split()[0]
            if len(first) >= 3:
                keys.add(first)
    return [k for k in keys if k]

def _mentions(title, keys):
    import re
    return any(re.search(r'(?<![A-Za-z])' + re.escape(k) + r'(?![A-Za-z])', title, re.I) for k in keys)

def _yahoo_news(ticker, queries, since):
    import yfinance as yf
    out = []
    for q in queries:
        try:
            items = yf.Search(q, news_count=50, max_results=1).news or []
        except Exception as e:
            print(f'warning: Yahoo news search failed for {q}: {e}', file=sys.stderr)
            continue
        for a in items:
            when = dt.datetime.fromtimestamp(a.get('providerPublishTime', 0), dt.timezone.utc)
            if when < since:
                continue
            # url left empty on purpose: Yahoo hosts syndicated stories on finance.yahoo.com, so only the
            # publisher name says who wrote it.
            out.append(dict(title=a.get('title', ''), source=a.get('publisher', ''), url='', link=a.get('link', ''), date=when,
                            tagged=ticker in (a.get('relatedTickers') or [])))
    return out

def _google_news(ticker, query, days, since):
    """Google News RSS search. Free, no key; source site is in each item. Fails quietly if blocked."""
    import urllib.request, urllib.parse, xml.etree.ElementTree as ET
    from email.utils import parsedate_to_datetime
    hl, gl = NEWS_EDITION.get(suffix_of(ticker), ('en-US', 'US'))
    url = ('https://news.google.com/rss/search?' +
           urllib.parse.urlencode({'q': f'{query} when:{days}d', 'hl': hl, 'gl': gl, 'ceid': f'{gl}:en'}))
    import time
    req = urllib.request.Request(url, headers={'User-Agent': 'Mozilla/5.0 (stock_trend.py)'})
    for attempt in range(2):   # one retry: Google sometimes rate-limits back-to-back queries
        try:
            root = ET.fromstring(urllib.request.urlopen(req, timeout=15).read())
            break
        except Exception as e:
            if attempt:
                print(f'warning: Google News RSS unavailable for {query} ({type(e).__name__}); using Yahoo news only',
                      file=sys.stderr)
                return []
            time.sleep(2)
    out = []
    for it in root.iter('item'):
        src = it.find('source')
        name, site = (src.text or '', src.get('url', '')) if src is not None else ('', '')
        title = it.findtext('title') or ''
        if name and title.endswith(' - ' + name):
            title = title[: -len(name) - 3]
        try:
            when = parsedate_to_datetime(it.findtext('pubDate'))
        except Exception:
            continue
        if when >= since:
            out.append(dict(title=title, source=name, url=site, date=when, tagged=False))
    return out

def news_sentiment(ticker, company=None, days=NEWS_DAYS):
    """Headlines from the last `days` days, from allowlisted sources only, about this company.
    Scored with VADER + FIN_LEXICON on the headline text. Never invents headlines: no match -> 'no news'."""
    since = dt.datetime.now(dt.timezone.utc) - dt.timedelta(days=days)
    keys = _name_keys(ticker, company)
    name_q = _clean_name(company) or (NEWS_ALIASES.get(ticker) or [ticker])[0]   # search query, e.g. "Samsung Electronics"
    aliases = NEWS_ALIASES.get(ticker, [])   # also searched, e.g. "OCBC" for Oversea-Chinese Banking Corporation
    raw = _yahoo_news(ticker, list(dict.fromkeys([ticker, name_q] + aliases)), since)
    raw += _google_news(ticker, ' OR '.join(f'"{q}"' for q in dict.fromkeys([name_q] + aliases)), days, since)
    seen, arts = set(), []
    for a in sorted(raw, key=lambda a: a['date'], reverse=True):
        src = _source_ok(a['source'], a['url'])
        k = ''.join(ch for ch in a['title'].lower() if ch.isalnum())[:80]
        if not src or k in seen or not a['title']:
            continue
        if not _mentions(a['title'], keys):   # market-wide stories tagged with the ticker are skipped
            continue
        seen.add(k)
        try:
            a['score'] = _vader().polarity_scores(a['title'])['compound']
        except ImportError:
            print('warning: pip install vaderSentiment for news scores', file=sys.stderr)
            return dict(news='n/a', news_n=0, news_note='vaderSentiment not installed')
        a['source'] = src
        arts.append(a)
    if not arts:
        return dict(news='no news', news_n=0, news_score=None, news_top=[])
    avg = float(np.mean([a['score'] for a in arts]))
    label = 'positive' if avg >= NEWS_POS else 'negative' if avg <= NEWS_NEG else 'neutral'
    top = sorted(arts, key=lambda a: abs(a['score']), reverse=True)[:NEWS_TOP]
    return dict(news=label, news_n=len(arts), news_score=avg,
                news_top=[dict(title=a['title'], source=a['source'], date=a['date'].date().isoformat(),
                               score=round(a['score'], 2)) for a in top],
                news_all=[dict(title=a['title'], source=a['source'], date=a['date'].date().isoformat(),
                               score=round(a['score'], 2)) for a in arts])

def news_flag(trend, news):
    """Flag only. Trend and news pointing in opposite directions."""
    if trend == 'Uptrend' and news == 'negative': return 'bullish trend but negative news'
    if trend == 'Downtrend' and news == 'positive': return 'bearish trend but positive news'
    return ''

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
        context=True, compare_sector=True, news=True, news_days=NEWS_DAYS):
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
        if news:      # news sentiment: context and a flag only, never used in recommend()
            company = row.get('company')
            if company is None:
                try:
                    import yfinance as yf
                    inf = yf.Ticker(t).info or {}
                    company = inf.get('longName') or inf.get('shortName')
                except Exception:
                    company = None
            row.update(news_sentiment(t, company, news_days))
            row['news_flag'] = news_flag(row['trend'], row['news'])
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

def news_markdown(df):
    """Third small table: news sentiment, last N days, allowlisted sources only."""
    if 'news' not in df:
        return ''
    out = ['| Ticker | News | Articles | Top headlines (source, date) | Flag |', '|---|---|---|---|---|']
    for _, r in df.iterrows():
        r = r.to_dict()
        sc = r.get('news_score')
        lab = r.get('news') or 'n/a'
        if sc is not None and not (isinstance(sc, float) and np.isnan(sc)):
            lab += f' ({sc:+.2f})'
        top = r.get('news_top') if isinstance(r.get('news_top'), list) else []
        heads = '<br>'.join(f"{h['title']} ({h['source']}, {h['date']})".replace('|', '/') for h in top) or '–'
        n = r.get('news_n')
        n = int(n) if n is not None and not (isinstance(n, float) and np.isnan(n)) else 0
        out.append(f"| {r['ticker']} | {lab} | {n} | {heads} | {r.get('news_flag') or ''} |")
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
    ap.add_argument('--no-news', action='store_true', help='skip the news sentiment table')
    ap.add_argument('--news-days', type=int, default=NEWS_DAYS, help='look back this many days for news (default 7)')
    ap.add_argument('--csv', default=None)
    a = ap.parse_args()
    df = run(a.tickers, a.years, a.freq, a.rf, a.rf_tenor, a.strictness, a.benchmark,
             context=not a.no_context, compare_sector=not a.no_sector, news=not a.no_news, news_days=a.news_days)
    print(to_markdown(df))
    ctx = '' if a.no_context else context_markdown(df)
    if ctx:
        print('\nRisk & valuation (context only, does not change the call):\n' + ctx)
    nws = '' if a.no_news else news_markdown(df)
    if nws:
        print(f'\nNews sentiment, last {a.news_days} days, established sources only (context only, does not change the call):\n' + nws)
    rfp = lambda r: f"rf {r['rf_src']} {r['rf_avg']:.2%}" if 'rf_avg' in r and pd.notna(r['rf_avg']) else f"rf {r.get('rf_src', '?')}"
    print("\nBenchmark / risk-free: " + ', '.join(f"{r['ticker']}→{r['benchmark']} ({rfp(r)})" for _, r in df.iterrows()))
    print(f"Settings: MA {MA_WINDOW}d, band ±{BAND:.0%}, slope lookback {SLOPE_LOOKBACK}d, "
          f"{a.years:g}y {a.freq} returns, rf {a.rf} ({a.rf_tenor}), alpha sig p<{ALPHA_P}, strictness {a.strictness}.")
    if ctx:
        print(f"Context: Sharpe/vol/max DD on the same {a.years:g}y daily prices and rf. Sector = median of the largest {PEER_N} "
              f"stocks in the same country and sector (Yahoo screener). Flags (guesses): max DD < {DEEP_DD:.0%}, vol > {HIGH_VOL:.0%}, "
              f"P/E >= {EXPENSIVE_X}x or <= {CHEAP_X}x sector, PEG > {HIGH_PEG}.")
    if nws:
        print(f"News: headlines from Yahoo Finance search and Google News RSS, kept only if the source is in NEWS_SOURCES and the "
              f"headline names the company. Score = average VADER compound (with finance terms) of the headlines; positive >= {NEWS_POS:+.2f}, "
              f"negative <= {NEWS_NEG:+.2f} (guesses). Headline text only, not full articles.")
    print("Not financial advice. Mechanical screen on historical prices only.")
    if a.csv:
        df.drop(columns=[c for c in ('news_top', 'news_all') if c in df]).to_csv(a.csv, index=False); print(f'Saved {a.csv}')
```
