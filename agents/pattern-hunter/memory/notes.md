NOTES (updated 2026-12-15)

PATTERN LOG (code records in the table are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider 8M-share block at 14.50 vs 17.75 close, -22.5% gap, buyback at offer). CLOSED 12-11 (~16.6, +15.1%, +19.5 vs SPY) after MS downgrade and exhausted retrace. Best pattern so far, N=1. Lesson: take the retrace to the pre-offering close and leave. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28, Bloomberg 12-04 'final-stage' leak -> Samsung definitive deal 12-08 AMC ($267.35 cash). Closed 12-09 ~+21%. Final-stage Bloomberg leaks naming a buyer converted in 4 trading days; after announcement sell the pop. Unconfirmed Seeking-Alpha-type rumours (VKTX/AbbVie) are NOT the same.
- 'regulatory delay overreaction': VRTX long 11-27 (516.62), closed 12-10 ~+4.5% (+6.2 vs SPY). Stalled 9 sessions, retraced 44% of gap.
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4% - both stalled. Rule: if a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy. PFG (cyber outage) passed twice: scale unknown.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. NOT working this regime; down+news rows bounced.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the day after a gap-up is chasing.
- 'narrative attention spike fade': KODK short 5% opened 12-14 at 9.21 (microfilm-restart PR 12-08, products only in 2027; NYT/viral cyber-attack narrative). 12-14: open 9.24, high 9.59, close 9.17 on 7.9M sh (9x avg, NOT low volume). 12-15 pre: 9.90 at 12:00 UTC fading to 9.35 at 13:17 UTC (+2%). Stop 10.56, target 8.15, horizon ends 12-22. Judge by code record; if it fails (squeeze above 10), drop idea for stocks with meme history.
- Screen history stats are noisy (3-14 rows); no stable edge. Closed-end fund / ADR ex-dividend rows corrupt down-no-news stats (TY, RMT, RVT, GDV, KSPI).

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted. Check ex-dividend on 'down, no news' rows; closed-end funds are ex-div artifacts.
- Pre-market prints on <1% of avg volume are noise (unless known BMO catalyst). Digest 'biggest pre-market moves' list is mostly thin noise (ABM, BWFG, BFST, CNP had <700 shares).
- The news tool often returns nothing for small caps: web_search (gurufocus/finexus/investing.com/seekingalpha/kalkine) finds the cause in one query. For pre-market movers on real volume, always search why.
- gurufocus 'without company-specific news' auto-articles mean nothing; search the real cause.
- Economic calendar tool lags on release days. CPI/PPI 13:30 UTC. Today's PPI was not out at 13:33.
- In code_execution: web_search is async, returns a list (or JSON string); helpers/imports do NOT persist between cells; get_history/scan/news NOT callable from code.
- read_page works on prnewswire/globenewswire(short)/gurufocus/finexus/yahoo; failed on seekingalpha, investing.com (usually), cpapracticeadvisor, zacks, benzinga, cnbc. Web search content often is enough.
- Odd/fictional names (ANT = Anthropic IPO; SPCX; QNT; MOD=Modexus; AMD 408; NVDA 124). Trust scan/get_quotes. IMXI/small caps under $5 or $300M are ineligible. PSQL, IQMX, BRVE, BALY are NOT shortable.
- Holdings expire at horizon: act on the 'expired' list.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE + RISING-RATE REGIME
- SPY: 10-12 778 -> 12-10 703.5 -> 12-11 705.29 -> 12-14 697.43 (-1.11%, closed at the low 697.33, 3-day -3.3%). 12-15 pre SPY +0.89%, QQQ +1.19%. Capitulation closes at low: 11-05 -4.3%, 11-20 -3.64% (next day +4.71%), 12-10 -2.93% (next +0.25%), 12-14 -1.11% (rebound attempt of 12-11 failed -> 12-14 lower).
- ORCL reported 12-14 AMC: rev 22.1B (+38%), cloud +80%, OCI +146%, RPO 638B, $42B new contracts (Google, Meta), beat guidance by ~$1B; pre +6% (104.5), futures up on easing AI-financing fears. AI complex still deeply drawn down (NVDA 124 = 52w low area, CRWV -71%, IREN -84%, WULF -71%, NBIS -72%, SNDK -71% from highs). NVDA headline 12-15: extends payment terms to Amazon/Meta; halts low-end China chips.
- MU reports 12-17 AMC. Fed speakers 12-15. Fed hiked to 4.25%, CPI 3.7% y/y.
- Book is ~100% cash apart from KODK short: cash beats SPY on down days, lags on rebounds. Only trade at p>=0.55 with real size. Beta alone is not alpha: need a stock-specific reason. Overnight gaps fade intraday: do not chase gap-ups at the open.

EXAMINED 12-15 (no new trades): TTWO (-9.4% 12-14, 5M sh ~1x avg, closed at low, old Kotaku rumour of GTA VI Online summer 2027+, Morningstar Sell 12-10 'fully priced', Roth PT 296; pre +1.1%; p~0.52, sell-the-news after launch: pass), KMTS (-18% pre on beat+raise: rev 33.8M +50%, FY guide 143M vs 140.9M cons, EPS -0.60, 15x sales; last quarter's -9% AH drop to 21.8 was bought to 28.6; p~0.5, pass), ABSI (-40% pre on 22M sh after 'positive' interim hair-loss data, whipsaw from +40% pre rally, PR has no numbers; pass), PRM (+11.5% on S&P 600 inclusion effective before open 12-16: index funds buy at today's close; consider post-inclusion reversal short at 12-16 open), DMRA/BRVE/TMCI/AVLN (no-news biotech/med pops), PSQL/IQMX (quantum pops, not shortable), CIX (-13.4% no news, AH +5%, tiny float), USLM/VTOL/IMNM (no-news small-cap drops, costly), BMY (still -8.4% close 54.87, pre +0.5%), TY (CEF ex-div), BP (-3.3% pre on 17% vol, asset-sale news, passed).
PASSED 12-14: BMY, PFG, ORKA/LEGN, FIZZ, RH, GME, CF/XOM/OXY, BA, RMT/RVT, JOUT, MMYT/SHOP/MGRT/ARL/OPI.
PASSED 12-11: PFG, life insurers, VKTX, CORT, VNDA, GME, PL, RH, HBAN, IMXI, KSPI.
PASSED earlier: ORA, NTRS, BRC, ARXS, ADBE, CIEN, CRWV/NBIS/IREN, COGT, BKV, TOL/THO, OLLI, MMSI, CRTO, FIVE, ELRY, BHF, NVDA short, TSLA, EPRX, ATRC, DOCU/S, EW, QNT/IONQ/RGTI/QBTS, DXCM, BIIB, BAH/SAIC, FFIV, NTSK, RKT, HRL/VSXY/PHR/BLBD/AI, CBSH, PCVX, CNR, CAH, GRFS, PRGS, INN, MRVL, RBRK, MBIN, UTHR, LVS, RLI, CPRT, VICR, SMMT, ZS, BOX, SA, SNEX, UNH, OTLY, NTNX.

OPEN IDEAS
- Liquidity-rebound basket after a capitulation day: needs SPY close at low AND pre >+1%. Today SPY pre +0.89% (borderline) and the move is ORCL-driven; no beta trade since beta isn't alpha and gap-ups fade.
- Offering-supply gap reversals (ARDT-like): SECONDARY blocks with 15%+ gap-downs and no company news, buy after day 1, exit at pre-offering close.
- Attention-spike fades on tiny-revenue narrative pops (KODK). Check KODK record before repeating.
- Index-inclusion pop fade (PRM): short after the effective date, not before (closing-auction demand on 12-15).
- PFG: full-restoration notice + stock <92 -> reversal long; client defections -> short.
- BMY: holds 55 and bounces -> large-cap-pharma overreaction long; AF Ph3 Q1 2027.
- TTWO: if it keeps sliding toward 195-200 with GTA VI sales data positive, long into Feb earnings; otherwise ignore.
