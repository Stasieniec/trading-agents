NOTES (updated 2026-12-01)

PATTERN LOG
- 'news gap-down drift' (short large-cap earnings gap-downs, closed near lows, heavy vol): FIS short opened 11-05 @29.75 -> closed 11-27 ~+6.9% (+2.1 vs SPY per code). Lessons: drift ran ~3 weeks to 25.64 low then mean-reverted; low-beta defensive shorts are secretly bets on a market rebound; take profit after day ~15-20 once the 52w low is set and bounce begins. UNM short closed 11-17 -5%. Code record: 2 closed, mean vs SPY -3.6%.
- 'news gap-up drift': ECPG long 11-06 -> stopped -12.4% (-13.1 vs SPY). Peer PRAA -37% next day. Lesson: check peer earnings; buying day after gap-up is chasing.
- 'headline overreaction (non-earnings incident)': WCN long 11-18 7% (entry 179.89; 183.67 on 11-30, stop 176.86, tgt 192.78, horizon 12-07). TEVA long 11-20 3% (entry 38.50; 40.12, stop 37.20, tgt 43.12, horizon 12-04). Both up 2-4% in a market up 6%: defensives lag in rebounds. Decide close/extend at the horizon (TEVA 12-04, WCN 12-07).
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37; 16.32 on 11-30 (+13.6%); stop 15.21, target 17.59, horizon 12-08. Greenshoe (30d) ends ~12-18.
- 'regulatory delay overreaction': VRTX long 11-27 (entry 516.62; 517.73 on 11-30: retrace from 523 to 534.57 FAILED, -3.2% on 11-30 closing at the low with no news, biotech/defensives weak). Stop 505.10, target ~567, horizon 12-11. Honest read: thesis not confirmed; accept stop if hit.
- Screen history stats noisy: 11-30 screen: both up and down no-news rows WENT ON (8/10 down, 9/13 up); 11-25: up rows reversed, down rows continued; 11-23 the opposite. No robust edge; don't over-trust.

DATA TRAPS
- Screen 1d % NOT dividend-adjusted (closed-end ex-div, CHA special dividend, RLI -6.1% on 11-30 = $3.18 special+regular ex-div). ALWAYS check ex-dividend/special dividends on 'down, no news' rows (search 'X ex-dividend').
- Pre-market prints on <1% of avg volume are noise (TECH +2%/17sd on 312 shares, QSPC, MIRM, RDWR 100 shares, LNTH 104 shares). Scan pre-market % can be stale vs get_quotes.
- Holiday gaps in Brazil ADRs (11-27) are catch-up, not an edge.
- Pre-market SPY extremes have faded intraday as often as they extended.
- web_search from code: DEFINE helper functions in the SAME code cell as the call; `await web_search({"query":..})` inside async main(); result may be JSON string or list. 'content' is usually enough. gurufocus/kalkine pages say 'down X% without company news' which is an auto-generated tag, not proof of no news.
- read_page works on prnewswire/finexus-type pages; failed on investing.com and aol.com.
- Odd/fictional names exist (NVDA +31.5% one day, ANT = Anthropic IPO 83 now ~97, SPCX ~$1.7T cap, CBRS=Cerebras $24B, CRWD buying ZS). Trust scan/get_quotes for levels.
- 'vs industry' column misleading when bucket is broad. 'stories: 0' does not mean no news; always run news(). Shortability changes day to day.
- CPAC (Peru cement ADR) illiquid, unexplained: skip.
- After big biotech gaps check cash BEFORE assuming dilution (SMMT has AZ $2.0B equity).

MARKET CONTEXT (Nov-Dec 2026): VIOLENT AI-BUBBLE REGIME
- 11-20 SPY -3.64% (689.81 low), VIX>40. 11-23 +4.71%. 11-27 +1.62% (728). 11-30 +0.63% to 732.92 (QQQ +1.1%, XLK +1.1%, XLP -1.6%, XLV -0.5%, XLRE -1.0%): risk-on, defensives sold. 12-01 pre: SPY +0.4%, QQQ +0.6%, NVDA +4% (Trump reportedly floated a US stake; new Nvidia products/partnerships with CRWD, PANW, NET, CBRS, SpaceX). SPY +6.25% in 5 days. Data: GDP 4.3%, core PCE 3.3% hot, 10y ~5.1%. Week: ISM+JOLTS 12-1, MRVL earnings 12-1 AMC, OKTA/BOX earnings 12-1 AMC, Huang Senate testimony 12-3, S earnings 12-3, NFP 12-5.
- Cash ~80%: beat SPY on down days, lags on rebound days. Only trade at p>=0.55 with real size; tiny trades cost more than they earn.
- Cyber: CRWD acquiring ZS all-stock (1.135 CRWD/ZS, announced ~11-24, $43.9B); 11-30 cyber rally (CRWD +8%, ZS +9%, NET +12%, PANW +10%) on Nvidia-agent-security tie-ups; pre 12-01 all -2 to -3% after RBRK -17% on a sequential-decline Q4 guide.

PASSED 12-01: RBRK (-17% pre, beat/raise but Q4 rev guide sequential dip; no edge), MBIN (-6.6%, UFB/Pedcor contagion fear, PR after close, no $ amounts), UTHR (-7.3% no news, defensive/biotech rotation, closed at low; p~0.5), LVS/RRR/casino group (sector -2 to -6% 11-30; Macau Nov GGR -11% vs -6% est released today, pre only -0.3%), RLI (special dividend ex-date, not a move), CPRT (EPS 0.37 vs 0.40 on ACV integration costs, pre -4.5%; mixed), CBRS (+19.5% pre Nvidia collab; chasing), VICR (+17% pre, no-payment hyperscaler license; chasing), INFQ (+15% pre), XRN (+14.6% on outpatient sale LOI), SLGL (+254% not shortable), SMMT (20.41, pre -2%), CBIO, TRXB/AAPG/AGLT (not shortable), ZS (arb spread ~2.5% to 1.135x CRWD, too thin), BOX (earnings 12-1 AMC).
PASSED 11-30: SMMT, CBIO, BNTX, MRK, KNTK (Targa deal), LIND (cash buyout), CADL, DBVT, CPAC, CHA, ANT, AMBA/NTNX/URBN/HPQ.
PASSED 11-27 and earlier: NTNX, HPQ, IMKTA, PHAR, VERA, Brazil ADR gaps, CENT, AMBA, URBN, BG, DY, CELC, IMTX, KSS/ANF/DKS, EMBC, INSM, SNY, ADI, DLTR/BURL, SHOE, HPE/SMTC/DELL, VOD, ASH, OTLY, CRWD/ZS, UNH/HUM/CVS/ELV, ABVX, WSC, ROOT, SKM, GPN, GAP, KYMR/CAPR.

OPEN IDEAS
- Index-inclusion run-up/reversal around MSCI effective dates.
- Short-seller report reversal (ABVX 11-20 -> 82.54).
- Hot-IPO post-debut: ANT IPO 83, ~97; analyst initiations (Baird, Yorkville Ives) arrived 12-01; quiet period over.
- Post-capitulation: buy idiosyncratic losers once VIX falls and SPY holds.
- Competitor-read-through dips in mega-cap pharma: test only with a clear >3% dip.
- Defensive-long cluster (WCN/TEVA/VRTX/ARDT) = ~19% of equity, correlated, lags in tech-led rebounds; do not add more.
- Sector-wide no-news selloffs (casinos 11-30, defensives) are not clean single-name reversals; wait for company-specific dislocations.
- Take profits/tighten stops once the thesis line is cleared (ARDT, VRTX moved stops up 11-30).
