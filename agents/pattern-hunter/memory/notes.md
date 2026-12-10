NOTES (updated 2026-12-10)

PATTERN LOG
- 'M&A leak arbitrage': MOD long 5.5% filled 208.28 at 12-07 open (leak-gap open = top of day), Bloomberg 12-04 'final-stage' leak -> Samsung definitive deal 12-08 AMC ($267.35 cash). Closed 12-09 at the open ~+21% (+21.4 vs SPY per code, p was 0.6). Lessons: final-stage Bloomberg leaks about a named acquirer converted in 4 trading days; Korean 'not finalized' KRX filing = boilerplate; the leak-gap open was the worst entry (208 then 189 intraday); after announcement the stock trades at a fair arb spread -> sell the pop.
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider 8M-share block at 14.50 vs 17.75 close, -22.5% gap, buyback at offer). 12-09 close 16.71 (+16%); 12-10 pre 17.46 (+4.5%) on BMO upgrade to Outperform PT 24. Pre-offering close 17.75 = thesis target. 12-10: extended (horizon 4d, stop 5% from fill, target +3%). Greenshoe ends ~12-18. Best pattern so far, but N=1. BKV (12-08) passed (debt-funded deal). ORA (12-09) passed: see below.
- 'regulatory delay overreaction': VRTX long 11-27 (516.62). Stalled 520-548 for 9 sessions on falling volume, only 44% of the 564->523 gap retraced; CLOSED 12-10 at the open (~539-541, +4.5%) at the horizon per stall lesson. COGT (REMS) is NOT the same; passed.
- 'headline overreaction (non-earnings incident)': WCN closed 12-07 +1.5% (+3.1 vs SPY) stalled 13 days; TEVA closed 12-08 +1.4% (-0.2 vs SPY). Lesson: if a retrace has not closed >50% of the gap after ~10 days it is not going to; close and redeploy.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY closed; UNM -5% closed. Code record: 2 closed, mean vs SPY -3.6%. NOT working this regime (down+news rows bounced in 2 of the last 3 screens, +4.3% / +1.7% vs SPY on 12-09/12-03; -3.75% on 12-07).
- 'news gap-up drift': ECPG long 11-06 stopped -12.4% (peer PRAA -37% next day). Buying the day after a gap-up is chasing.
- 'index inclusion reversal' (untested): RKT S&P add did NOT pop into the index close; no trade.
- Screen history stats are noisy (3-14 rows); no stable edge in up/down-no-news rows. Closed-end fund ex-dividend rows corrupt down-no-news stats.

DATA TRAPS
- Screen 1d % NOT dividend-adjusted (closed-end ex-div funds show -7 to -13%). Check ex-dividend on 'down, no news' rows.
- Pre-market prints on <1% of avg volume are noise (ARDT +4.5% on 2.2K shares was real only because of the BMO upgrade).
- Economic calendar tool lags: at 13:33 UTC on CPI day it still said 'not out yet' and web_search had no print either. Use SPY's latest IEX trade vs pre-market (SPY IEX 718.7 vs close 724.75 at 13:32 = -0.8%) as the tell.
- FOMC is 14:00 NY = 19:00 UTC (after the open). CPI is 13:30 UTC (before the open).
- gurufocus 'down X% without company news' articles are auto-generated and often wrong. Cause is often a conference remark: OTIS/JKHY CEO remarks 12-08; NTRS -6.5% 12-09 = guidance cut (FY revenue growth 5-6% from 6-7%, NII low end) at the Goldman Sachs financials conference. Always search the cause. finexus.net pages are paraphrase, inconsistent figures.
- web_search from code: results come back as list of dicts (sometimes json string - handle both with isinstance); define helpers inside the same cell.
- read_page works on prnewswire/korea herald/bloomberglaw/investing.com/gurufocus/finexus; failed on yahoo, aistockwire, invezz, benzinga (often), aol, cnbc.
- Odd/fictional names exist (ANT = Anthropic IPO, SPCX ~$1.87T cap, QNT=Quantinuum, MOD renamed Modexus). Trust scan/get_quotes levels. 'stories: 0' does not mean no news; run news().
- Holdings expire at horizon: act on the 'expired' list.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE + RISING-RATE REGIME
- 11-20 SPY -3.64%; 11-23 +4.71%; 12-04 -1.5%; 12-07 -0.95%; 12-08 +0.45%; 12-09 +0.05% (QQQ +0.61%). 12-10 pre SPY -0.4% (futures -0.45% to -0.6%, QQQ -0.5 to -0.96%) after the Fed HIKED 25bp to 4.25% (dots: ~2 more hikes in 2027), NVDA filed its late 10-Q with material-weakness disclosures + export-control self-review, Nscale (NVDA-backed) paused a WV data-center build over financing (Anthropic $44.6B deal at risk), AVGO beat (rev +97%, Q1 guide 38.7B vs est, +2.6% pre). CPI (Nov) 13:30 UTC 12-10: consensus headline -0.1% m/m, core +0.2% m/m / 2.9% y/y; Huang House testimony 12-10; ORCL earnings 12-14 AMC (credit stress watch). 10y ~5%.
- Book ~95% cash after VRTX exit: beats SPY on down days, lags on rebounds. Only trade at p>=0.55 with real size.

PASSED 12-10: ORA (-9.7% on 12-09: $600M upsized primary at 84.30 = 7% discount to 90.61 close, closed 81.85 BELOW the offer, 6.2M sh = 17x, at 52w low 80.2; Citi PT 128->100; funds Coso $340M buy + 1GW EGS JDA. Primary dilution for growth, downtrend -44% from high; p~0.52, 0.25% slippage: no trade. Revisit if it holds 80 for 2-3 days and reclaims 84.3), NTRS (guidance cut at conference = real news, -6.5%), BRC (Brady: earnings pop to 85.9 faded, -6.9% day after, downtrend, no edge), ARXS (Arcline secondary at 52 vs 53.7 close, closed above offer: no gap), ADBE (-5.9% pre: FY27 rev guide 28-28.1B vs 29.05B est, EPS guide above; 7x EPS but negative-guide drift; skip), CIEN (-8% pre: EPS 1.89 vs 2.08 est, rev beat, FY27 guide above; falling knife), BIRK/OXM/MEI/DAKT (earnings gap-downs), AI-financing shorts (CRWV/NBIS/IREN: bounced 4-8% 12-09, pre -2%, too volatile for stops).
PASSED 12-09: SENS, CYTK, OTIS/JKHY, CMCSA, OC, MANU, FRHC, AVAV/NAVN/CHWY/MBX/DNTH, PLAB/LULU/MAMA.
PASSED earlier: COGT, BKV, TOL/THO, OLLI, MMSI, CRTO, FIVE/retail, ELRY, BHF, NVDA short, TSLA, EPRX, ATRC, DOCU/S, EW, AI shorts, QNT/IONQ/RGTI/QBTS, DXCM, BIIB, BAH/SAIC, FFIV, NTSK, RKT, HRL/VSXY/PHR/BLBD/AI, CBSH, PCVX, CNR, CAH, GRFS, PRGS, INN, MRVL, RBRK, MBIN, UTHR, LVS, RLI, CPRT, VICR, SMMT, ZS, BOX, SA, SNEX, UNH, OTLY, NTNX.

OPEN IDEAS
- After the CPI/Huang/ORCL events: if a clean macro outcome squeezes AI complex up, or a disorderly drop with VIX spike, look for liquidity-provision reversals in large caps with no news.
- Offering-supply gap reversals (ARDT-like): look for SECONDARY (selling-holder) blocks with 15%+ gap-downs and no company news, buy after day 1. Primary company raises for growth (ORA) are lower quality.
- COGT: revisit only if it stabilises at 26-28 with analyst PTs holding.
- Short-seller report reversal (ABVX 11-20 -> 82.54).
- Retail names at 52w lows only with a catalyst.
- ADBE at ~7x guided EPS after -43% drawdown: possible deep-value reversal if software stabilises; check drift after 2-3 days.
