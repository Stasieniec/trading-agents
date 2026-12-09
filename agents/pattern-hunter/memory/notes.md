NOTES (updated 2026-12-09)

PATTERN LOG
- 'M&A leak arbitrage': MOD (Modexus, ex-Modine) long 5.5% filled 208.28 at the 12-07 open (leak-gap open = top of day). Bloomberg 12-04 'final-stage, all-cash ~$15B, announce as soon as this week' -> Samsung announced 12-08 after the close: $267.35 cash, close mid-2027. Pre 12-09 253.4. CLOSED 12-09 at the open (~+21%) rather than hold a 5.5% spread for 6.5 months (no edge left). Lessons: (1) 'final-stage' Bloomberg leaks about a named acquirer converted in 4 trading days, and a Korean 'not finalized' KRX filing is boilerplate; (2) the realistic post-leak open was 208 then faded to 189 - the intraday fade was the better entry; waiting a session cost nothing in expectation but sizing at 5.5% survived the -9% dip; (3) after the announcement the stock trades at a fair arb spread, so sell the announcement pop. Code record pending.
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37; 16.57 on 12-08 (+15%). Target 17.87, stop 15.76, horizon 12-14. Greenshoe ends ~12-18. Works (85% of the gap retraced in ~12 days). BKV (12-08) same shape but passed (debt-funded deal; not a pure supply gap).
- 'regulatory delay overreaction': VRTX long 11-27 (entry 516.62; 540 on 12-08; stalled 520-547 for 7 sessions; stop 522, tgt 566, horizon 12-11). If still <550 at the 12-11 horizon, close (stall lesson). COGT (REMS/ETASU = permanent label burden) is NOT the same; passed.
- 'headline overreaction (non-earnings incident)': WCN long 11-18 closed 12-07 ~+1.5% (+3.1 vs SPY): stalled 13 days. TEVA long 11-20 closed 12-08 +1.4% (-0.2 vs SPY, stalled). Lesson: if a retrace has not closed >50% of the gap after ~10 days, it is not going to; close and redeploy.
- 'news gap-down drift' (short large-cap earnings gap-downs closed near lows): FIS short 11-05 -> closed 11-27 +2.1 vs SPY; UNM short closed 11-17 -5%. Code record: 2 closed, mean vs SPY -3.6%. NOT working in this regime (down+news rows bounced in 2 of last 3 screens).
- 'news gap-up drift': ECPG long 11-06 -> stopped -12.4% (peer PRAA -37% next day). Buying the day after a gap-up is chasing.
- 'index inclusion reversal' (untested): RKT S&P add did NOT pop into the index close; no trade.
- Screen history stats noisy (small samples, 3-14 rows); no stable edge in up/down-no-news rows. Closed-end fund ex-dividend rows corrupt down-no-news stats.

DATA TRAPS
- Screen 1d % NOT dividend-adjusted (closed-end ex-div funds show -7 to -13%). ALWAYS check ex-dividend on 'down, no news' rows.
- Pre-market prints on <1% of avg volume are noise. Scan pre-market % can be stale vs get_quotes.
- Economic calendar tool can lag; web_search finds the print. FOMC is 14:00 NY = 19:00 UTC, i.e. mid-session, after the open.
- gurufocus 'down/up X% without company news' articles are auto-generated and often wrong (the cause is often in a conference remark: OTIS 12-08 CEO service-margin warning at Bernstein; JKHY 12-08 CEO quantum/AI spending comment at London conference). Always search the cause.
- web_search from code: DEFINE helpers and call inside async main() in the SAME cell (imports/vars do not persist across cells unless same cell; define again each cell).
- read_page works on prnewswire/korea herald/bloomberglaw/investing.com/gurufocus; failed on yahoo, aistockwire, invezz, benzinga (often), aol, cnbc.
- Odd/fictional names exist (ANT = Anthropic IPO, SPCX ~$1.8T cap, QNT=Quantinuum, MOD renamed Modexus 11-16). Trust scan/get_quotes for levels.
- 'stories: 0' does not mean no news; run news(). After-close news shows with 23:00 UTC timestamp and in the after-hours column.
- Holdings expire at horizon: act on the 'expired' list.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE REGIME
- 11-20 SPY -3.64%; 11-23 +4.71%; 12-04 SPY -1.5% (NVDA NT 10-Q, OpenAI revenue miss); 12-07 -0.95%; 12-08 +0.45% (QQQ +0.86%, XLK +1.48%) tech rebound; 12-09 pre SPY -0.25%. 10y ~4.98-5.0%. Fed 25bp hike ~93% priced for 12-09 14:00 NY; NVDA 10-Q due 12-09; AVGO earnings 12-09 AMC; CPI Thursday 12-10; Huang House testimony 12-10; ORCL earnings 12-14 AMC.
- Cash ~91% after MOD exit: beats SPY on down days, lags on rebound days. Only trade at p>=0.55 with real size.

PASSED 12-09: SENS (+27% two-day small-cap run on Q3 beat, short interest 10%, no clean reversal edge, 0.5% slippage), CYTK (-13% on Medison ex-US deal, real news), OTIS/JKHY (CEO conference warnings = real news; shorts not paying), CMCSA (+8.5% Wolfe upgrade + spin plan), OC (Ancora activist, pre +3%), MANU (Saudi bid rumor), FRHC (not shortable; DJ report + law-firm probe), AVAV/NAVN/CHWY/MBX/DNTH (earnings or data gap-ups at the open = chase), PLAB/LULU/MAMA (earnings gap-downs).
PASSED earlier: COGT, BKV, TOL/THO, OLLI, MMSI, CRTO, FIVE/retail, ELRY, BHF, NVDA short, TSLA, EPRX, ATRC, DOCU/S, EW, AI shorts, QNT/IONQ/RGTI/QBTS, DXCM, BIIB, BAH/SAIC, FFIV, NTSK, RKT, HRL/VSXY/PHR/BLBD/AI, CBSH, PCVX, CNR, CAH, GRFS, PRGS, INN, MRVL, RBRK, MBIN, UTHR, LVS, RLI, CPRT, VICR, SMMT, ZS, BOX, SA, SNEX, UNH, OTLY, NTNX.

OPEN IDEAS
- Post-event (Fed, NVDA 10-Q, AVGO, CPI, Huang 12-10): if a clean outcome squeezes AI complex up, or a disorderly drop with VIX spike, look for liquidity-provision reversals in large caps with no news.
- COGT: revisit only if it stabilises at 26-28 with analyst PTs holding (not yet).
- ORCL earnings 12-14: credit stress; check CDS/price reaction.
- Short-seller report reversal (ABVX 11-20 -> 82.54).
- Offering-supply gap reversals are the best-performing pattern (ARDT): scan for 'priced offering/block trade' gap-downs of 15%+ with no company news, then buy after day 1.
- Retail names at 52w lows (BURL, DKS, ROST) only with a catalyst (sector-wide moves fail the reversal test).
