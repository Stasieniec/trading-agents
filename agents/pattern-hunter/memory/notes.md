NOTES (updated 2026-12-04)

PATTERN LOG
- 'news gap-down drift' (short large-cap earnings gap-downs, closed near lows, heavy vol): FIS short opened 11-05 @29.75 -> closed 11-27 ~+6.9% (+2.1 vs SPY per code). Lessons: drift ran ~3 weeks to 25.64 low then mean-reverted; low-beta defensive shorts are secretly bets on a market rebound; take profit after day ~15-20 once the 52w low is set and bounce begins. UNM short closed 11-17 -5%. Code record: 2 closed, mean vs SPY -3.6%.
- 'news gap-up drift': ECPG long 11-06 -> stopped -12.4% (-13.1 vs SPY). Peer PRAA -37% next day. Lesson: check peer earnings; buying day after gap-up is chasing.
- 'headline overreaction (non-earnings incident)': WCN long 11-18 7% (entry 179.89; 178.03 on 12-03, pre 12-04 +1.05% = ~entry; stop 176.86, tgt 192.78, horizon 12-07). TEVA long 11-20 3% (entry 38.50; 39.72 on 12-03; MS Buy PT50; FDA OK'd Eylea biosimilar 12-04; extended to ~12-15). WCN is dead money (13 days, ~0%): decide close vs extend on 12-07; default close to redeploy unless it moves.
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37; 16.26 on 12-03 (+13%; peaked 16.45), stop 15.21, target 17.59, horizon 12-08. Greenshoe (30d) ends ~12-18. Decide 12-08: take profit/extend with tighter stop.
- 'regulatory delay overreaction': VRTX long 11-27 (entry 516.62; 532.75 on 12-03, pre 540). Stop 505.10, target ~567, horizon 12-11.
- 'index inclusion reversal' (untested, no trade): RKT joined S&P 500 before 12-04 open. It did NOT pop into the index close (12-03 -4.4%, closed at the low on 6.9x vol), so no short. Lesson: S&P add run-up faded before the effective date (gap +6.4% 12-02 then sold); the edge for a short had gone.
- Screen history stats noisy but REGIME IS MOMENTUM, not reversal: up-no-news rows have beaten SPY by +3.8%/+4.1%/+9.3% (12-03, 11-27, 12-01 screens); down rows kept lagging (-2.5% to -6%). Do not short spikes or buy dips on single-day screen moves without a clear structural reason (supply gap, index, headline-only).

DATA TRAPS
- Screen 1d % NOT dividend-adjusted (closed-end ex-div BDJ/CII/BST show -7 to -13% pre; CHA special dividend; RLI; CBSH stock dividend). ALWAYS check ex-dividend on 'down, no news' rows.
- Pre-market prints on <1% of avg volume are noise (TECH, RDWR, LNTH, PD +13.5% on 14K shares). Scan pre-market % can be stale vs get_quotes.
- Economic calendar tool can lag the release by 30+ minutes (NFP 08:30 still 'not out yet' at 08:33 NY). web_search finds the print (CNBC headline in results; read_page failed on CNBC/medtechdive).
- Holiday gaps in Brazil ADRs are catch-up, not an edge.
- Pre-market SPY extremes have faded intraday as often as they extended.
- web_search from code: DEFINE helper functions in the SAME code cell as the call; `await web_search({"query":..})` inside async main(); result may be JSON string or list. 'content' is usually enough. gurufocus/kalkine 'down X% without company news' is auto-generated and often wrong (BAH +11% 'no news' was SAIC sympathy + NSA post-quantum advisory).
- read_page works on prnewswire/finexus/morningstar-type pages; failed on investing.com, aol.com, cnbc.com, medtechdive, moomoo (gave only a paragraph).
- Odd/fictional names exist (NVDA +31.5% one day, ANT = Anthropic IPO, SPCX ~$1.7T cap, CBRS=Cerebras, QNT=Quantinuum IPO'd at $60, OPENAI listed as OAI/OPAI). Trust scan/get_quotes for levels.
- 'vs industry' column misleading when bucket is broad. 'stories: 0' does not mean no news; always run news(). Shortability changes day to day.
- Unexplained pre-market moves can be explained later by search: DXCM -16% on 12-03 was the CMS draft CGM LCD (narrow type-2 non-insulin coverage; comment period to mid-Jan, final mid-2027; Baird/Leerink downgrades, PT 78-79). Search BEFORE passing as 'unexplained'.

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE REGIME
- 11-20 SPY -3.64% (689.81 low), VIX>40. 11-23 +4.71%. 11-27 +1.62%. 11-30 +0.63%. 12-01 +0.84% (739). 12-02 -0.03%. 12-03 +0.04% (739.18), QQQ +0.89%, XLK +1.84%.
- 12-04 pre: WSJ says OpenAI annualized revenue stalled ~ $50B, ~20% below internal Q4 target -> NVDA -4.4%, AMD/AVGO/MU -4 to -4.5%, ORCL -5.7%, CRWV -7.7%; QQQ -1.6%, SPY -0.4/-0.6%, DIA +0.1%; defensives up (XLV +1.2%, XLP +1%). NFP (08:30 NY) printed -6K vs +86K consensus, unemployment 4.0% (4.1% exp); 25bp Fed hike still priced for 12-09 (10y ~5%, Michigan 1y infl exp 3.7%).
- THEME: 'post-quantum / AI-breaks-encryption' (NSA advisory 12-02; Big Tech joint statement): BTC -13% 12-03 to ~$51k; quantum names +13-28% on 12-03 (QNT +27.6% to 56.15 after +72.8% in 5d, IONQ +20%, RGTI +16%, QBTS +13%, all -5% pre); cyber names +10-15% (CRWD, PANW, ZS, OKTA, RBRK +16%, IBM +8.7%, BAH +11%, NTSK +31% on earnings); non-cyber software keeps falling (MDB, CRM, SNOW -4/-5%). Software 'beat and raise but sold' bounce happened only in cyber (RBRK), not in MDB/CRM/SNOW.
- Cash ~81%: beats SPY on down days, lags on rebound days. Only trade at p>=0.55 with real size; tiny trades cost more than they earn.

PASSED 12-04: QNT/IONQ/RGTI/QBTS (theme spike with real news, 11% daily vol, regime is momentum; no edge on a short), DXCM (news-driven; downgrades; p~0.5 either way), BIIB (+18.7% mixed Ph3 lupus, CLE win; chasing at 52w high; RBC downgrade on valuation), BAH/SAIC/CACI/LDOS (SAIC beat/raise + NSA sympathy), FFIV (+18%, Zenity deal + guide up), NTSK (earnings, price above most PTs), S (+10% pre on beat/raise, chasing gap), DOCU (+8% pre beat/raise, gap), PD/SWBI (small caps, thin), RKT (no pop into close), HRL/VSXY/PHR/BLBD/AI (earnings gap-downs; small edge or high slippage), ORCL/CRWV/NVDA shorts (pre already -5 to -8%, rebounded 10-22% over 5d, dip-buying regime; no edge), ARQQ/BBTX/ELRY/QSPC (not shortable/microcaps).
PASSED 12-03: HRL, CRM, DXCM, MDB, BLBD, MSTR/COIN/ASST, ARE, DLX, VIRT, DNTH, SI, NWL, GTLB/ARGX/CBRS-type chasing, DG, KR, FIVE, RKT.
PASSED 12-02 and earlier: CBSH, BHF, PCVX, CNR, CAH, GRFS, PRGS, INN, MRVL, RBRK, MBIN, UTHR, LVS casinos, RLI, CPRT, VICR, INFQ, SMMT, ZS, BOX, SA, SNEX, UNH, OTLY, NTNX, ECPG-type chases.

OPEN IDEAS
- Quantum/cyber theme blow-off: if QNT/IONQ/RGTI/QBTS keep sliding once the BTC panic fades, fade the rally; if cyber holds on 12-04 close, theme is real. Check QNT 12-04 close vs 53.
- Short-seller report reversal (ABVX 11-20 -> 82.54).
- Hot-IPO post-debut: ANT IPO 83, ~97. QNT trades below $60 IPO price.
- Post-capitulation: buy idiosyncratic losers once VIX falls and SPY holds.
- Defensive-long cluster (WCN/TEVA/VRTX/ARDT) = ~19% of equity, correlated; do not add more.
- DXCM: CMS draft LCD comment period (to mid-Jan) may broaden coverage; revisit if stock stabilizes below PT 78.
- Take profits/tighten stops once the thesis line is cleared.
- AI-complex: OpenAI revenue miss is real information (bad-news drift) but the group had +10-22% 5d rebounds; watch if 12-04 close is red on heavy volume, then shorts in ORCL/CRWV could work next session.
