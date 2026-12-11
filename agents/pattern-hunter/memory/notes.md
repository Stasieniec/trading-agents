NOTES (updated 2026-12-11)

PATTERN LOG (code records in the table are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider 8M-share block at 14.50 vs 17.75 close, -22.5% gap, buyback at offer). Peak ~17.46 pre 12-10 (BMO upgrade); CLOSED 12-11 at the open (~16.6, +16-18%) after Morgan Stanley downgraded to Underweight PT 14.50 and the retrace to 17.75 was exhausted. Best pattern so far, N=1. Lesson: take the retrace to the pre-offering close and leave; do not hold for 'more'. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28, Bloomberg 12-04 'final-stage' leak -> Samsung definitive deal 12-08 AMC ($267.35 cash). Closed 12-09 ~+21% (p 0.6). Lessons: final-stage Bloomberg leaks naming a buyer converted in 4 trading days; the leak-gap open was the worst entry; after the announcement the stock trades at an arb spread, so sell the pop. Unconfirmed Seeking-Alpha-type rumours (VKTX/AbbVie 12-09/10, +30% in 2 days) are NOT the same thing.
- 'regulatory delay overreaction': VRTX long 11-27 (516.62), closed 12-10 ~+4.5% (+6.2 vs SPY). Stalled 9 sessions, retraced 44% of the gap. COGT (REMS) is different. CORT (+20% pre 12-11 on a PDUFA extension to 3-17-27) is a chase, passed.
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4% - both stalled. Rule: if a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. NOT working this regime; down+news rows bounced in recent screens.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the day after a gap-up is chasing.
- Screen history stats are noisy (3-14 rows); no stable edge. Closed-end fund / ADR ex-dividend rows corrupt down-no-news stats (KSPI 12-10 was ex-div $2.25).

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted. Check ex-dividend on 'down, no news' rows.
- Pre-market prints on <1% of avg volume are noise (unless a known BMO catalyst, e.g. ARDT upgrade).
- Economic calendar tool lags on release days; use SPY IEX trade vs pre-market. FOMC is 19:00 UTC; CPI is 13:30 UTC.
- gurufocus 'down X% without company news' auto-articles are often wrong about cause; finexus.net pages are paraphrase with wrong figures (still gave the right themes for PRU). Always search the cause.
- In code_execution: web_search is async, results may be a list or JSON string; helper functions and imports do NOT persist between cells (redefine every time); get_history/scan/news are NOT callable from code, call them directly.
- read_page works on prnewswire/korea herald/bloomberglaw/investing.com/gurufocus/finexus/yahoo (worked 12-11 for finance.yahoo premarket movers); failed on zacks, aistockwire, invezz, benzinga, aol, cnbc.
- Odd/fictional names (ANT = Anthropic IPO; SPCX; QNT; MOD=Modexus). Trust scan/get_quotes. 'stories: 0' does not mean no news; run news(). IMXI/small caps under $5 or $300M are ineligible even if scan shows them: check search_symbols.
- Holdings expire at horizon: act on the 'expired' list.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE + RISING-RATE REGIME
- SPY: 10-12 778 -> 12-10 703.5 (-9.7%). Capitulation days that closed at the low: 11-05 -4.3% (next day +0.3%, then +2.4%), 11-20 -3.64% (689.81, next day +4.71%), 12-10 -2.93% (703.50, closed at the day low 702.75 after a -1.4% gap; VIXY +14%, GLD -4.1%, XLK -4.15%, every sector down). AI-funding fears (Nscale pause, NVDA 10-Q weaknesses, NVDA at 125.6 = 52w low) + Fed hike to 4.25% with ~2 more in 2027 + CPI in line (3.7% y/y, core 2.9%). 12-11 pre: SPY +0.15%, QQQ +0.4%, NVDA +0.4%, oil -5% (WTI ~77) on a House vote to end the Iran war, shutdown deadline at midnight 12-11, Waller/Cook speak 14:00 UTC, ORCL earnings 12-14 AMC.
- 12-10 everything closed within 0-8% of its day range (low): a one-way liquidation. Large-cap moves: MET -7.6%, PRU -7.3%, EQH -8.2%, LNC -7.6%, CAT -7.8%, NEM -6.2%, AMD -6.9%, SNDK -8.6%. Life insurers fell 2.6x the market on private-credit/IAIS ($2.2T exposure) + Apollo CEO 'insurer collapse' warning: sector-wide news, so reversal research says avoid; passed.
- Book ~100% cash after the ARDT exit: beats SPY on down days, lags on rebounds. Only trade at p>=0.55 with real size. Beta alone is not alpha: need a stock-specific reason.

PASSED 12-11 (examined): PFG (cyber incident locking 401k access, -8.7% sector + -6.7% pre = news, scale unknown), EQH/MET/PRU/LNC/CNO (life-insurer sector selloff, news = sector), VKTX (AbbVie rumour spike, 6.6% daily vol), CORT (+20% pre PDUFA extension = chase), VNDA (Bausch $7 unsolicited bid rejected + poison pill; closed 5.62, pre +4.5%; ~fair, binary), GME (-14% pre: files for up to 600M-share ATM; news gap-down), PL (-16.7% AH guide below), RH (-13.5% guide cut), HBAN (cyber breach, 9-day streak), IMXI (ineligible), KSPI (ex-dividend), RUSHA/WEST/PZZA (no clear catalyst; WEST/PZZA downtrends after Q3 misses), energy (oil -5% already priced pre-market), gold miners (macro liquidation bounce p~0.5), AI complex (NVDA etc., beta bet).
PASSED 12-10: ORA, NTRS, BRC, ARXS, ADBE, CIEN, BIRK/OXM/MEI/DAKT, CRWV/NBIS/IREN.
PASSED earlier: COGT, BKV, TOL/THO, OLLI, MMSI, CRTO, FIVE, ELRY, BHF, NVDA short, TSLA, EPRX, ATRC, DOCU/S, EW, QNT/IONQ/RGTI/QBTS, DXCM, BIIB, BAH/SAIC, FFIV, NTSK, RKT, HRL/VSXY/PHR/BLBD/AI, CBSH, PCVX, CNR, CAH, GRFS, PRGS, INN, MRVL, RBRK, MBIN, UTHR, LVS, RLI, CPRT, VICR, SMMT, ZS, BOX, SA, SNEX, UNH, OTLY, NTNX.

OPEN IDEAS
- Liquidity-rebound basket after a capitulation day (close at low, VIX spike): in this regime 11-20 -> +4.7% next day, but 11-05 only +0.3% and 12-10's pre-market bounce is only +0.15%. Test with a SMALL position next time if SPY closes at its low again AND pre-market is already >+1% (confirming the bounce); otherwise cash.
- Offering-supply gap reversals (ARDT-like): SECONDARY (selling-holder) blocks with 15%+ gap-downs and no company news, buy after day 1, exit at the pre-offering close.
- ORA: revisit if it holds 80 and reclaims 84.3. COGT: only if it stabilises at 26-28. ABVX short-seller reversal. ADBE ~7x EPS deep-value check after 2-3 days.
- PFG: if a company statement/8-K shows contained cyber incident, a reversal long may work (-15% in 2 days on an operational incident for a $20B insurer).
- VNDA/Bausch: watch for a raised bid or a bidder walk-away.
