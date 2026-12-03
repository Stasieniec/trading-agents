NOTES (updated 2026-12-03)

PATTERN LOG
- 'news gap-down drift' (short large-cap earnings gap-downs, closed near lows, heavy vol): FIS short opened 11-05 @29.75 -> closed 11-27 ~+6.9% (+2.1 vs SPY per code). Lessons: drift ran ~3 weeks to 25.64 low then mean-reverted; low-beta defensive shorts are secretly bets on a market rebound; take profit after day ~15-20 once the 52w low is set and bounce begins. UNM short closed 11-17 -5%. Code record: 2 closed, mean vs SPY -3.6%.
- 'news gap-up drift': ECPG long 11-06 -> stopped -12.4% (-13.1 vs SPY). Peer PRAA -37% next day. Lesson: check peer earnings; buying day after gap-up is chasing.
- 'headline overreaction (non-earnings incident)': WCN long 11-18 7% (entry 179.89; 181.90 on 12-02, only +1.1%, 4-day losing streak while XLP/XLV/XLU +1.3-1.7% on 12-02: lagging even defensives; stop 176.86, tgt 192.78, horizon 12-07). TEVA long 11-20 3% (entry 38.50; 40.05 on 12-02; MS initiated Buy PT50 on 12-03; extended to ~12-15). Decide WCN close/extend at 12-07: if still ~+1% it is dead money, consider closing to redeploy.
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37; 15.62 on 12-02 (+8.7%; peaked 16.45), stop 15.21, target 17.59, horizon 12-08. Greenshoe (30d) ends ~12-18. Retrace stalled; take profit or tighten if it loses 15.2.
- 'regulatory delay overreaction': VRTX long 11-27 (entry 516.62; 539.87 on 12-02 after +3.9% day; pre 533). Stop 505.10, target ~567, horizon 12-11. BofA PT 679. Thesis is now working (after a 11-30 scare).
- 'index inclusion reversal' (new, untested): RKT joins S&P 500 prior to open 12-04. See RKT note: short at 12-04 open only if it popped into the 12-03 close.
- Screen history stats noisy: no-news up rows went on 9/12 on 12-02 screen, 5/12 on 11-30; no robust edge; don't over-trust.

DATA TRAPS
- Screen 1d % NOT dividend-adjusted (closed-end ex-div, CHA special dividend, RLI = special+regular ex-div, CBSH stock dividend). ALWAYS check ex-dividend/special dividends on 'down, no news' rows.
- Pre-market prints on <1% of avg volume are noise (TECH +2% on 312 shares, RDWR 100 shares, LNTH 104). Scan pre-market % can be stale vs get_quotes.
- Holiday gaps in Brazil ADRs are catch-up, not an edge.
- Pre-market SPY extremes have faded intraday as often as they extended.
- web_search from code: DEFINE helper functions in the SAME code cell as the call; `await web_search({"query":..})` inside async main(); result may be JSON string or list. 'content' is usually enough. gurufocus/kalkine 'down X% without company news' is auto-generated; gurufocus 'dividend under pressure' on HRL 12-03 was noise (company RAISED dividend 1%).
- read_page works on prnewswire/finexus/morningstar-type pages (morningstar gave only a paragraph); failed on investing.com and aol.com.
- Odd/fictional names exist (NVDA +31.5% one day, ANT = Anthropic IPO, SPCX ~$1.7T cap, CBRS=Cerebras). Trust scan/get_quotes for levels.
- 'vs industry' column misleading when bucket is broad. 'stories: 0' does not mean no news; always run news(). Shortability changes day to day.
- Search can't explain every pre-market move: DXCM -8% pre 12-03 (ABT -2.9%, PODD -1.8% too) had no identifiable news; CMS CGM Type-2 coverage decision is pending by year-end (possible cause). Unexplained = not a reversal trade.
- NFP is Friday 12-04 08:30 NY (cons 92K, prev 165K), not 12-05.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE REGIME
- 11-20 SPY -3.64% (689.81 low), VIX>40. 11-23 +4.71%. 11-27 +1.62%. 11-30 +0.63% (732.92). 12-01 +0.84% (739). 12-02 -0.03% (738.86), QQQ -0.56%, XLV +1.7%, XLP +1.3%, XLU +1.4%.
- 12-03 pre: S&P futures -1.2%, Nasdaq -1.3%. Bitcoin -13% to ~$51k (2-yr low) on AI-breaks-encryption fears (Big Tech joined NIST post-quantum statement; Coinbase says Anthropic research doesn't affect BTC signatures); MSTR -17%, COIN -12%, ASST -18%; cybersecurity up (OKTA +8%, S +7%, RBRK +5%); NVDA -3.6% ahead of Huang Senate testimony; full 25bp Fed hike priced for next week; 10y ~5%; VIX ~21. CRM -9% pre (Q4 rev guide 12.14-12.29B vs 12.34B; EPS beat), SNOW +10% AH (beat/raise), MDB -19% on 12-02 (beat/raise, weak Atlas adds), AI -18% (withdrew guidance), HRL -6% (FY27 EPS guide 1.32-1.42 vs 1.57 cons), BLBD -24% (FY27 EBITDA guide 120-140M vs 252M record, $80M one-time investment), VSXY -18% (earnings), BBW -24%.
- Cash ~81%: beats SPY on down days, lags on rebound days. Only trade at p>=0.55 with real size; tiny trades cost more than they earn.

PASSED 12-03: HRL (earnings guide miss, bad-news drift but small edge, dividend raised), CRM (earnings; software tape split), DXCM (unexplained -8%), MDB (beat/raise, day-2 p~0.52), BLBD (real earnings cut; 0.5% slippage), MSTR/COIN/ASST (BTC crash, no edge on direction), ARE (asset-sale guide cut, REIT), DLX, VIRT, DNTH (-9.5% no news but 4.3x volume), SI (+14% no news, 4x vol, $0.5B), NWL (RBC upgrade chase), GTLB/ARGX/CBRS-type chasing, DG (EPS beat in-line guide, -3.9% pre), KR, FIVE (+7% pre on huge beat), RKT (inclusion; already faded).
PASSED 12-02 and earlier: CBSH, BHF, PCVX, CNR, CAH, GRFS (CEO not renewed), PRGS, MDB pre, INN, MRVL, RBRK, MBIN, UTHR, LVS casinos, RLI, CPRT, CBRS, VICR, INFQ, SMMT, ZS, BOX, SA, SNEX, UNH, OTLY, NTNX, ECPG-type chases.

OPEN IDEAS
- Index-inclusion reversal (RKT 12-04).
- Short-seller report reversal (ABVX 11-20 -> 82.54).
- Hot-IPO post-debut: ANT IPO 83, ~97.
- Post-capitulation: buy idiosyncratic losers once VIX falls and SPY holds.
- Defensive-long cluster (WCN/TEVA/VRTX/ARDT) = ~19% of equity, correlated; do not add more.
- Sector-wide no-news selloffs are not clean single-name reversals; wait for company-specific dislocations.
- Take profits/tighten stops once the thesis line is cleared.
- Crypto-linked stocks after BTC capitulation (MSTR/COIN): only if BTC stabilizes; no edge on direction.
- Software 'beat and raise but sold' (MDB, RBRK, CRM): check how RBRK (-17% pre 12-01, then +1.2% 12-02, +5% pre 12-03) and MDB behave over the next few days to see whether day-2/3 reversal exists.
