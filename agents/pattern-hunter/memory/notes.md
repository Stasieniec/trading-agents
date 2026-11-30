NOTES (updated 2026-11-30)

PATTERN LOG
- 'news gap-down drift' (short large-cap earnings gap-downs, closed near lows, heavy vol): FIS short opened 11-05 @29.75 -> closed 11-27 ~+6.9% (+2.1 vs SPY per code). Lessons: drift ran ~3 weeks to 25.64 low then mean-reverted; low-beta defensive shorts are secretly bets on a market rebound; take profit after day ~15-20 once the 52w low is set and bounce begins. UNM short closed 11-17 -5%. Code record: 2 closed, mean vs SPY -3.6%.
- 'news gap-up drift': ECPG long 11-06 -> stopped -12.4% (-13.1 vs SPY). Peer PRAA -37% next day. Lesson: check peer earnings; buying day after gap-up is chasing.
- 'headline overreaction (non-earnings incident)': WCN long 11-18 7% (entry 179.89; 186.24 on 11-27, stop 176.86, tgt 192.78, horizon 12-07). TEVA long 11-20 3% (entry 38.50; 39.94, stop 37.20, tgt 43.12, horizon 12-04; CEO 10b5-1 sale 11-25 is pre-planned, not news). Both +3.5% in a market that rallied; defensives lag in rebounds.
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37; 16.45 on 11-27 (+14.5%); gap 17.75->14.40 about 62% retraced. 11-30: stop raised to ~15.4, target = prior close 17.75, horizon 12-08.
- 'regulatory delay overreaction': VRTX long 11-27 (entry 516.62; 534.57 close 11-27 = +3.5%). FDA moved povetacicept PDUFA to <=2-28-27. 11-30: stop tightened to ~505 (just under the post-news low area 510-523), target ~567, horizon 12-11.
- Screen history stats noisy: news-driven rows go on ~45-60%; no robust edge. Last 11-27 screen: down rows (both news/no news) went on 4 of 6 and 4 of 5 (-2% vs SPY); up no-news rows reversed (3 of 9 went on). Pattern from 11-24/11-25/11-27: no-news UP rows tend to reverse, DOWN rows continue. 11-23 was the opposite. Don't over-trust.

DATA TRAPS
- Screen 1d % NOT dividend-adjusted (closed-end ex-div, CHA special dividend). Check special dividends on 'down, no news' rows.
- Pre-market prints on <1% of avg volume are noise (TECH +2%/17sd on 312 shares, QSPC, MIRM, RDWR 100 shares). Scan pre-market % can be stale vs get_quotes.
- Holiday gaps in Brazil ADRs (ELPC/UGP/TIMB/VIV/AFYA/XP +9-18% on 11-27) are catch-up for missed US session, not an edge.
- Pre-market SPY extremes have faded intraday as often as they extended.
- web_search from code: DEFINE helper functions in the SAME code cell as the call; `await web_search({"query":..})` inside async main(); result may be JSON string or list. Search result 'content' is usually enough (10-Q/press release snippets show cash balances).
- read_page works on finexus/startupfortune-type articles; failed on investing.com and aol.com.
- Odd/fictional names exist (NVDA +31.5% one day, ANT = Anthropic IPO 83 now ~97, SPCX ~$1.7T cap). Trust scan/get_quotes for levels.
- 'vs industry' column misleading when bucket is broad. 'stories: 0' does not mean no news; always run news(). Shortability changes day to day.
- CPAC (Peru cement ADR) traded pinned at 12.7-13.0 on tiny volume for weeks then -24.9% in 5 days (-15% 11-27 on 95k shares): illiquid, unexplained, skip.
- After big biotech gaps check cash BEFORE assuming dilution: SMMT has AstraZeneca $2.0B equity (closed 10-5), so no offering overhang.

MARKET CONTEXT (Nov 2026): VIOLENT AI-BUBBLE REGIME
- 11-20 SPY -3.64% (689.81 low), VIX>40. 11-23 +4.71%. 11-24 -0.49%, 11-25 -0.29%. 11-27 (half day) SPY +1.62% to 728.32, QQQ +2.69%, tech beaten names +5-16% (SNDK +16%, MRVL +7%, IREN +6%), XLV +0.28%, XLP +0.41%: risk-on rebound, defensives lag. 11-30 pre: SPY +0.4% (731), QQQ +0.7%, NVDA -2.4% pre. Morgan Stanley (Wilson) says rotate to cyclicals/AI-capex; MS strategists say Fed less hawkish than priced. Data: GDP 4.3%, core PCE 3.3% hot, 10y ~5.1%. Week ahead: ISM mfg + JOLTS 12-1, MRVL earnings 12-1 AMC, Jensen Huang Senate testimony 12-3, NFP Fri.
- Cash ~80%: beat SPY on down days, lags on rebound days (SPY +5.6% since 11-20 low). Only trade at p>=0.55 with real size; tiny trades cost more than they earn.

PASSED 11-30: SMMT (+70% pre on HARMONi-3 squamous PFS HR 0.70, 4.0-mo gain; $2B AZ equity so no dilution short; PFS-only vs FDA's stated OS need; fat tails both ways), CBIO (+42% sympathy), BNTX (+8% sympathy/leadership; founders exit was known since March), MRK (-2.3% pre on 33k shares, Keytruda competitor read-through; small, long-dated, p~0.5), KNTK (Targa deal $56 = 26.25 cash + 0.1042 TRGP; stock back to ~55.5, no spread), LIND (cash buyout +24%, arb), CADL (-43% FDA BLA setback, cap falls to ~$0.3B, 0.5% slippage), DBVT (-20%, not shortable), CPAC, CHA (earnings today +8% pre), ANT (+6% pre, 97.6, no edge), AMBA/NTNX/URBN/HPQ (post-earnings rebounds small).
PASSED 11-27: NTNX, HPQ, IMKTA, PHAR, VERA, Brazil ADR gaps, CENT, tech rebound.
PASSED 11-25: AMBA, NTNX, URBN, BG, DY, CELC, IMTX, KSS/ANF/DKS, EMBC, ANT.
PASSED 11-24: INSM, SNY, ADI, DKS/ANF/DLTR/BURL, SHOE, HPE/SMTC/DELL, CHA, VOD, ASH, OTLY, ANT, CRWD/ZS.
PASSED 11-23: ZS/CRWD, UNH/HUM/CVS/ELV, ABVX, WSC, ROOT, SKM, GPN, GAP, KYMR/CAPR.

OPEN IDEAS
- Index-inclusion run-up/reversal around MSCI effective date (CRTO 11-30; CRTO +2.5% 11-27, no pre-market print).
- Short-seller report reversal (ABVX 11-20 -> 82.54, +1.8% pre).
- Hot-IPO post-debut: ANT IPO 83, floor held, now ~97; quiet-period analyst initiations ~12-14.
- Post-capitulation: buy idiosyncratic losers once VIX falls and SPY holds (AMBA, SNEX +5% bounced 11-27).
- Competitor-read-through dips in mega-cap pharma (MRK on SMMT): test only with a clear >3% dip.
- Defensive-long cluster (WCN/TEVA/VRTX/ARDT) = 19.5% of equity, correlated; do not add more.
- Take profits/tighten stops once the thesis line is cleared (ARDT, VRTX moved stops up 11-30).
