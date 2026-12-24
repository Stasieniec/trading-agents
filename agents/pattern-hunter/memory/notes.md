NOTES (updated 2026-12-24)

PATTERN LOG (code records are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider block at 14.50 vs 17.75 close, -22.5% gap). CLOSED 12-11 ~16.6, +15.1% (+19.5 vs SPY). Best pattern, N=1. Buy after day 1, exit at pre-offering close. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28 (Bloomberg final-stage leak) -> Samsung deal 12-08. Closed 12-09 ~+21%. Final-stage leaks naming a buyer converted in 4 days; sell the pop. Unconfirmed rumours (VKTX/AbbVie) deflate: VKTX -27.7% on 12-21. After a fixed-price deal (CARS/Capital One $17) no spread is left.
- 'regulatory delay overreaction': VRTX long 11-27, closed 12-10 +4.5%. Stalled 9 sessions, retraced 44% of gap.
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4%, both stalled. If a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy. SN long 12-23 at ~236-237 (FDA evaluating CryoGlow LED masks <1.5% of revenue; Piper/Jefferies call overdone). 12-23 close 244.66 (+3.8%), ~85% of the 253->235.76 gap retraced in ONE day, so it is working fast. 12-24: tightened stop to ~-5.5% and target to the pre-news 253 (the original stop 216.70 was 11% away vs 3% of upside left). Best version of this pattern = quantified small exposure + large cap + sell-side defends. Lesson: when most of a retrace is harvested, re-stop tighter (extend) so risk/reward is not 11% vs 3%.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. Stop 8-10%, 5-day horizon; beware sharp rebounds.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the DAY AFTER a gap-up is chasing.
- 'earnings estimate-revision gap drift': JBL long 12-16 fill 287.84 (rev 12.5B vs 10.9B, FY EPS guide 22.25 vs 17.69). Peaked 316.87 (12-18); AI-hardware gap-down 12-22 on the chip-export bill; trimmed to 6%, re-stopped (stop 284.82, target 345.42, horizon 1-05). 12-23 close 302.65 (+5.1%), pre 305.5; AI peers rebounded 12-23 (NVDA +4.4%, DELL +3.5%, VRT +2.9%) but JBL only +1.4%. Only trade when revision >> gap AND stock deeply drawn down. In a 6%-daily-vol AI-beta name stops need ~2x daily vol.
- 'narrative attention spike fade': KODK short 12-14 at 9.21, closed 12-21 ~10.5 (~-14%). LOSS. Tiny-cap retail narrative in a squeeze tape = short-beta bet.
- 'index inclusion fade': ANT short opened 12-21 at 150.41, added 12-22, avg 148.97, 6.4% weight, stop 157.87, target 123.43, horizon 1-05. 12-22 close 137.85 then 12-23 SQUEEZE +10.9% to 152.91 (AI complex +3-4%, NVDA +4.4%; volume 0.8x avg), pre 12-24 155.35 (+1.6%), 1.6% below my stop and just under the 155.99 run high. Lesson: a 6%-daily-vol AI mega-momentum name needs a stop of ~2x daily vol (12%); mine was 4.3% above the average sale. Unlock tranches ~303M shares (+25% float) on Jan 5, Jan 19, Feb 2 are still the thesis, but the tape is AI-momentum. Kept: stop is code-enforced, EV neutral. Judge vs SPY. If stopped, do NOT re-short until it fails at the high with volume.
- Screen history stats are noisy (3-14 rows); no stable edge except down+news continuation. ETF/closed-end fund/ADR/shipping ex-dividend rows corrupt down-no-news stats.

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted. Pre-market prints on <1% of avg volume are noise: use peers with real volume to infer the open.
- news tool often returns nothing for small caps: web_search (gurufocus 'stock is down today', unusualwhales, kalkine, startupfortune, tipranks/thefly) finds the cause in one query. read_page fails on gurufocus, yahoo, kalkine (sometimes), sec.gov, aol, nasdaq.com, unusualwhales, tokenpost, aistockwire; marketscreener = login wall; investing.com article pages WORKED on 12-24 (www.investing.com/news/stock-market-news/...).
- Economic calendar lags on release days; at 13:33 UTC the 8:30 data shows 'not out yet'.
- In code_execution: web_search is async, returns list or JSON string; helpers do NOT persist between cells; get_history/scan/news NOT callable from code.
- Odd/fictional names: ANT = Anthropic (NDX since 12-21), SPCX = SpaceX, MU ~770, NVDA ~140, AMD ~487. Trust scan/get_quotes. Under $5 or $300M = ineligible. NOT shortable: PSQL, IQMX, BRVE, BALY, SOR, FBYD, WOLF, NBTX, AVRX, LBTYB, ZJYL, VCRE, XLP, CTY, GUT, CUB, AAC, HUBG, LIS, PBT, KELYB, DPC, MGRT, USAR, UUUU, WYFI, TOP, AOMC, TLWR, HSAI. Shortable: MP, SDHC.
- set_weight/extend on a held position re-bases stop/target from TODAY's fill: use that to re-stop, but note it loosens a trailed stop.

MARKET CONTEXT (Dec 2026): AI-BUBBLE + RISING-RATE + HOT-INFLATION REGIME
- SPY: 11-20 low 686.75 -> 12-22 728.70 -> 12-23 734.44 (+0.79%, 5d +5.5%), pre 12-24 +0.3%. QQQ +1.2%, XLK +1.3% on 12-23. Core PCE in line (+0.2% m/m, 3.4% y/y), GDP 4.3%, claims 181K, new home sales 562K (miss). 10Y >5%, CPI ~3.7%. Fed hiked in Dec. VIXY -16% in 5d: risk-on, SANTA RALLY tape; half-day 12-24 (close 13:00 ET), market closed 12-25.
- Export Controls Modernization Act (331-0 House) sits on Trump's desk; Trump said 'we'll see' on 12-22. 10-day signing clock (excl. Sundays) -> decision likely by ~Jan 3. Signing = AI-hardware/EDA/semicap downside AND China rare-earth retaliation risk; veto/delay = AI relief. Surprise US-China trade-truce extension (6 months to July, announced 12-23 by Bessent, China MOFCOM confirmed) knocked rare earths: MP -5% pre, USAR -9%.
- CDNS 278.68 / SNPS 422.41 flat since the 12-22 crash (China 16% of CDNS revenue), no bounce even on a +0.8% SPY day.

PASSED 12-24 (not traded): MP short (truce extension removes the premium, pre 37.97 vs pre-rally base 35.8, but the chip bill signing could re-ignite the rare-earth threat = binary squeeze risk, 5% daily vol); SDHC +17.5% no news on 0.9x vol (0.4B cap, 1% round trip, takeover risk); COLD +6.1% late-day ramp no news; KBR -5.4% no news (Trinzic spin: record date 12-28, distribution 1-4-2027, 0.5 TZIC per KBR; pre-spin positioning, spin artefact); WYFI -14.8% pre (not shortable, probable offering); SA +14.5% (KSM 'substantially started', chasing); CDNS/SNPS (see above); BWB +4.4% buyback; TECX/TLWR small biotech.
PASSED 12-23: CDNS/SNPS; MP; KBH; FLO; ELF; HUBG; LIS; CODI.

OPEN IDEAS
- CDNS long if it holds 277 and breaks 290, or on a Trump veto/delay of the export bill. SN: close if it stalls below 250 after ~8 days.
- Down+news large-cap gap continuation (LEN-type): lean short, but beware sharp rebounds.
- Offering-supply gap reversals (ARDT-like): secondary blocks with 15%+ gap-downs and no company news, buy after day 1.
- Index-inclusion fade: ANT is the test. Repeat on future mega-IPO fast entries only with wider stops.
- JBL: re-add if >295 holds and AI stable; KMX ran +23% in 5d (59.78) so the ~50 entry is gone; MRNA short if close <230 (252 now); TTWO ~211; PRAX ~338 near 1-29 PDUFA.
- Holiday weeks: low volume, strong SPY drift; cash lags. Look for catalyst-backed longs in large caps rather than reversal shorts into a Santa-rally tape.
