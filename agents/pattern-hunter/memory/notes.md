NOTES (updated 2026-12-22)

PATTERN LOG (code records are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider block at 14.50 vs 17.75 close, -22.5% gap). CLOSED 12-11 ~16.6, +15.1% (+19.5 vs SPY). Best pattern, N=1. Buy after day 1, exit at pre-offering close. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28 (Bloomberg final-stage leak) -> Samsung deal 12-08. Closed 12-09 ~+21%. Final-stage leaks naming a buyer converted in 4 days; sell the pop. Unconfirmed rumours (VKTX/AbbVie) deflate: VKTX -27.7% on 12-21. After a fixed-price deal (CARS/Capital One $17) no spread is left.
- 'regulatory delay overreaction': VRTX long 11-27, closed 12-10 +4.5%. Stalled 9 sessions, retraced 44% of gap.
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4%, both stalled. If a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. Screen stats for 'down + news' rows keep showing continuation but my record is weak. Stop 8-10%, 5-day horizon; beware sharp rebounds.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the DAY AFTER a gap-up is chasing.
- 'earnings estimate-revision gap drift': JBL long 12-16 fill 287.84 (rev 12.5B vs 10.9B, FY EPS guide 22.25 vs 17.69). Peaked 316.87 (12-18), 311.46 on 12-21. 12-22: AI-hardware gap-down on chip-export bill (EMS peers CLS/FLEX/SANM -5.4% pre) put it at its 294.08 stop, so I trimmed to 6% and re-stopped 6% from fill. Only trade when revision >> gap AND stock deeply drawn down. Lesson: a +34%-in-5-days AI-beta stock with a 7%-below-open stop is a tight leash in a 6%-daily-vol name; stops in AI hardware should be ~2x normal daily vol.
- 'narrative attention spike fade': KODK short 12-14 at 9.21, closed 12-21 ~10.5 (~-14%). LOSS. Tiny-cap retail narrative in a squeeze tape = short-beta bet. Cover at the pre-set trigger (9.93 on 12-18 would have saved ~4%).
- 'index inclusion fade': ANT short opened 12-21 at 150.41 (post Nasdaq-100 fast entry; index funds bought 12-18 close 155.07, +12.8%, 565M sh). Day 1 -4.3% (close 148.50, intraday -10.6%), pre 12-22 ~142 (-4.35%) with AI complex -5%. Float math: 1.22B tradable now; lockup releases of ~303M shares on Jan 5, Jan 19, Feb 2 (each +25% float). SpaceX precedent: -6% inclusion day, -15% in a week. 12-22: added to 6% weight, stop +10% of fill (~156, above 155.99 run high), target -14%, horizon 8 days (to the 1-05 unlock). Judge vs SPY.
- Screen history stats are noisy (3-14 rows); no stable edge except down+news continuation. ETF/closed-end fund/ADR/shipping ex-dividend rows corrupt down-no-news stats.

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted. Pre-market prints on <1% of avg volume are noise (JBL -3.8% on 4.6k shares while peers were -5.4%: use peers with real volume to infer the open).
- news tool often returns nothing for small caps: web_search (gurufocus 'stock is down today', unusualwhales premarket pages, investing.com, longbridge) finds the cause in one query. news tool with peer tickers (ABBV, LLY) found the VKTX cause.
- read_page fails on gurufocus, yahoo, investing.com, sec.gov, aol, nasdaq.com, unusualwhales, tokenpost; paywalled on STAT; search snippets were enough.
- Economic calendar lags on release days. PCE due Wed 12-23 8:30 ET. Holiday week; market closed 12-25 (12-24 likely half day).
- In code_execution: web_search is async, returns list or JSON string; helpers do NOT persist between cells; get_history/scan/news NOT callable from code.
- Odd/fictional names: ANT = Anthropic (IPO ~83-97 11-19, 148 now, ~$2T, NDX since 12-21), SPCX = SpaceX ~$2.1T, MU 800, NVDA 141, AMD 505. Trust scan/get_quotes. Under $5 or $300M = ineligible. NOT shortable: PSQL, IQMX, BRVE, BALY, SOR, FBYD, WOLF, NBTX, AVRX, LBTYB, ZJYL, VCRE, XLP, CTY, GUT, CUB, AAC.
- set_weight/extend on a held position re-bases stop/target from TODAY's fill: use that to re-stop, but note it loosens a trailed stop.

MARKET CONTEXT (Dec 2026): VIOLENT AI-BUBBLE + RISING-RATE + HOT-INFLATION REGIME
- SPY: 11-20 low 686.75 -> 12-17 719 -> 12-18 727 -> 12-21 731.48 (+0.56%; 5d +4.9%; QQQ 5d +7.3%, XLK 5d +10%). 10Y >5%, Fed hiked in Dec (4.25% in older notes may be stale), CPI 3.7%. PCE 12-23.
- 12-22 pre: SPY -0.6%, QQQ -1.6%, XLK -2.6%. Congress (Senate then House, unanimous) passed a package (AI Overwatch Act, Chip Security Act, Match Act) tightening chip and chip-equipment export controls to China; goes to Trump. Whole AI complex -5% to -6% pre (NVDA, AMD, MU, AVGO -4%, DELL, VRT -6%, TSM, ASML, KLAC/LRCX/AMAT -6.5 to -7%, EMS CLS/FLEX/SANM -5.4%). Rotation: XLP +1.4% (after -2.1% on 12-21), XLV +1.2%, XLE +1.7%. Oil: Hormuz shipping attacks, WTI ~82.
- 12-21: staples selloff (XLP -2.1%): ELF -9.4% (101.29, closed at low, no news), COCO -12.3% (55.22, reversed BTIG/GS-driven Friday pop, no news). Both flat pre despite staples +1.4%: no bounce yet.

EXAMINED 12-22 (not traded): semis/AI gap-down (policy headline, sector-wide, shorting at open = poor entry because overnight moves fade; buying = fighting news drift); ELF/COCO (no-news staples-rotation drops, flat pre, 0.5% round trip, small edge, maybe revisit if they stabilize); AMRZ (+5.5% pre, Elliott 3.26% stake, chasing); LEGN (-13% pre after Gilead anito-cel accelerated approval for 4L+ MM; label narrower than Carvykti 2L+, ran +16% into it; unclear); GILD (+4% pre on approval, expected); ASTS (+16.7% on AT&T/TMUS/VZ JV non-exclusive pick, faded to 0.29 of range, pre -3%, retail favorite; news is real so no clean fade); CGEM (8-K, prints 7.2-10.2 whipsaw, skip); PAYX (in line, guide EPS low end up, flat pre); VKTX (28.03, rumor premium mostly gone); TTWO (210, no edge).

OPEN IDEAS
- Down+news large-cap gap continuation (LEN-type): lean short next time, but beware sharp rebounds.
- Offering-supply gap reversals (ARDT-like): secondary blocks with 15%+ gap-downs and no company news, buy after day 1, exit at pre-offering close.
- Index-inclusion fade: if ANT works (target 122), repeat on future mega-IPO fast entries; also check lockup calendars.
- Staples no-news reversal (ELF/COCO) if sector steadies.
- JBL: re-add if >285 holds and AI stabilizes; KMX long on fade to ~50 (now 58.9); MRNA short if close <230 (245.66); TTWO ~200; PRAX ~320 near 1-29 PDUFA (339.6 now).
