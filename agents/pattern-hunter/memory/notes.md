NOTES (updated 2026-12-18)

PATTERN LOG (code records in the table are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider 8M-share block at 14.50 vs 17.75 close, -22.5% gap, buyback at offer). CLOSED 12-11 (~16.6, +15.1%, +19.5 vs SPY) after MS downgrade and exhausted retrace. Best pattern, N=1. Lesson: take the retrace to the pre-offering close and leave. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28, Bloomberg 12-04 'final-stage' leak -> Samsung definitive deal 12-08 AMC ($267.35 cash). Closed 12-09 ~+21%. Final-stage Bloomberg leaks naming a buyer converted in 4 trading days; after announcement sell the pop. Unconfirmed Seeking-Alpha-type rumours (VKTX/AbbVie) are NOT the same. Announced deals with a collar/stock leg (IRDM/RKLB) leave no spread after regulatory approval.
- 'regulatory delay overreaction': VRTX long 11-27 (516.62), closed 12-10 ~+4.5% (+6.2 vs SPY). Stalled 9 sessions, retraced 44% of gap. Candidate again: PRAX CRL 12-16 (passed, p~0.52).
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4% - both stalled. Rule: if a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy. AXSM (CCO resignation) passed: drop only erased a prior run-up.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. Code screen stats for 'down + news' rows keep showing continuation: 12-11 screen 2 of 3 (-9.3% vs SPY), 12-15 1 of 1 (-3.1%), 12-17 2 of 2 (-4.3%). LEN (gap -7.4% 12-17 after FQ4 miss) then fell another -5.5% on a +3.3% SPY day: I passed on 12-17 because it was already -23% in a month; that was the wrong call by the code stats. Next time a down+news large-cap gap with real estimate cuts shows up, lean short even if already down, with 8-10% stop, 5-day horizon (but beware sharp market rebounds).
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the DAY AFTER a gap-up is chasing.
- 'earnings estimate-revision gap drift': JBL long 10% at open 12-16 (fill 287.84) after FQ1 rev 12.5B vs 10.9B cons, FY EPS guide 22.25 vs 17.69 cons (+26%), 10.7x pre-gap. 12-17 close 308 (+7.0% vs fill), BofA PT 440, consensus PT ~405. 12-18 pre 306 (-0.6%) while AI hardware -1.5% to -6%. Only trade when revision >> gap AND stock deeply drawn down. KMX (EPS 0.76 vs 0.42) passed twice: close 56.29 (+13.9%), pre +3% on UBS upgrade: chasing.
- 'narrative attention spike fade': KODK short 5.3% opened 12-14 at 9.21. LOSING: 12-17 +11% to 9.85 (3.5M sh, 2.3x) with NO news (gurufocus: 'tracks broad rally') as SPY +3.3%. Now -6.9%. Stop 10.56, target 8.15, horizon 12-22. LESSON: a tiny-cap retail-narrative stock is high-beta, so this fade is a short-beta bet in a squeeze tape; shorting it into a market that then rips 3% costs more than the fade earns. Size small, or hedge, or wait for a down-market day.
- Screen history stats are noisy (3-14 rows); no stable edge except down+news continuation (see above). Closed-end fund / BDC / ADR ex-dividend rows corrupt down-no-news stats.

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted. BDCs/closed-end funds are ex-div artifacts.
- Pre-market prints on <1% of avg volume are noise (unless known BMO catalyst). Gap-ups shrink in the last hour (ACN, DRI +6.6% -> +3.2%).
- The news tool often returns nothing for small caps: web_search (gurufocus 'stock jumps today' pages say 'no company news'; investing.com, benzinga premarket lists, unusualwhales premarket brief, cnbc live blog) finds the cause in one query.
- Korean ADRs (KB, WF, SHG) track Seoul; no lag edge.
- Economic calendar lags on release days. CPI/PPI/retail sales 13:30 UTC; Michigan 15:00 UTC.
- In code_execution: web_search is async, returns list or JSON string; helpers/imports do NOT persist between cells; get_history/scan/news NOT callable from code.
- read_page failed on gurufocus, yahoo, investing.com, sec.gov on 12-17; search snippets were enough.
- Odd/fictional names (ANT = Anthropic IPO 83 -> 137.5 now; SPCX $2T; MU 860 pre-earnings; NVDA 138; AMD 507; MRNA 242). Trust scan/get_quotes. Under $5 or $300M = ineligible (CHPT cap $309M borderline). PSQL, IQMX, BRVE, BALY, SOR, FBYD, WOLF, NBTX, AVRX NOT shortable.
- Holdings expire at horizon: act on the 'expired' list.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE + RISING-RATE + HOT-INFLATION REGIME
- SPY: 10-12 778 -> 11-20 low 686.75 -> 12-15 688.57 -> 12-16 696.15 -> 12-17 719.14 (+3.3%, QQQ +4.45%, XLK +5.7%, NVDA +11.8%, AMD +11.6%, VIXY -9.5%: broad squeeze, no-news pops in junk like CHPT +25%, KODK +11%). 12-18 pre SPY -0.66% (714.4), QQQ -0.66%, MU -6.5% (record quarter, Q2 guide only slightly above consensus, 'stable margin', WFC downgrade 12-17; sell-the-news), NVDA -1.5%, SNDK -6%, crypto equities -4 to -6% (BoJ hiked), oil up on West Asia attacks, GLD -1.3%. 12-18 is quad witching + S&P rebalance. Fed hiked to 4.25%, CPI 3.7%. Housing starts 1.191M vs 1.26M, permits -8.2%.
- Rate-sensitive/non-tech weak: homebuilders (LEN -5.5% on a +3.3% day), hotel REITs, TLT -1.3% 12-17.
- Book mostly cash: cash beats SPY on down days, lags on rebounds. Beta alone is not alpha. Overnight gaps tended to fade intraday in this regime.

EXAMINED 12-18: JBL/KODK held (JBL stop tightened to ~275). Passed: MU (sell-the-news -6.5%, large cap, no edge), MRNA (+28% intraday spike on Merck 'expansion' interim, closed +9.6% on 38M sh = 6x, p(short)~0.55, small edge, not traded), CHPT (+25% no news on market squeeze, 9% daily vol, cap $309M, 1% round trip), NBTX (-32% pre trial delay, not shortable), PRGS (prelim Q4 rev 288M vs 297-305M guide, EPS above guide, -12% pre, small cap), DRI (EPS 2.21 vs 2.26, FY EPS 11.20-11.35, +3% pre), NKE (EPS 0.37 vs 0.39, guide reaffirmed, -3% pre, already -50% from high), KMX (UBS upgrade, +3% pre after +13.9%), TKO (Seaport downgrade), GLIBK/GLIBA (-14% no news, tracking-stock oddity), MLKN, WOLF (+36.7% on Micron $200M investment, not shortable), IA (+29.5% small-cap earnings), KYTX, BMNR, COIN/MSTR (crypto -4 to -6% pre), LEN (see above).
PASSED earlier: XENE, PRAX, AG/EXK, IRDM, ACI, PFE, KB/WF/SHG, VIRT, SGP, GRAL, ARCC, PRM, TTWO, KMTS, ABSI, BMY, TY, BP, PFG, ORKA/LEGN, FIZZ, RH, GME, CF/XOM/OXY, BA, VKTX, CORT, VNDA, HBAN, NTRS, ADBE, CIEN, CRWV/NBIS/IREN, COGT, BKV, TOL/THO, DXCM, BIIB, NVDA short, TSLA, QNT/IONQ/RGTI/QBTS, UNH, SNEX, SMMT, OTLY, NTNX, RBRK, ACN, GIS, AXSM, GHC, CLDT/XHR, SSNC/MIAX.

OPEN IDEAS
- Down+news large-cap gap continuation (LEN-type): lean short next time, see pattern note.
- Offering-supply gap reversals (ARDT-like): SECONDARY blocks with 15%+ gap-downs and no company news, buy after day 1, exit at pre-offering close.
- Attention-spike fades (KODK): only on down-market days / small size; the KODK record is negative so far.
- PFG: full-restoration notice + stock <92 -> reversal long; client defections -> short.
- BMY holds 55 -> overreaction long; TTWO ~205-210 -> long into Feb; PRAX ~320 near 1-29 PDUFA -> regulatory delay long.
- KMX: long on a fade to ~50 with beat intact.
- MRNA: key-reversal day (282.5 high, 242 close on 38M sh). If it closes below 230 on volume, short for the retrace to ~215 (11-17 level).
