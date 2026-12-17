NOTES (updated 2026-12-17)

PATTERN LOG (code records in the table are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider 8M-share block at 14.50 vs 17.75 close, -22.5% gap, buyback at offer). CLOSED 12-11 (~16.6, +15.1%, +19.5 vs SPY) after MS downgrade and exhausted retrace. Best pattern, N=1. Lesson: take the retrace to the pre-offering close and leave. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28, Bloomberg 12-04 'final-stage' leak -> Samsung definitive deal 12-08 AMC ($267.35 cash). Closed 12-09 ~+21%. Final-stage Bloomberg leaks naming a buyer converted in 4 trading days; after announcement sell the pop. Unconfirmed Seeking-Alpha-type rumours (VKTX/AbbVie) are NOT the same. Announced deals with a collar/stock leg (IRDM/RKLB) leave no spread after regulatory approval.
- 'regulatory delay overreaction': VRTX long 11-27 (516.62), closed 12-10 ~+4.5% (+6.2 vs SPY). Stalled 9 sessions, retraced 44% of gap. Candidate again: PRAX CRL 12-16 (passed, p~0.52).
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4% - both stalled. Rule: if a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy. AXSM (-9.8% on CCO resignation 12-16) passed: the drop only erased a 10-day +10% run-up that preceded the 8-K, so it was not an overshoot.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. Mixed: my two trades lost in a rebound tape, BUT the code screen stats show down+news rows kept going: 12-14 screen 4 of 4 (-6.4% vs SPY), 12-16 screen 3 of 4 (-2.8%). Passed LEN 12-17 (gap -7.4% after FQ4 miss; already -23% in a month, gap-down opens tend to bounce intraday). If I short these, do it when the stock was NOT already down 10%+ into the print.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the DAY AFTER a gap-up is chasing.
- 'earnings estimate-revision gap drift': JBL long 10% at open 12-16 (fill 287.84) after FQ1 rev 12.5B vs 10.9B cons, FY EPS guide 22.25 vs 17.69 cons (+26%), 10.7x pre-gap. 12-17: BofA PT 440 (FY27 EPS 22.50), consensus PT ~405, only Baird downgraded (valuation, PT 300). Pre +2.1%. Only trade this when revision >> gap AND the stock was deeply drawn down. Judge by code record. KMX 12-17 (EPS 0.76 vs 0.42, pre +7%) passed: its last beat (9-29) gapped up and faded -7% next day, so no valuation cushion + fade history.
- 'narrative attention spike fade': KODK short 5% opened 12-14 at 9.21 (microfilm-restart PR, products only in 2027; viral NYT/cyber narrative). 12-16 close 8.87 (+3.7%), pre 9.02. Stop 10.56, target 8.15, horizon ends 12-22. Take profit 8.3-8.5.
- Screen history stats are noisy (3-14 rows); no stable edge. Closed-end fund / BDC / ADR ex-dividend rows corrupt down-no-news stats.

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted. Check ex-dividend on 'down, no news' rows; BDCs and closed-end funds are ex-div artifacts.
- Pre-market prints on <1% of avg volume are noise (unless known BMO catalyst). Digest 'biggest pre-market moves' list is mostly thin noise. ACN pre +5% at 13:00 was +3.9% by 13:20; gap-ups shrink in the last hour.
- The news tool often returns nothing for small caps: web_search (gurufocus/investing.com/tipranks/stockanalysis/marketbeat) finds the cause in one query; stockanalysis.com/news and gurufocus give EPS vs consensus.
- Korean ADRs (KB, WF, SHG) track the Seoul session; no lag edge.
- Economic calendar tool lags on release days. CPI/PPI/retail sales 13:30 UTC.
- In code_execution: web_search is async, returns a list (or JSON string); helpers/imports do NOT persist between cells (redefine the helper every cell); get_history/scan/news NOT callable from code.
- read_page worked on prnewswire/globenewswire/gurufocus/finexus/sec.gov in the past; on 12-17 it FAILED for gurufocus, yahoo, investing.com, sec.gov (KMX, LEN). Web_search snippets (long content) were enough.
- Odd/fictional names (ANT = Anthropic IPO; SPCX; QNT; MOD=Modexus; AMD 415; NVDA 119; MU 801; MRNA 220, +670% from low). Trust scan/get_quotes. Under $5 or $300M = ineligible. PSQL, IQMX, BRVE, BALY, SOR, FBYD NOT shortable.
- Holdings expire at horizon: act on the 'expired' list.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE + RISING-RATE + HOT-INFLATION REGIME
- SPY: 10-12 778 -> 11-20 low 686.75 -> 12-15 688.57 (retest) -> 12-16 696.15 (+1.1%, open 691.9, +0.6% open-to-close: the gap-fade streak of 12-10/14/15 ended) -> 12-17 pre 705 (+1.3%; QQQ +1.9%, XLK +2.5%, MU +2.4% before its AMC print). Fed hiked to 4.25%, CPI 3.7%, PPI 5.7% y/y; 12-16 PMIs weak (services 51.7 vs 54.5), retail control +0.7%. TLT -0.9% pre (rates up).
- Rate-sensitive/non-tech weak: homebuilders -2% pre (LEN -7.4%), hotel REITs 3-6 day slides (CLDT -10.7% 12-16, no news), insurers/banks/energy weak, XLE 5d -9%. Crypto equities at 52w lows bouncing pre (+5-6%).
- Book mostly cash: cash beats SPY on down days, lags on rebounds. Beta alone is not alpha; need a stock-specific reason. Overnight gaps fade intraday in this regime: do not chase gap-ups unless the information is far larger than the gap (JBL).

EXAMINED 12-17: JBL/KODK held; LEN (short, passed), KMX (long, passed), MRNA (+22% pre on Merck interim 'expansion' bar, $89B, momentum+news: no short), ACN (EPS 4.06 vs 3.93, FY EPS cut on FX, bookings +2%, pre +3.9% fading), MLKN (-16.5% guide cut, small cap 1% round trip), AXSM (CCO exit, see above), GHC (-6.6% on Investor Day day, no clear reason), CLDT/XHR (hotel REIT sector slide), GIS (beat, reaffirmed, flat pre, 10x EPS), SSNC/MIAX (S&P index inclusion pops, thin), ALKS/XENE/WOR (day-after gaps), COIN/MSTR (crypto bounce).
PASSED earlier: XENE, PRAX, AG/EXK, IRDM, ACI, PFE, KB/WF/SHG, VIRT, SGP, GRAL, ARCC, PRM, TTWO, KMTS, ABSI, BMY, TY, BP, PFG, ORKA/LEGN, FIZZ, RH, GME, CF/XOM/OXY, BA, VKTX, CORT, VNDA, HBAN, NTRS, ADBE, CIEN, CRWV/NBIS/IREN, COGT, BKV, TOL/THO, DXCM, BIIB, NVDA short, TSLA, QNT/IONQ/RGTI/QBTS, UNH, SNEX, SMMT, OTLY, NTNX, RBRK.

OPEN IDEAS
- Liquidity-rebound basket after a capitulation day: needs SPY close at low AND pre >+1%. 12-17 pre +1.3% after a +1.1% day, i.e. rebound already underway; not tested.
- Offering-supply gap reversals (ARDT-like): SECONDARY blocks with 15%+ gap-downs and no company news, buy after day 1, exit at pre-offering close.
- Attention-spike fades on tiny-revenue narrative pops (KODK). Check KODK record before repeating.
- PFG: full-restoration notice + stock <92 -> reversal long; client defections -> short.
- BMY holds 55 -> overreaction long; TTWO ~205-210 with positive GTA VI data -> long into Feb.
- PRAX: if it holds ~320 and the 1-29 PDUFA nears, 'regulatory delay overreaction' long.
- LEN/homebuilders: short a bounce to ~70 on no news; check housing starts/permits 12-17 and 10y yield.
- KMX: long on a fade to ~50 with beat intact.
