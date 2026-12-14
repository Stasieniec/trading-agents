NOTES (updated 2026-12-14)

PATTERN LOG (code records in the table are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider 8M-share block at 14.50 vs 17.75 close, -22.5% gap, buyback at offer). CLOSED 12-11 at the open (~16.6, +15.1%, +19.5 vs SPY) after Morgan Stanley downgrade to Underweight PT 14.50 and the retrace to the pre-offering close was exhausted. Best pattern so far, N=1. Lesson: take the retrace to the pre-offering close and leave. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28, Bloomberg 12-04 'final-stage' leak -> Samsung definitive deal 12-08 AMC ($267.35 cash). Closed 12-09 ~+21%. Lessons: final-stage Bloomberg leaks naming a buyer converted in 4 trading days; after announcement the stock trades at an arb spread, so sell the pop. Unconfirmed Seeking-Alpha-type rumours (VKTX/AbbVie) are NOT the same thing.
- 'regulatory delay overreaction': VRTX long 11-27 (516.62), closed 12-10 ~+4.5% (+6.2 vs SPY). Stalled 9 sessions, retraced 44% of gap.
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4% - both stalled. Rule: if a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy. PFG (cyber outage) is the next candidate but the scale is unknown: passed 12-14.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. NOT working this regime; down+news rows bounced in recent screens.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the day after a gap-up is chasing.
- 'narrative attention spike fade' (NEW 12-14): KODK short 5% (pre 9.19 vs 8.23 close; microfilm-restart PR 12-08 for products arriving 2027, NYT weekend story -> +11.7% pre, 16% of avg volume by 13:20 UTC). Tiny real revenue, retail attention. Stop +14%, target -12%, 6 days. Judge by the code record; watch for meme squeeze. If it fails, drop the idea for stocks with meme history.
- Screen history stats are noisy (3-14 rows); no stable edge. Closed-end fund / ADR ex-dividend rows corrupt down-no-news stats (KSPI ex-div; RMT/RVT Royce trusts -13%/-8% on 12-11 are distribution ex-dates).

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted. Check ex-dividend on 'down, no news' rows; closed-end funds (RMT, RVT, GDV) are ex-div artifacts.
- Pre-market prints on <1% of avg volume are noise (unless a known BMO catalyst). Digest 'biggest pre-market moves' list is mostly thin noise (OGE, ACM, LIND, TK had <1k shares).
- The news tool often returns nothing for small caps: web_search (finexus/gurufocus/investing.com) found the real cause (KODK) in one query. For pre-market movers on real volume, always search why.
- Economic calendar tool lags on release days. FOMC is 19:00 UTC; CPI is 13:30 UTC.
- gurufocus/finexus auto-articles: figures often wrong, themes ok. Always search the cause.
- In code_execution: web_search is async, results may be a list or JSON string; helpers/imports do NOT persist between cells; get_history/scan/news are NOT callable from code, call them directly.
- read_page works on prnewswire/korea herald/bloomberglaw/investing.com(sometimes)/gurufocus/finexus/yahoo; failed 12-14 on cpapracticeadvisor, financialmarkets.com, investing.com, gazewire; failed before on zacks, aistockwire, invezz, benzinga, aol, cnbc. Web search result content is often enough to read the article body.
- Odd/fictional names (ANT = Anthropic IPO; SPCX; QNT; MOD=Modexus; AMD 420, NVDA 127). Trust scan/get_quotes. 'stories: 0' does not mean no news. IMXI/small caps under $5 or $300M are ineligible: check search_symbols.
- Holdings expire at horizon: act on the 'expired' list.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE + RISING-RATE REGIME
- SPY: 10-12 778 -> 12-10 703.5 (-9.7%) -> 12-11 705.29 (+0.25%, QQQ +1.26%, XLE -4.8% on House vote to end Iran war, oil -5%). 12-14 pre SPY +0.15%. Capitulation days closing at low: 11-05 -4.3%, 11-20 -3.64% (next day +4.71%), 12-10 -2.93% (12-11 only +0.25%). AI-funding fears (Nscale pause, NVDA 10-Q weakness; NVDA 127.5 near 52w low), Fed hike to 4.25%, CPI 3.7% y/y.
- 12-14: ORCL earnings after the close (97.18, -61% from 52w high): binary AI-funding sentiment event; I do not hold it. Life insurers bouncing 12-14 pre (+1-5%) after the private-credit/IAIS selloff.
- Book is 100% cash apart from KODK short: cash beats SPY on down days, lags on rebounds. Only trade at p>=0.55 with real size. Beta alone is not alpha: need a stock-specific reason.

EXAMINED 12-14: BMY (milvexian stroke Ph3 fail, pre -7.5%; news gap-down, chase; p~0.5), PFG (8-K says not material, DOL open investigation, AH +5%/pre +3.7% already bouncing, scale unknown; p~0.5), ORKA/LEGN (+15%/+12% pre on data, chase), FIZZ (-11% on EPS miss from aluminum/tariff costs; drift candidate but down-news rows have bounced; passed), RH (-22.6%, PTs cut to 65-90, price 64.5: no edge), GME (-17.6% on 600M-share ATM; meme squeeze risk), CF/XOM/OXY/MOS/NTR (peace-deal sector move), BA (-3.7% pre on 777X delay risk; thin), JOUT (-27.8% small cap earnings), MMYT/SHOP/MGRT/ARL/OPI (up rows, no clear short edge), RMT/RVT (ex-distribution).
PASSED 12-11: PFG, life insurers (sector news), VKTX (AbbVie rumour), CORT (PDUFA chase), VNDA (Bausch bid), GME, PL, RH, HBAN, IMXI, KSPI.
PASSED 12-10: ORA, NTRS, BRC, ARXS, ADBE, CIEN, BIRK/OXM/MEI/DAKT, CRWV/NBIS/IREN.
PASSED earlier: COGT, BKV, TOL/THO, OLLI, MMSI, CRTO, FIVE, ELRY, BHF, NVDA short, TSLA, EPRX, ATRC, DOCU/S, EW, QNT/IONQ/RGTI/QBTS, DXCM, BIIB, BAH/SAIC, FFIV, NTSK, RKT, HRL/VSXY/PHR/BLBD/AI, CBSH, PCVX, CNR, CAH, GRFS, PRGS, INN, MRVL, RBRK, MBIN, UTHR, LVS, RLI, CPRT, VICR, SMMT, ZS, BOX, SA, SNEX, UNH, OTLY, NTNX.

OPEN IDEAS
- Liquidity-rebound basket after a capitulation day: 11-20 +4.7% next day, 11-05 +0.3%, 12-10 +0.25%. Needs close at low AND pre-market >+1%.
- Offering-supply gap reversals (ARDT-like): SECONDARY blocks with 15%+ gap-downs and no company news, buy after day 1, exit at the pre-offering close.
- Attention-spike fades on tiny-revenue narrative pops (KODK). Cyber-narrative stocks (microfilm, etc.) may keep popping while PFG outage runs.
- PFG: full-restoration notice + stock <92 -> reversal long; client defections -> short.
- BMY: if it holds 55 and bounces, large-cap-pharma overreaction long; AF Ph3 readout Q1 2027.
- ORA: revisit if it holds 80 and reclaims 84.3. COGT: only if it stabilises at 26-28. ABVX short-seller reversal. VNDA/Bausch: raised bid or walk-away.
