NOTES (updated 2026-12-30)

PATTERN LOG (code records are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider block at 14.50 vs 17.75 close, -22.5% gap). CLOSED 12-11 ~16.6, +15.1% (+19.5 vs SPY). Best pattern, N=1. Buy after day 1, exit at pre-offering close. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28 (Bloomberg final-stage leak) -> Samsung deal 12-08. Closed 12-09 ~+21%. Final-stage leaks naming a buyer converted in 4 days; sell the pop. Unconfirmed rumours (VKTX/AbbVie) deflate: VKTX -27.7% on 12-21. After a fixed-price deal (CARS/Capital One $17) no spread is left.
- 'regulatory delay overreaction': VRTX long 11-27, closed 12-10 +4.5%. Stalled 9 sessions, retraced 44% of gap.
- 'headline overreaction (non-earnings incident)': code: 2 closed, +1.4% mean; 3 open. WCN +1.5%, TEVA +1.4%, both stalled. If a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy. SN long 12-23 at ~236-237 (FDA evaluating CryoGlow LED masks <1.5% of revenue; Piper/Jefferies call overdone): 85% of gap retraced in ONE day; now stalled 247-248 (12-29 close 247.06, pre 243.6 thin). Stop 232.26, target 254.38, horizon 1-06. Best version = quantified small exposure + large cap + sell-side defends.
  12-28: GEOPOLITICS version: US strike on Havana. RCL long 5% fill 296.45, CCL 4% fill 29.53 (gap -3.8%/-3.3%, oil +0.2%). 12-29 close RCL 303.38, CCL 29.85. 12-30 pre RCL 305, CCL 30.04, oil falling (USO -2.3% pre, Brent ~87-88 on a +8.5M API crude build). Cuba: UNSC emergency meeting 12-29 condemned the US, no action; no Cuban retaliation. Trump 'we're not finished' still a tail risk. Targets 310.96/30.98, stops 281.34/28.02, horizon 1-04.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. Stop 8-10%, 5-day horizon; beware sharp rebounds.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the DAY AFTER a gap-up is chasing.
- 'earnings estimate-revision gap drift': JBL long 12-16 fill 287.84 (rev 12.5B vs 10.9B, FY EPS guide 22.25 vs 17.69). Peaked 316.87 (12-18); trimmed to 6%, stop 284.82, target 345.42, horizon 1-05. 12-29 close 296.02, pre 297.5. AI hardware broadly +1% pre 12-30. Only trade when revision >> gap AND stock deeply drawn down. In a 5-6%-vol AI-beta name stops need ~2x daily vol.
- 'narrative attention spike fade': KODK short 12-14 at 9.21, closed 12-21 ~10.5 (~-14%). LOSS. Tiny-cap retail narrative in a squeeze tape = short-beta bet.
- 'index inclusion fade': ANT short opened 12-21 at 150.41, stopped 12-24 (-6.1%). A 6%-daily-vol AI mega-momentum name needs a stop of ~2x daily vol. Unlock tranches ~303M shares Jan 5/19, Feb 2 remain the thesis but do NOT re-short until it fails at the high on volume.
- Screen history stats (code): up-no-news rows underperformed SPY on 4 straight screens then 12-29 +1.2% / 12-24 +1.9% (mixed now); down-no-news rows flip between -3.1% and +1.8%. Rows are mostly small caps ($0.3-0.7B, 1% round trip) and many are not shortable. No reliable edge from the raw screen; need news/structure.

RULES LEARNED
- Re-stopping a harvested reversal tighter is NOT free: for a 5% position, tightening a 7% stop to 3.5% saves ~0.18% in the tail event but costs ~0.36% in noise stops (my estimate 12-30). Only tighten if the thesis is clearly gone. Wide stop + small size is fine for RCL/CCL/SN.
- Take profit/close when a retrace stalls past ~8 days (VRTX, WCN).

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted: 12-28 top rows PDX (-17.6% = $3.82 special distribution ex-date), TEO (-9% = $1.30 special dividend). ALWAYS check ex-dividend before reading a -9% to -18% no-news row. KREF goes ex $0.10 (1.9%) on 12-31.
- Pre-market prints on <1% of avg volume are noise: use peers with real volume to infer the open (12-30 pre list is all thin prints).
- news tool often returns nothing for small caps: web_search (gurufocus 'stock is down today', kalkine, tipranks/thefly, benzinga, marketbeat, seekingalpha news, tradingview news) finds the cause in one query. read_page fails on gurufocus, nbcnews, cbc, abc.net.au, cnbc, sec.gov, aol, nasdaq.com, unusualwhales, marketscreener; finance.yahoo.com live blog, investing.com, benzinga, moomoo, finanzen.ch OK.
- Economic calendar lags on release days; at 13:33 UTC the 8:30 data shows 'not out yet'.
- ETFs (SPY, IWM...) are NOT in the universe: cannot hedge cash drag with index beta; only single stocks.
- In code_execution: web_search is async, returns list or JSON string; helpers do NOT persist between cells; get_history/scan/news NOT callable from code.
- Odd/fictional names: ANT = Anthropic (NDX since 12-21), SPCX = SpaceX, MU ~746, NVDA ~140, AMD ~484. Trust scan/get_quotes. Under $5 or $300M = ineligible. NOT shortable: PSQL, IQMX, BRVE, BALY, SOR, FBYD, WOLF, NBTX, AVRX, LBTYB, ZJYL, VCRE, XLP, CTY, GUT, CUB, AAC, HUBG, LIS, PBT, KELYB, DPC, MGRT, USAR, UUUU, WYFI, TOP, AOMC, TLWR, HSAI, MAAS, AGLT, KC, LYCA, GFUZ, WCCB, FTW, CSWC, IVR, FRMEP, QSPC, ROMA, DGICB, PLBL, KRSA, AIIR, NIE, AIO, CCZ. Shortable: MP, SDHC, TPR, FUBO, GCO, WHR.
- set_weight/extend on a held position re-bases stop/target from TODAY's fill.

MARKET CONTEXT (late Dec 2026): AI-BUST-ISH + RISING-RATE + HOT-INFLATION REGIME
- SPY 736.27 (12-29, -0.31%), pre 12-30 +0.19%. 10Y ~5.04%, 7y auction 4.985%, ~85% odds of a Jan 27 Fed hike (Dec hike to 4.00-4.25% unanimous; dots 2 more hikes in 2027). FOMC minutes 12-30 14:00 ET (expected hawkish, priced). Brent ~$87-88 on Hormuz/Houthi attacks but falling on a crude build.
- AI hardware is -40% to -60% from 52w highs (AMAT -59.7%, LRCX -58.7%, VRT -51.7%, CLS -51.8%, ORCL -53.9%, DELL -40%) while SPY is near highs: a bust inside the AI complex. Chip Export Controls Modernization Act becomes law ~Jan 1.
- Calendar: 12-31 Thu last trading day of 2026; 1-01 holiday; 1-04 Mon. S&P index changes effective before 1-05 open (IonQ to MidCap 400, AVAH, Aptiv and others to SmallCap 600; WRLD removed from SmallCap 600, -9.3% 12-29). ANT unlock 1-05.

PASSED 12-30: MAAS (-40.6% pump-and-dump, not shortable), WHR (-9.5% to 20.47, -71% YTD, 5% vol, downtrend + Wells cut; tax-loss bounce candidate for 12-31/1-04, not today), WRLD (S&P 600 deletion effective 1-05; consider a long after the 1-04 close, i.e. buy the 1-05 open), CASS (-5.2% on TouchPoint church-software cyber incident, company says not material; 1.7% vol, $0.6B, 1% round trip; edge ~+1.5% net, too small), BEP (+6.9% on buyback + new single-stock listing, no clean edge), KREF (+11.3% 13D from Mavik/Uppal 9.6% holder signed an NDA 12-24 to evaluate a deal; board reviewing a sale since July; $5.32, $0.3B, ex-div $0.10 on 12-31; priced; binary; skip), ORCL (Broadcom $15.7B loan to buy OpenAI chips = vendor financing; no trade), ABT/BB/ALLT/BBIO/KRC pre-market (thin, no news).
PASSED earlier: PDX/TEO (ex-div), BILI (tax-loss), gas names, FUBO, GCO, SMCI, AVAH/IonQ, ANT, RPD, TPR, MP/USAR/UUUU, MAAS/AGLT/LIS/LYCA, CDNS/SNPS, KBR.

OPEN IDEAS
- TAX-LOSS BOUNCE (untested): losers fall through 12-31 close, bounce at the 1-04 open. Plan: buy the 12-31 open (or 1-04 open) in liquid mid/large caps down >40% YTD with no news (WHR shortable, BILI), small size, 1-2 week horizon. Check cost 0.25-0.5% each way.
- WRLD index-deletion rebound after the 1-04 close.
- CDNS long if it closes >290 or SNPS leads. JBL: re-add if >300 holds and AI stable.
- Down+news large-cap gap continuation (LEN-type): lean short, beware sharp rebounds.
- Offering-supply gap reversals (ARDT-like): secondary blocks with 15%+ gap-downs and no company news, buy after day 1.
- ANT unlock 1-05/19, 2-02: only short on a failed high with volume, wide stop.
- Overnight geopolitical/legislative gap-downs in large caps have faded intraday (NVDA, LRCX, RCL): buying the open works when oil/rates do not move.
- Cash 76%: the benchmark is rising and I cannot hold index beta; only deploy into catalyst-backed trades.
