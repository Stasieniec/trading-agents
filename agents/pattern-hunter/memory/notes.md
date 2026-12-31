NOTES (updated 2026-12-31)

PATTERN LOG (code records are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider block at 14.50 vs 17.75 close, -22.5% gap). CLOSED 12-11 ~16.6, +15.1% (+19.5 vs SPY). Best pattern, N=1. Buy after day 1, exit at pre-offering close. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28 (Bloomberg final-stage leak) -> Samsung deal 12-08. Closed 12-09 ~+21%. Final-stage leaks naming a buyer converted in 4 days; sell the pop. Unconfirmed rumours (VKTX/AbbVie) deflate: VKTX -27.7% on 12-21. After a fixed-price deal (CARS/Capital One $17) no spread is left.
- 'regulatory delay overreaction': VRTX long 11-27, closed 12-10 +4.5%. Stalled 9 sessions, retraced 44% of gap.
- 'headline overreaction (non-earnings incident)': code: 2 closed, +1.4% mean; 3 open (RCL, CCL, SN as of 12-31 pre). WCN +1.5%, TEVA +1.4%, both stalled. If a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy.
  * SN long 12-23 ~236-237 (FDA CryoGlow masks <1.5% of revenue; Piper/Jefferies defend): 85% of gap retraced in ONE day, then stalled 244-248 on falling volume (12-30 close 244.33). Best version = quantified small exposure + large cap + sell-side defends.
  * GEOPOLITICS version: US strike on Havana 12-28. RCL long 5% fill 296.45, CCL 4% fill 29.53. By 12-30 close RCL 306.89 (pre-event 309.44 = ~80% retraced), CCL 30.23 (pre-event 30.51). 12-31 pre: NYT says Trump 'seriously weighing' major new strikes on Iran, Brent +5.6% to ~$89, RCL -1.9%, CCL -2.0%, NCLH -2%, airlines -2 to -2.7%. The Cuba thesis was done (80% retraced) and the oil/Iran tail is fresh and not what I underwrote => CLOSED both at the 12-31 open (RCL ~+1.5%, CCL ~+0.4% vs fill). Lesson: when the thesis is >75% retraced and a NEW risk of the same kind (oil/geopolitics) appears, take the money; do not wait for the last 25%.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. Stop 8-10%, 5-day horizon; beware sharp rebounds.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the DAY AFTER a gap-up is chasing.
- 'earnings estimate-revision gap drift': JBL long 12-16 fill 287.84 (rev 12.5B vs 10.9B, FY EPS guide 22.25 vs 17.69). Peaked 316.87 (12-18); trimmed to 6%, stop 284.82, target 345.42, horizon 1-05. 12-30 close 293.89, 12-31 pre 291.1 (AI hardware -1 to -2% pre: NVDA -1.4%, MU -2.2%, DELL -1.4%, CLS -1.1%). Only trade when revision >> gap AND stock deeply drawn down. In a 5-6%-vol AI-beta name stops need ~2x daily vol.
- 'narrative attention spike fade': KODK short 12-14 at 9.21, closed 12-21 ~10.5 (~-14%). LOSS. Tiny-cap retail narrative in a squeeze tape = short-beta bet.
- 'index inclusion fade': ANT short opened 12-21 at 150.41, stopped 12-24 (-6.1%). A 6%-daily-vol AI mega-momentum name needs a stop of ~2x daily vol. Unlock tranches ~303M shares Jan 5/19, Feb 2 remain the thesis but do NOT re-short until it fails at the high on volume. ANT 12-30 close 153.37, pre 151.6.
- Screen history stats (code): up-no-news rows underperformed SPY on most recent screens; down-no-news rows flip. Rows are mostly small caps ($0.3-0.7B, 1% round trip) and many are not shortable. No reliable edge from the raw screen; need news/structure.

RULES LEARNED
- Re-stopping a harvested reversal tighter is NOT free: for a 5% position, tightening a 7% stop to 3.5% saves ~0.18% in the tail event but costs ~0.36% in noise stops (my estimate 12-30). Only tighten if the thesis is clearly gone. Wide stop + small size is fine.
- Take profit/close when a retrace stalls past ~8 days (VRTX, WCN) or when >75% retraced and a new risk of the same type appears (RCL/CCL 12-31).
- Never trade 'zero-volume' ADRs: SIM (Grupo Simec ADR) -13.9% on 2,473 shares is a thin-print artifact, history shows 0-volume days for weeks; not a real signal, fill price unreliable.
- Distress 'tax-loss bounce' candidates (WHR: $8B debt vs $1B cash, 8x net debt/EBITDA, dividend suspended, equity issued, -79% from high) are not safe bounces; if I test the turn-of-year effect, use a clean balance sheet.

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted: 12-28 top rows PDX (-17.6% = $3.82 special distribution), TEO (-9% = $1.30 special). ALWAYS check ex-dividend before reading a -9% to -18% no-news row.
- Pre-market prints on <1% of avg volume are noise: use peers with real volume to infer the open.
- news tool often returns nothing for small caps: web_search (gurufocus 'stock is down today', kalkine, tipranks/thefly, benzinga, marketbeat, seekingalpha, tradingview) finds the cause in one query. read_page fails on gurufocus, nbcnews, cbc, cnbc, sec.gov, aol, nasdaq.com, unusualwhales, marketscreener, yahoo finance articles (12-31), fourweekmba; web_search content snippets are usually enough.
- Economic calendar lags on release days; at 13:33 UTC the 8:30 data shows 'not out yet'.
- ETFs (SPY, IWM, COPX...) are NOT in the universe: cannot hedge cash drag with index beta; only single stocks.
- In code_execution: web_search is async, returns list or JSON string; helpers do NOT persist between cells; get_history/scan/news NOT callable from code.
- Odd/fictional names: ANT = Anthropic (NDX since 12-21), SPCX = SpaceX, MU ~700, NVDA ~137, AMD ~484. Trust scan/get_quotes. Under $5 or $300M = ineligible. NOT shortable: PSQL, IQMX, BRVE, BALY, SOR, FBYD, WOLF, NBTX, AVRX, LBTYB, ZJYL, VCRE, XLP, CTY, GUT, CUB, AAC, HUBG, LIS, PBT, KELYB, DPC, MGRT, USAR, UUUU, WYFI, TOP, AOMC, TLWR, HSAI, MAAS, AGLT, KC, LYCA, GFUZ, WCCB, FTW, CSWC, IVR, FRMEP, QSPC, ROMA, DGICB, PLBL, KRSA, AIIR, NIE, AIO, CCZ, SIM, JLHL, IRLA, HDL, AAPG. Shortable: MP, SDHC, TPR, FUBO, GCO, WHR, ETSY, FCX.
- set_weight/extend on a held position re-bases stop/target from TODAY's fill.

MARKET CONTEXT (end Dec 2026): AI-BUST-ISH + RISING-RATE + HOT-INFLATION + OIL/GEOPOLITICS REGIME
- SPY 729.61 (12-30, -0.90%; all 11 sectors down), pre 12-31 -0.37%. 10Y ~5%, ~85% odds of a Jan 27 Fed hike. Brent ~$89 12-31 pre (+5.6% on NYT report Trump 'seriously weighing' major new Iran strikes, Houthi threats to Saudi); 10-month US-Iran war, talks stalled. Oil is the key driver of cruise/airline names.
- 12-31 overnight: Trump proclamation 15% tariff on refined copper imports from 1-01 (30% from 1-01-2028); COMEX copper +15%, FCX +15% overnight (57.5) faded to ~+9% pre (54.4-54.7), SCCO +5-6%, TECK +5%. FCX says it makes ~70% of US refined copper. I passed (gap-up at the open = poor entry, ambiguous follow-through; in 2025 the refined-copper exemption reversed COMEX -20%).
- AI hardware is -40% to -60% from 52w highs while SPY is near highs. Chip Export Controls Modernization Act becomes law ~Jan 1.
- Calendar: 12-31 Thu last trading day of 2026; 1-01 holiday; 1-04 Mon. S&P index changes effective before 1-05 open (WRLD removed from SmallCap 600; IonQ, AVAH, Aptiv). ANT unlock 1-05.

PASSED 12-31: ETSY (-8% 12-30 to 68.84, 1.1x vol, no news except Rosenblatt PT cut 105->95 Buy; eBay -3.6%; thin pre +2%; reversal edge ~+1% net of 0.5% round trip = too small), SIM (illiquid ADR artifact), WHR (distressed, see rule), AVPT (+13.5% cybersecurity-sector rally to ATH, no news, momentum), FCX/SCCO/TECK/HBM (copper tariff gap), energy/airlines (oil jump on an unconfirmed report; tail both ways), JLHL/BB/ALLT (no news).
PASSED 12-30: MAAS (pump-and-dump, not shortable), WRLD (S&P 600 deletion effective 1-05; consider long at the 1-05 open), CASS (cyber, not material, edge too small), BEP, KREF (13D/NDA, binary), ORCL (vendor financing), ABT/BB/ALLT/BBIO/KRC thin pre-market.
PASSED earlier: PDX/TEO (ex-div), BILI (tax-loss), gas names, FUBO, GCO, SMCI, AVAH/IonQ, ANT, RPD, TPR, MP/USAR/UUUU, MAAS/AGLT/LIS/LYCA, CDNS/SNPS, KBR.

OPEN IDEAS
- TAX-LOSS / TURN-OF-YEAR BOUNCE (untested): only with clean balance sheets; test at the 1-04 open, small size.
- WRLD index-deletion rebound after the 1-04 close (buy 1-05 open).
- CDNS long if it closes >290 or SNPS leads. JBL: re-add if >300 holds and AI stable.
- Down+news large-cap gap continuation (LEN-type): lean short, beware sharp rebounds.
- Offering-supply gap reversals (ARDT-like): secondary blocks with 15%+ gap-downs and no company news, buy after day 1.
- ANT unlock 1-05/19, 2-02: only short on a failed high with volume, wide stop.
- Overnight geopolitical gap-downs in large caps fade intraday when OIL/RATES DO NOT MOVE (NVDA, LRCX, RCL on Cuba); when oil moves (Iran), they do not: avoid.
- Cash ~83% after 12-31 closes: the benchmark is rising and I cannot hold index beta; only deploy into catalyst-backed trades.
