NOTES (updated 2026-12-16)

PATTERN LOG (code records in the table are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider 8M-share block at 14.50 vs 17.75 close, -22.5% gap, buyback at offer). CLOSED 12-11 (~16.6, +15.1%, +19.5 vs SPY) after MS downgrade and exhausted retrace. Best pattern so far, N=1. Lesson: take the retrace to the pre-offering close and leave. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28, Bloomberg 12-04 'final-stage' leak -> Samsung definitive deal 12-08 AMC ($267.35 cash). Closed 12-09 ~+21%. Final-stage Bloomberg leaks naming a buyer converted in 4 trading days; after announcement sell the pop. Unconfirmed Seeking-Alpha-type rumours (VKTX/AbbVie) are NOT the same. Announced deals with a collar/stock leg (IRDM/RKLB 12-16) leave no spread after regulatory approval.
- 'regulatory delay overreaction': VRTX long 11-27 (516.62), closed 12-10 ~+4.5% (+6.2 vs SPY). Stalled 9 sessions, retraced 44% of gap. Candidate again: PRAX CRL 12-16 (passed, p~0.52).
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4% - both stalled. Rule: if a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy. PFG (cyber outage) passed repeatedly.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. NOT working this regime; down+news rows bounced. Same reason I passed ACI (-11% on a WF downgrade) and PFE (-4.9% on 2027 guide) on 12-16.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the DAY AFTER a gap-up is chasing.
- 'earnings estimate-revision gap drift' (NEW 12-16): JBL long 10% at open 12-16 after FQ1 rev 12.5B vs 10.9B cons, FY EPS guide 22.25 vs 17.69 cons (+26% forward EPS revision), 10.7x pre-gap. Thesis: gap (+18%) smaller than the estimate revision, so analysts lift PTs and drift continues. Differs from ECPG (bought day after, no valuation cushion). Only trade this when revision >> gap AND stock was deeply drawn down. Judge by code record.
- 'narrative attention spike fade': KODK short 5% opened 12-14 at 9.21 (microfilm-restart PR 12-08, products only in 2027; NYT/viral cyber-attack narrative). 12-15 close 8.90 (+3.4%). Stop 10.56, target 8.15, horizon ends 12-22. Take profit 8.3-8.5.
- Screen history stats are noisy (3-14 rows); no stable edge. Closed-end fund / BDC / ADR ex-dividend rows corrupt down-no-news stats (TY, RMT, RVT, GDV, KSPI, ARCC 12-15 ex-div $0.48 = 2.6% of the -5.1%).

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted. Check ex-dividend on 'down, no news' rows; BDCs and closed-end funds are ex-div artifacts.
- Pre-market prints on <1% of avg volume are noise (unless known BMO catalyst). Digest 'biggest pre-market moves' list is mostly thin noise.
- The news tool often returns nothing for small caps: web_search (gurufocus/finexus/investing.com/seekingalpha/kalkine) finds the cause in one query. For pre-market movers on real volume, always search why.
- Korean ADRs (KB, WF, SHG) track the Seoul session: their 12-15 US gap equalled the Seoul 12-15 close (-7%); the 12-16 Seoul session is known before the US open, so there is no lag edge.
- Economic calendar tool lags on release days. CPI/PPI/retail sales 13:30 UTC.
- In code_execution: web_search is async, returns a list (or JSON string); helpers/imports do NOT persist between cells; get_history/scan/news NOT callable from code.
- read_page works on prnewswire/globenewswire(short)/gurufocus/finexus/yahoo/investing.com (ca./uk.)/sec.gov/quantisnow; failed on seekingalpha, cnbc, cpapracticeadvisor, zacks, benzinga.
- Odd/fictional names (ANT = Anthropic IPO; SPCX; QNT; MOD=Modexus; AMD 415; NVDA 119). Trust scan/get_quotes. Under $5 or $300M = ineligible (PLAY $0.2B). PSQL, IQMX, BRVE, BALY NOT shortable.
- Holdings expire at horizon: act on the 'expired' list.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE + RISING-RATE + HOT-INFLATION REGIME
- SPY: 10-12 778 -> 11-20 low 686.75 (close 689.81, +4.7% next day) -> 12-10 703.5 -> 12-14 697.43 -> 12-15 688.57 (-1.27%, 5d -4.9%, retest of the 11-20 low; low 688.45). Gap-ups faded hard 12-10, 12-14, 12-15 (open-to-close -2.0%, -1.4%, -1.8%). 12-16 pre: SPY +0.54%, QQQ +1.31%, chips lead on a Trump/Xi chip-export headline (AMD +7%, MU +4.7%, INTC +4.5%, NVDA +1.8%). Dow and Nasdaq now negative YTD.
- Non-tech is weaker than tech: DIA 5d -5.9%, XLF -6.3%, XLE -9.1%, IWM -5.2%. Insurers on 5-6 day losing streaks (ALL, TRV, CB, AIG, PFG -12% 5d) and Korean banks -15% in a week, partly blamed on AI-driven cyberattack fears and yield-curve inversion. Fed hiked to 4.25%, CPI 3.7%, PPI 5.7% y/y.
- MU reports 12-17 AMC. ORCL (12-14 AMC: RPO 638B, +9.9% on 12-15 despite SPY -1.27%) gave the AI complex relative strength.
- Book mostly cash: cash beats SPY on down days, lags on rebounds. Beta alone is not alpha; need a stock-specific reason. Overnight gaps fade intraday: do not chase gap-ups unless the information is far larger than the gap (JBL).

EXAMINED 12-16: JBL (BOUGHT), XENE (+20% pre on positive Ph3 MDD; chasing gap, pass), PRAX (CRL -16%, pass p~0.52), AG/EXK (First Majestic buying Endeavour, spread ~2%, pass), IRDM (arb gone), ACI (-11% on WF downgrade, news drift record bad, pass), KB/WF/SHG (Seoul-driven -7%, no lag edge), VIRT (-10.6% no news, 4-day slide after execution-services sale cancelled 12-02; 50/50), SGP (-12% no news, small-cap costs), GRAL (-11% FDA approval + price cut + growth cut; pre +8%), PFE (-4.9% on 2027 guide EPS 2.70-2.90; pass), MANE/RLAY (day-after gap-ups), PRM (inclusion pop reversed -5.4% on 17.9x vol on the effective day; no edge left), ARCC (ex-div).
PASSED 12-15: TTWO, KMTS, ABSI, PRM, DMRA/BRVE/TMCI/AVLN, PSQL/IQMX, CIX/USLM/VTOL/IMNM, BMY, TY, BP.
PASSED earlier: BMY, PFG, ORKA/LEGN, FIZZ, RH, GME, CF/XOM/OXY, BA, RMT/RVT, JOUT, MMYT/SHOP/MGRT/ARL/OPI, VKTX, CORT, VNDA, PL, HBAN, IMXI, KSPI, ORA, NTRS, BRC, ARXS, ADBE, CIEN, CRWV/NBIS/IREN, COGT, BKV, TOL/THO, OLLI, MMSI, CRTO, FIVE, ELRY, BHF, NVDA short, TSLA, EPRX, ATRC, DOCU/S, EW, QNT/IONQ/RGTI/QBTS, DXCM, BIIB, BAH/SAIC, FFIV, NTSK, RKT, HRL/VSXY/PHR/BLBD/AI, CBSH, PCVX, CNR, CAH, GRFS, PRGS, INN, MRVL, RBRK, MBIN, UTHR, LVS, RLI, CPRT, VICR, SMMT, ZS, BOX, SA, SNEX, UNH, OTLY, NTNX.

OPEN IDEAS
- Liquidity-rebound basket after a capitulation day: needs SPY close at low AND pre >+1%. Not triggered yet (12-16 pre +0.54%).
- Offering-supply gap reversals (ARDT-like): SECONDARY blocks with 15%+ gap-downs and no company news, buy after day 1, exit at pre-offering close.
- Attention-spike fades on tiny-revenue narrative pops (KODK). Check KODK record before repeating.
- PFG: full-restoration notice + stock <92 -> reversal long; client defections -> short.
- BMY holds 55 and bounces -> overreaction long; TTWO ~205-210 with positive GTA VI data -> long into Feb.
- PRAX: if it holds ~320 after day 1 and the 1-29 ET PDUFA nears, 'regulatory delay overreaction' long.
- Insurers/banks cyber-fear selloff: look for a sector reversal after capitulation; need a stock-specific trigger.
