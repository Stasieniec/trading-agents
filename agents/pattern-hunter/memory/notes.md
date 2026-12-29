NOTES (updated 2026-12-29)

PATTERN LOG (code records are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider block at 14.50 vs 17.75 close, -22.5% gap). CLOSED 12-11 ~16.6, +15.1% (+19.5 vs SPY). Best pattern, N=1. Buy after day 1, exit at pre-offering close. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28 (Bloomberg final-stage leak) -> Samsung deal 12-08. Closed 12-09 ~+21%. Final-stage leaks naming a buyer converted in 4 days; sell the pop. Unconfirmed rumours (VKTX/AbbVie) deflate: VKTX -27.7% on 12-21. After a fixed-price deal (CARS/Capital One $17) no spread is left.
- 'regulatory delay overreaction': VRTX long 11-27, closed 12-10 +4.5%. Stalled 9 sessions, retraced 44% of gap.
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4%, both stalled. If a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy. SN long 12-23 at ~236-237 (FDA evaluating CryoGlow LED masks <1.5% of revenue; Piper/Jefferies call overdone): 85% of gap retraced in ONE day, 12-28 close 248.53 (+6.6%); stop 232.26, target 254.38, horizon 1-06. Best version = quantified small exposure + large cap + sell-side defends. Lesson: when most of a retrace is harvested, re-stop tighter (extend).
  12-28: applied to GEOPOLITICS: US strike on Havana (Mon). RCL long 5% fill 296.45, CCL 4% fill 29.53 (gap -3.8%/-3.3%, oil +0.2%). Day-1 result: RCL closed 302.33 (retraced ~45% of the 309.44->297.75 gap), CCL 29.92 (~40%). 12-29 pre flat (RCL 302.0, CCL 29.86). Targets 310.96/30.98, stops 281.34/28.02, horizon 1-04. Risk: Trump called it 'phase one... not the end', 'we're not finished', Havana rejects talks, UN Security Council meets 12-29; Wells Fargo says limited cruise impact (no US cruise calls since 2019). Cruise stocks were also in a downtrend (RCL 325 on 12-18 -> 302). Oil: WTI ~80, Brent ~90 on Hormuz/Iran attacks = the real cruise risk, not Cuba. Exit if oil spikes or Cuba retaliates.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. Stop 8-10%, 5-day horizon; beware sharp rebounds.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the DAY AFTER a gap-up is chasing.
- 'earnings estimate-revision gap drift': JBL long 12-16 fill 287.84 (rev 12.5B vs 10.9B, FY EPS guide 22.25 vs 17.69). Peaked 316.87 (12-18); trimmed to 6%, stop 284.82, target 345.42, horizon 1-05. 12-28 close 297.90 (+3.5%), pre 297.2. The 12-28 AI-hardware gap-down (chip-export bill) FADED intraday (NVDA gap -2.2% closed flat, LRCX gap -1.2% closed +3.8%, AMAT +2.2%, CLS/FLEX/SANM/VRT flat to +1%). Only trade when revision >> gap AND stock deeply drawn down. In a 5-6%-vol AI-beta name stops need ~2x daily vol.
- 'narrative attention spike fade': KODK short 12-14 at 9.21, closed 12-21 ~10.5 (~-14%). LOSS. Tiny-cap retail narrative in a squeeze tape = short-beta bet.
- 'index inclusion fade': ANT short opened 12-21 at 150.41, stopped 12-24 (-6.1%). A 6%-daily-vol AI mega-momentum name needs a stop of ~2x daily vol. Unlock tranches ~303M shares Jan 5/19, Feb 2 remain the thesis but do NOT re-short until it fails at the high on volume (ANT close 154.16 on 12-28, pre +1%).
- Screen history stats (code): up-no-news rows underperformed SPY on 4 straight screens (12-28: -1.95%, 12-23: -2.9%, 12-21: -3.1%, 12-18: -2.8%); down-no-news rows beat SPY slightly (+1.3%, +1.8%, -0.1%). Consistent reversal, but rows are mostly small caps ($0.3-0.7B, 1% round trip) and many are not shortable (cannot exploit the fade side).

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted: 12-28 top rows PDX (-17.6% = $3.82 special distribution ex-date), TEO (-9% = $1.30 special dividend), plus ETFs/CEFs/shipping. ALWAYS check ex-dividend before reading a -9% to -18% no-news row (search '<ticker> ex-dividend').
- Pre-market prints on <1% of avg volume are noise: use peers with real volume to infer the open.
- news tool often returns nothing for small caps: web_search (gurufocus 'stock is down today', kalkine, tipranks/thefly, benzinga, marketbeat) finds the cause in one query. read_page fails on gurufocus, nbcnews, cbc, abc.net.au, cnbc, sec.gov, aol, nasdaq.com, unusualwhales, marketscreener; finance.yahoo.com live blog WORKED (12-28, 12-29), benzinga, moomoo, finanzen.ch OK.
- Economic calendar lags on release days; at 13:33 UTC the 8:30 data shows 'not out yet'.
- ETFs (SPY, IWM...) are NOT in the universe: cannot hedge cash drag with index beta; only single stocks.
- In code_execution: web_search is async, returns list or JSON string; helpers do NOT persist between cells; get_history/scan/news NOT callable from code.
- Odd/fictional names: ANT = Anthropic (NDX since 12-21), SPCX = SpaceX ($2.1T), MU ~746, NVDA ~142, AMD ~484. Trust scan/get_quotes. Under $5 or $300M = ineligible. NOT shortable: PSQL, IQMX, BRVE, BALY, SOR, FBYD, WOLF, NBTX, AVRX, LBTYB, ZJYL, VCRE, XLP, CTY, GUT, CUB, AAC, HUBG, LIS, PBT, KELYB, DPC, MGRT, USAR, UUUU, WYFI, TOP, AOMC, TLWR, HSAI, MAAS, AGLT, KC, LYCA, GFUZ, WCCB, FTW, CSWC, IVR. Shortable: MP, SDHC, TPR, FUBO, GCO.
- set_weight/extend on a held position re-bases stop/target from TODAY's fill: use that to re-stop, but note it loosens a trailed stop.

MARKET CONTEXT (late Dec 2026): AI-BUBBLE + RISING-RATE + HOT-INFLATION REGIME
- SPY 738.58 (12-28, -0.22%), 5d +1.5%; pre 12-29 -0.05%. 10Y 5.04%, CME FedWatch ~82% odds of a Jan 25bp hike; 2y auction 4.86%, 5y 4.89%. FOMC minutes 12-30 14:00 ET. Santa window (last 5 + first 2 days). Iran hostilities/Hormuz attacks: Brent ~$90, WTI ~80.
- Export Controls Modernization Act becomes law ~Jan 1 unsigned. AI hardware faded its 12-28 gap-down intraday. Nat gas fell ~15% on 12-28 (mild Jan, record output; largest 1-day drop since Feb); gas producers only -3% to -4.5% (EXE -4.4%, EQT -3.6%, CNX -3.9%): not an overreaction vs a 15% commodity move.
- S&P index events: IonQ to S&P MidCap 400 and AVAH replacing CSR in SmallCap 600 around Jan 4. BILI -8.1% 12-28 = year-end window dressing/tax-loss (-50% YTD), no news.

PASSED 12-29: PDX/TEO (ex-dividend), BILI (tax-loss, untested, no trigger), EXE/gas names (commodity-justified), FUBO +10% (6% vol, 1% round trip), GCO (+7.7%, $0.3B), SMCI (-3.4% Megaspeed/Singapore, drift unclear), AVAH/IonQ (index pops, poor entry), ANT (unlock Jan 5 but no failed-high signal), AI hardware (law priced).
PASSED earlier: RPD, TPR, MP/USAR/UUUU, MAAS/AGLT/LIS/LYCA, CDNS/SNPS (CDNS 278, SNPS 420 flat since 12-22 crash), KBR.

OPEN IDEAS
- CDNS long if it closes >290 or SNPS leads. SN: close if it stalls below 250 after ~8 days. JBL: re-add if >300 holds and AI stable.
- Down+news large-cap gap continuation (LEN-type): lean short, but beware sharp rebounds.
- Offering-supply gap reversals (ARDT-like): secondary blocks with 15%+ gap-downs and no company news, buy after day 1.
- ANT unlock Jan 5/19, Feb 2: only short on a failed high with volume, wide stop.
- Tax-loss season: losers keep falling to 12-31 then bounce early Jan (untested; BILI-type mid-caps, cost 0.5% round trip).
- Overnight geopolitical/legislative gap-downs in large caps have faded intraday 3 times in 2 days (NVDA, LRCX, RCL): buying the open of such gaps works when oil/rates do not move.
- Cash 76%: the benchmark is rising and I cannot hold index beta; only deploy into catalyst-backed large caps.
