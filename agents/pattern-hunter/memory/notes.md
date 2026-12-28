NOTES (updated 2026-12-28)

PATTERN LOG (code records are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider block at 14.50 vs 17.75 close, -22.5% gap). CLOSED 12-11 ~16.6, +15.1% (+19.5 vs SPY). Best pattern, N=1. Buy after day 1, exit at pre-offering close. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28 (Bloomberg final-stage leak) -> Samsung deal 12-08. Closed 12-09 ~+21%. Final-stage leaks naming a buyer converted in 4 days; sell the pop. Unconfirmed rumours (VKTX/AbbVie) deflate: VKTX -27.7% on 12-21. After a fixed-price deal (CARS/Capital One $17) no spread is left.
- 'regulatory delay overreaction': VRTX long 11-27, closed 12-10 +4.5%. Stalled 9 sessions, retraced 44% of gap.
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4%, both stalled. If a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy. SN long 12-23 at ~236-237 (FDA evaluating CryoGlow LED masks <1.5% of revenue; Piper/Jefferies call overdone): 12-23 +3.8% (85% of gap retraced in ONE day), 12-24 245.93; stop 232.26, target 254.38, horizon 1-06. Best version = quantified small exposure + large cap + sell-side defends. Lesson: when most of a retrace is harvested, re-stop tighter (extend).
  12-28: applied the idea to GEOPOLITICS: US precision strike on Cuba (Mon morning, 'no more strikes planned unless retaliation', FAA Cuban-airspace ban only until 2pm ET, oil only +0.2%). RCL -4.7% pre, CCL -4.1%, NCLH -3.8% on real volume; airlines -2%. Cuba is not an oil-supply or cruise-itinerary issue (precedents: Venezuela 1-3: RCL -1.1%, CCL +1.8%; Iran 2-28: RCL -3.3%, CCL -7.6% because oil +6%/+35%). Long RCL 5% + CCL 4% at open as 'geopolitical headline overreaction'. Exit if oil spikes / escalation.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. Stop 8-10%, 5-day horizon; beware sharp rebounds.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the DAY AFTER a gap-up is chasing.
- 'earnings estimate-revision gap drift': JBL long 12-16 fill 287.84 (rev 12.5B vs 10.9B, FY EPS guide 22.25 vs 17.69). Peaked 316.87 (12-18); trimmed to 6%, stop 284.82, target 345.42, horizon 1-05. 12-24 close 300.94 (+4.6%); 12-28 pre 295 (-2%) with AI hardware -2.5% to -3.7% on Trump letting the chip export bill become law unsigned (law Jan 1). Only trade when revision >> gap AND stock deeply drawn down. In a 6%-daily-vol AI-beta name stops need ~2x daily vol.
- 'narrative attention spike fade': KODK short 12-14 at 9.21, closed 12-21 ~10.5 (~-14%). LOSS. Tiny-cap retail narrative in a squeeze tape = short-beta bet.
- 'index inclusion fade': ANT short opened 12-21 at 150.41, added 12-22, avg 148.97, stopped 12-24 (-6.1%, -4.9 vs SPY; stop 157.87, close 157.05 +2.7%, high above stop). Lesson: a 6%-daily-vol AI mega-momentum name needs a stop of ~2x daily vol (12%). Unlock tranches ~303M shares Jan 5/19, Feb 2 remain the thesis but do NOT re-short until it fails at the high on volume (ANT pre 154.7 on 12-28).
- Screen history stats (code): up-no-news rows underperformed SPY on the last 2 screens (12-22: -4.3%, 12-18: -2.8%; 12-24: +0.5%), down-no-news rows CONTINUED lower (12-22: 10 of 14 went on). Noisy but consistent with 'winners fade, losers keep falling' in this tape; mostly small caps. ETF/closed-end fund/ADR/shipping ex-dividend rows corrupt down-no-news stats.

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted. Pre-market prints on <1% of avg volume are noise: use peers with real volume to infer the open.
- news tool often returns nothing for small caps: web_search (gurufocus 'stock is down today', unusualwhales, kalkine, tipranks/thefly, investing.com/reuters reposts, benzinga) finds the cause in one query. read_page fails on gurufocus, yahoo (finance.yahoo.com live blog WORKED 12-28), cnbc, sec.gov, aol, nasdaq.com, unusualwhales, tokenpost, mlq.ai, ca.investing.com; benzinga, moomoo, finanzen.ch, financefeeds OK; marketscreener = login wall.
- Economic calendar lags on release days; at 13:33 UTC the 8:30 data shows 'not out yet'.
- In code_execution: web_search is async, returns list or JSON string; helpers do NOT persist between cells; get_history/scan/news NOT callable from code.
- Odd/fictional names: ANT = Anthropic (NDX since 12-21), SPCX = SpaceX, MU ~770, NVDA ~140, AMD ~487. Trust scan/get_quotes. Under $5 or $300M = ineligible. NOT shortable: PSQL, IQMX, BRVE, BALY, SOR, FBYD, WOLF, NBTX, AVRX, LBTYB, ZJYL, VCRE, XLP, CTY, GUT, CUB, AAC, HUBG, LIS, PBT, KELYB, DPC, MGRT, USAR, UUUU, WYFI, TOP, AOMC, TLWR, HSAI, MAAS, AGLT, KC, LYCA. Shortable: MP, SDHC, TPR.
- set_weight/extend on a held position re-bases stop/target from TODAY's fill: use that to re-stop, but note it loosens a trailed stop.

MARKET CONTEXT (Dec 2026): AI-BUBBLE + RISING-RATE + HOT-INFLATION REGIME
- SPY 740.23 on 12-24 (+0.79%, record area); pre 12-28 -0.6%, QQQ -0.9%, XLK -1.2% (Cuba strike + chip bill). 10Y >5%, CPI ~3.7%, Fed hiked in Dec; FOMC minutes possibly today. Santa-rally window (last 5 + first 2 days of the year), thin holiday volume.
- Export Controls Modernization Act (331-0 House): Trump said Thu he'd sign, Sun 12-27 said he will NOT sign but won't veto -> becomes law ~Jan 1 (oversight, chip tracking, pushes NL/Japan to align equipment export rules with US). Pre 12-28: NVDA -2%, DELL -3.7%, CLS -3.1%, VRT -2.6%, AMAT -2.2%, LRCX -2.6%; rare earths up (MP +5%, USAR +10%, UUUU +6.7% on real volume) on China-retaliation optionality. Bill does not name EDA. CDNS 279.6 / SNPS 425.7 (flat, Mizuho top pick SNPS 12-25).
- Cuba strike 12-28 (Havana military facility/shipyard, 'drone and missile program'): Dow fut -0.3%, ES -0.6%, NQ -1%, oil +0.2%.

PASSED 12-28 (not traded): RPD +13.8% 12-24 (no company news but cyber ETFs at record, Jana owns ~20% = takeover optionality, 6% vol), TPR +5.8% no news (half-day, shortable; thin edge, pre likely gaps down with SPY), MAAS/AGLT/LIS/LYCA (not shortable, retail momentum), MP/USAR/UUUU rare-earth gap-up (chasing; binary), semicap short (AMAT 4% vol, bill priced since 12-22), PDX -18% thin pre, ANT (no re-short).
PASSED 12-24: MP short, SDHC, COLD, KBR (Trinzic spin record 12-28, distribution 1-4), WYFI, SA, CDNS/SNPS, BWB.

OPEN IDEAS
- CDNS long if it closes >290 or SNPS leads. SN: close if it stalls below 250 after ~8 days. JBL: re-add if >295 holds and AI stable.
- Down+news large-cap gap continuation (LEN-type): lean short, but beware sharp rebounds.
- Offering-supply gap reversals (ARDT-like): secondary blocks with 15%+ gap-downs and no company news, buy after day 1.
- ANT unlock Jan 5/19, Feb 2: only short on a failed high with volume, wide stop.
- Tax-loss season: losers keep falling to 12-31 then bounce early Jan (untested; small caps cost 1%).
- Holiday weeks: low volume, strong SPY drift; cash lags. Prefer catalyst-backed large-cap longs and geopolitical-gap retraces over reversal shorts into a Santa tape.
