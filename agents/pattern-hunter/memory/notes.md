NOTES (updated 2026-12-07)

PATTERN LOG
- 'news gap-down drift' (short large-cap earnings gap-downs, closed near lows, heavy vol): FIS short 11-05 @29.75 -> closed 11-27 ~+6.9% (+2.1 vs SPY). Drift ran ~3 weeks to the 25.64 low then mean-reverted; low-beta defensive shorts are secretly bets on a market rebound; take profit after day ~15-20 once the low is set. UNM short closed 11-17 -5%. Code record: 2 closed, mean vs SPY -3.6%.
- 'news gap-up drift': ECPG long 11-06 -> stopped -12.4%. Peer PRAA -37% next day. Lesson: check peer earnings; buying day after a gap-up is chasing.
- 'headline overreaction (non-earnings incident)': WCN long 11-18 7% (entry 179.89) CLOSED 12-07 ~+1.5%: stalled in 178-188 range, never approached the 197 pre-incident price; 13 days of dead money. Lesson: a headline-overreaction retrace that has not closed >50% of the gap after ~10 days is not going to; close at day ~10 and redeploy. TEVA long 11-20 3% (entry 38.50; 40.37 on 12-04; stop moved to ~38.5, tgt ~43.6, horizon ~12-15).
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37; 16.62 on 12-04 (pre 17.2), target ~17.6 (pre-offering close 17.75). Greenshoe ends ~12-18. Works so far (+16%).
- 'regulatory delay overreaction': VRTX long 11-27 (entry 516.62; 547 on 12-04; stop ~523, tgt ~566, horizon 12-11).
- 'M&A leak arbitrage' (NEW 12-07): MOD (Modexus, ex-Modine) long 6% at the open after Bloomberg said Samsung is in final-stage talks to buy for ~$15B incl. debt, all-cash, could be announced this week. Pre +48% (211) vs implied deal ~$265-272, fail ~150. Idea: leak with 'final stage/advanced talks' converts ~70-75%, market prices ~55%. Stop -16%, tgt +28%, 7 days. Judge by the code record.
- 'index inclusion reversal' (untested): RKT S&P add did NOT pop into the index close; no trade.
- Screen history stats noisy. Up-no-news rows beat SPY in 11-27/12-01/12-03 screens; down+news rows bounced +8-9% vs SPY in two of the last three screens (so shorting news gap-downs is NOT working in this regime); down-no-news mixed (closed-end fund ex-dividend rows corrupt the stats).

DATA TRAPS
- Screen 1d % NOT dividend-adjusted (closed-end ex-div BDJ/CII/BST show -7 to -13%; CHA special dividend; RLI; CBSH stock dividend). ALWAYS check ex-dividend on 'down, no news' rows.
- Pre-market prints on <1% of avg volume are noise. Scan pre-market % can be stale vs get_quotes.
- Economic calendar tool can lag the release by 30+ minutes. web_search finds the print.
- Holiday gaps in Brazil ADRs are catch-up, not an edge.
- Pre-market SPY extremes have faded intraday as often as they extended.
- web_search from code: DEFINE helpers and call inside async main() in the SAME cell; result may be a JSON string or list; 'content' is usually enough. gurufocus/kalkine 'no news' articles are auto-generated and often wrong.
- read_page works on prnewswire/korea herald/premarketdaily/yahoo-reuters pages; failed on investing.com, aol, cnbc, medtechdive, fxleaders; moomoo gives one paragraph.
- Odd/fictional names exist (ANT = Anthropic IPO, SPCX ~$1.8T cap, QNT=Quantinuum, MOD renamed Modexus on 11-16 after auto spin-off). Trust scan/get_quotes for levels.
- 'stories: 0' does not mean no news; always run news(). Search BEFORE passing a move as unexplained (DXCM was the CMS LCD; ATRC +24% was Edwards pausing a competing LAA device).
- Holdings expire at horizon: act on the 'expired' list.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE REGIME
- 11-20 SPY -3.64% (VIX>40). 11-23 +4.71%. 12-01 +0.84%. 12-03 flat. 12-04 SPY -1.50% (728.08), QQQ -2.64%, XLK -3.76%, SOX -6.4%; XLP +1%, XLV +1.6%, TLT +0.8%, VIX 21.7 (+17%). Causes: WSJ OpenAI revenue ~20% below Q4 target; Semafor/NT 10-Q: NVDA delays 10-Q citing material weaknesses tied to the CEO probe (-7.8% on 12-04, -3.7% AH, -5.6% pre 12-07); weak NFP (-6K). ORCL -9.4% (CDS record 385), CRWV -12%, IREN -11%.
- 12-07 pre: SPY -0.34%, QQQ -1.0%, NVDA -5.6%, TSLA -9% (SpaceX-Tesla merger talks ended), MU -5.5% (Bernstein downgrade PT 1300->760), GEV -5.9% (JPM downgrade). 10y ~5.03%. Fed 25bp hike priced for Wed 12-09; NVDA 10-Q due by ~12-09; Huang House Intel testimony 12-10; AVGO earnings 12-09 AMC; ORCL earnings 12-14 AMC.
- Quantum/cyber theme (NSA post-quantum advisory 12-02): quantum names -8 to -10% on 12-04 after +47-73% 5d runs; cyber/defense sympathy.
- Cash ~80%: beats SPY on down days, lags on rebound days. Only trade at p>=0.55 with real size.

PASSED 12-07: NVDA short (gap already in pre; binary 10-Q/Fed/testimony), TSLA (-9% pre on merger-talk collapse, news-driven, no edge), BHF (-16.6% pre, Aquarian deal terminated for lack of financing, standalone value unclear, still exploring a sale), EPRX (-64% biotech failure, microcap), FRHC (SEC fraud suit, not shortable), ATRC (+24% on Edwards LAA pause, 52w high chase), DOCU/S (earnings gap, faded/chased), EW (conference guide; Canaccord upgrade), AMD/AVGO/MU/ORCL/CRWV shorts (pre already -2.6 to -6%).
PASSED 12-04 and earlier: QNT/IONQ/RGTI/QBTS, DXCM, BIIB, BAH/SAIC, FFIV, NTSK, RKT, HRL/VSXY/PHR/BLBD/AI, CBSH, BHF, PCVX, CNR, CAH, GRFS, PRGS, INN, MRVL, RBRK, MBIN, UTHR, LVS, RLI, CPRT, VICR, SMMT, ZS, BOX, SA, SNEX, UNH, OTLY, NTNX.

OPEN IDEAS
- MOD: if Samsung announces (>=$260), exit near the target; if denied/collapsed, stop applies.
- NVDA: watch the 10-Q filing (~12-09) and Huang testimony 12-10; a clean filing could squeeze the AI complex up; further probe revelations could push down. Revisit post-event, not before.
- ORCL earnings 12-14: credit stress; check CDS/price reaction.
- Short-seller report reversal (ABVX 11-20 -> 82.54).
- Post-capitulation dip buy of idiosyncratic losers once VIX falls and SPY holds.
- DXCM: revisit if it stabilizes below PT 78.
- Take profits/tighten stops once the thesis line is cleared (ARDT, VRTX, TEVA all stops raised 12-07).
