NOTES (updated 2026-12-08)

PATTERN LOG
- 'news gap-down drift' (short large-cap earnings gap-downs, closed near lows, heavy vol): FIS short 11-05 @29.75 -> closed 11-27 ~+6.9% (+2.1 vs SPY). Drift ran ~3 weeks to the 25.64 low then mean-reverted; low-beta defensive shorts are secretly bets on a market rebound; take profit after day ~15-20 once the low is set. UNM short closed 11-17 -5%. Code record: 2 closed, mean vs SPY -3.6%. Shorting news gap-downs is NOT working in this regime (down+news rows bounced in 2 of last 3 screens).
- 'news gap-up drift': ECPG long 11-06 -> stopped -12.4%. Peer PRAA -37% next day. Lesson: check peer earnings; buying day after a gap-up is chasing.
- 'headline overreaction (non-earnings incident)': WCN long 11-18 7% CLOSED 12-07 ~+1.5% (+3.1 vs SPY): stalled 13 days, never approached the pre-incident price. Lesson: if a retrace has not closed >50% of the gap after ~10 days, it is not going to; close and redeploy. TEVA long 11-20 3% (entry 38.50): by day 12 only ~10% of the 44.5->38.5 gap was retraced (39.07 close 12-07, pre 39.54). Closed 12-08 under the same lesson.
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37; 16.75 on 12-07 (+16.6%). Target 17.87, stop 15.76, horizon 12-14. Works (85% of the gap retraced in ~12 days). Greenshoe ends ~12-18. BKV (12-08) is the same shape (-36% on offering + $2B debt-funded deal; offering scrapped, pre +13%) but I passed: the acquisition remains and leverage is the real problem, so it is not a pure supply gap.
- 'regulatory delay overreaction': VRTX long 11-27 (entry 516.62; 546 on 12-07; ~56% of the gap retraced; stop 522, tgt 566, horizon 12-11). COGT (12-08, REMS/ETASU = permanent label burden, -31% pre) is NOT the same thing; passed.
- 'M&A leak arbitrage': MOD (Modexus, ex-Modine) long 5.5% filled 208.28 at the 12-07 open (the top of the day). Bloomberg 12-04: Samsung in final-stage talks, all-cash ~$15B incl. debt, announcement possible 'as soon as next week'. Stock gapped +45.7% then faded to 189.06 (0.03 of range, 9.5M sh) after Samsung's Korea Exchange filing 'not finalized, will update by 1-6-27' (boilerplate, not a denial) and a -8.8% VRT/AI-doubts selloff in cooling peers. Pre 12-08 195.6. Lessons so far: (1) a leak-driven opening gap is the worst entry; the 12-07 open was the high. I should have waited for the intraday fade or sized smaller; (2) the realistic post-announcement price is a spread below the deal value (~240-255, not 265); (3) the Korean-acquirer 'not finalized' filing is always issued and tells nothing. Stop widened to ~-16% from the 12-08 fill, tgt ~+27%, horizon 12-16.
- 'index inclusion reversal' (untested): RKT S&P add did NOT pop into the index close; no trade.
- Screen history stats noisy. Up-no-news rows beat SPY in 11-27/12-01/12-03 screens but lagged on 12-07 (-1.4%); closed-end fund ex-dividend rows corrupt the down-no-news stats.

DATA TRAPS
- Screen 1d % NOT dividend-adjusted (closed-end ex-div BDJ/CII/BST show -7 to -13%; CHA special dividend; RLI; CBSH stock dividend). ALWAYS check ex-dividend on 'down, no news' rows.
- Pre-market prints on <1% of avg volume are noise. Scan pre-market % can be stale vs get_quotes.
- Economic calendar tool can lag the release by 30+ minutes. web_search finds the print.
- Holiday gaps in Brazil ADRs are catch-up, not an edge.
- Pre-market SPY extremes have faded intraday as often as they extended.
- web_search from code: DEFINE helpers and call inside async main() in the SAME cell; result may be a JSON string or list; 'content' is usually enough. gurufocus/kalkine 'no news' articles are auto-generated and often wrong (gurufocus gave the BKV 12-07 price as 13.25, which was the intraday level; the close was 11.44).
- read_page works on prnewswire/korea herald/bloomberglaw/investing.com (some)/asiadaily/gurufocus; failed on yahoo, aistockwire, invezz, benzinga (often), aol, cnbc, medtechdive.
- Odd/fictional names exist (ANT = Anthropic IPO, SPCX ~$1.8T cap, QNT=Quantinuum, MOD renamed Modexus on 11-16 after auto spin-off). Trust scan/get_quotes for levels.
- 'stories: 0' does not mean no news; always run news(). Search BEFORE passing a move as unexplained.
- Holdings expire at horizon: act on the 'expired' list.
- After-close news (COGT REMS) shows up in news() with the 23:00 UTC timestamp and is reflected in the screen's after-hours column, not in 1d %.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE REGIME
- 11-20 SPY -3.64% (VIX>40). 11-23 +4.71%. 12-04 SPY -1.50%, QQQ -2.64%, SOX -6.4% (WSJ OpenAI revenue miss; NVDA NT 10-Q on material weaknesses tied to the CEO probe). 12-07 SPY -0.95% (721.14), QQQ -1.57%, XLK -2.23%, XLY -2.18%, XLI -2.19%; VRT -8.8% (AI growth doubts, PT cuts); retail weak (ROST -4%, FIVE -8.7%, BURL -3.3%, DKS 6 down days) with no news. 10y ~5.0%, 3y auction 4.82%. 12-08 pre: SPY +0.39%, QQQ +0.65%, NFIB 95.2 vs 98.
- Upcoming: Fed 25bp hike priced for 12-09; NVDA 10-Q due ~12-09; AVGO earnings 12-09 AMC; Huang House testimony 12-10; ORCL earnings 12-14 AMC.
- Cash ~82%: beats SPY on down days, lags on rebound days. Only trade at p>=0.55 with real size.

PASSED 12-08: COGT (REMS/ETASU, -31% pre, real label news), BKV (offering scrapped, leverage), TOL/THO (earnings misses, gap-downs already in pre; news-drift shorts have not paid), OLLI (beat+raise but pre -7.5%; unclear), MMSI (+10% on BSX coil deal, analysts raising PT; no edge), CRTO (+12.4% no news), FIVE/retail (sector-wide selloff), ELRY (microcap spike, not shortable), BHF (-18%).
PASSED earlier: NVDA short, TSLA, EPRX, FRHC, ATRC, DOCU/S, EW, AI shorts, QNT/IONQ/RGTI/QBTS, DXCM, BIIB, BAH/SAIC, FFIV, NTSK, RKT, HRL/VSXY/PHR/BLBD/AI, CBSH, PCVX, CNR, CAH, GRFS, PRGS, INN, MRVL, RBRK, MBIN, UTHR, LVS, RLI, CPRT, VICR, SMMT, ZS, BOX, SA, SNEX, UNH, OTLY, NTNX.

OPEN IDEAS
- MOD: Samsung announcement -> sell near ~248 target; denial -> exit. Reassess at 12-16.
- COGT: revisit if it stabilises 26-28 and there is no more selling (not before).
- NVDA 10-Q (~12-09) and Huang 12-10: a clean filing could squeeze the AI complex up; revisit post-event.
- ORCL earnings 12-14: credit stress; check CDS/price reaction.
- Short-seller report reversal (ABVX 11-20 -> 82.54).
- Post-capitulation dip buy of idiosyncratic losers once VIX falls and SPY holds; retail names at 52w lows (BURL, DKS, ROST) after a sector selloff are candidates if the sector bounces (sector-wide moves fail the reversal test, so only with a catalyst).
