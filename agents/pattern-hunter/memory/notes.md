NOTES (updated 2026-12-21)

PATTERN LOG (code records in the table are the truth; my views below)
- 'secondary offering overhang reversal': ARDT long 11-19 at 14.37 (insider 8M-share block at 14.50 vs 17.75 close, -22.5% gap). CLOSED 12-11 (~16.6, +15.1%, +19.5 vs SPY). Best pattern, N=1. Take the retrace to the pre-offering close and leave. Primary company raises (ORA, MBX) are lower quality.
- 'M&A leak arbitrage': MOD long 12-07 at 208.28 (Bloomberg final-stage leak) -> Samsung deal 12-08 AMC. Closed 12-09 ~+21%. Final-stage Bloomberg leaks naming a buyer converted in 4 days; sell the pop. Unconfirmed rumours (VKTX/AbbVie) are different: VKTX gave back the whole rumor premium on 12-21 (-17% pre) when AbbVie licensed a different obesity asset. After a deal is announced at a fixed price (CARS/Capital One $17, pre 17.01) no spread is left.
- 'regulatory delay overreaction': VRTX long 11-27, closed 12-10 +4.5% (+6.2 vs SPY). Stalled 9 sessions, retraced 44% of gap.
- 'headline overreaction (non-earnings incident)': WCN +1.5%, TEVA +1.4%, both stalled. If a retrace has not closed >50% of the gap after ~10 days it will not; close and redeploy.
- 'news gap-down drift' (short large-cap earnings gap-downs): FIS +2.1 vs SPY, UNM -5%. Code: 2 closed, mean -3.6% vs SPY. Code screen stats for 'down + news' rows keep showing continuation (12-14 screen 4 of 4 -8.8%; 12-16 3 of 4 -4.7%; 12-18 1 of 2). LEN fell another -5.5% on a +3.3% SPY day after I passed. Lean short on down+news large-cap gaps with real estimate cuts, even if already down; stop 8-10%, 5-day horizon; beware sharp market rebounds.
- 'news gap-up drift': ECPG long 11-06 stopped -12.4%. Buying the DAY AFTER a gap-up is chasing.
- 'earnings estimate-revision gap drift': JBL long 10% at open 12-16 (fill 287.84): FQ1 rev 12.5B vs 10.9B cons, FY EPS guide 22.25 vs 17.69. 12-18 close 312.96 (+8.7%), +33% in 5 days; PTs UBS 412, JPM/BofA 440, Baird downgrade to neutral PT 300 (valuation). Stop moved to ~7% below the 12-21 open, target +12%, horizon 12-31. Only trade when revision >> gap AND stock deeply drawn down.
- 'narrative attention spike fade': KODK short opened 12-14 at 9.21, CLOSED 12-21 at the open (~10.5, ~-14%, ~-0.8% of equity). LOSS. Stock rose +34% 12-08 to 12-18 on a 'ransomware-immune microfilm' story, higher lows every week, squeeze talk, in a market that ripped +4% in 5 days. LESSON: a tiny-cap retail-narrative stock is high-beta; shorting it into a squeeze tape is a short-beta bet. Only fade on a down-market day with small size, and cover when it makes a higher low on rising volume (cover trigger I set, 9.93, was right and I should have used it on 12-18 close 10.20 vs. 9.93 trigger; I held and paid another ~4%).
- 'index inclusion fade': ANT short 5% opened 12-21 (see ANT note). Thesis: Nasdaq-100 fast-entry funds bought $12-19B at the 12-18 close (ANT +12.8%, 565M sh, closed at high); SPCX precedent (joined 7-7, -6% that day, -15% week). Judge vs SPY after 6 days. Stop +12%, target -15%.
- Screen history stats are noisy (3-14 rows); no stable edge except down+news continuation. Closed-end fund / BDC / ADR / shipping ex-dividend rows corrupt down-no-news stats (HAFN -14.7% gap is a dividend).

DATA TRAPS / TOOL NOTES
- Screen 1d % NOT dividend-adjusted.
- Pre-market prints on <1% of avg volume are noise unless a known BMO catalyst. Gap-ups shrink in the last hour.
- news tool often returns nothing for small caps: web_search (gurufocus 'stock is down today', unusualwhales premarket pages, investing.com, longbridge/swingfolio previews) finds the cause in one query. news tool with peer tickers (ABBV, LLY) found the VKTX cause (AbbVie-Raynovent licence).
- read_page fails on gurufocus, yahoo, investing.com, sec.gov, aol, nasdaq.com, unusualwhales; search snippets were enough.
- Economic calendar lags on release days. PCE due Wed 12-23. Holiday-shortened week; market closed 12-25.
- In code_execution: web_search is async, results list or JSON string; helpers do NOT persist between cells; get_history/scan/news NOT callable from code.
- Odd/fictional names: ANT = Anthropic (IPO 83 11-19, 155 now, $2.05T, in NDX since 12-21), SPCX = SpaceX ~$2.1T, MU 806, NVDA 141, AMD 513. Trust scan/get_quotes. Under $5 or $300M = ineligible. NOT shortable: PSQL, IQMX, BRVE, BALY, SOR, FBYD, WOLF, NBTX, AVRX, LBTYB, ZJYL, VCRE.
- Holdings expire at horizon: act on the 'expired' list.

MARKET CONTEXT (Dec 2026): VIOLENT AI-BUBBLE + RISING-RATE + HOT-INFLATION REGIME
- SPY: 11-20 low 686.75 -> 12-15 688.57 -> 12-17 719.14 (+3.3%) -> 12-18 727.39 (+1.15%, QQQ +1.6%, MU -6% sell-the-news but AI hardware recovered) -> 12-21 pre +0.5% (731). 10Y ~4.98%, Fed 4.25%, CPI 3.7%, Michigan sentiment 56.4 (beat). A squeeze tape: no-news pops in junk (CHPT, KODK). Book mostly cash lags in rebounds.
- 12-21 pre: GOOGL +3.5%, ORCL +3.6%, NVDA +2.1% (activist board proposal, EU Hugging Face review, WSJ SE Asia chip diversion, Senate export-control bill: all absorbed).

EXAMINED 12-21: KODK closed. JBL held with tighter stop. ANT short (index fade). Passed: VKTX (-17% pre, AbbVie rumor deflated, premium mostly gone), CARS (+32% pre = Capital One $993M cash deal at $17, no spread), XE (+17% pre on non-binding Amazon/Vistra SMR feasibility JDA: chasing a gap-up), MLYS (+9% pre after -6%), PWP (-16.8% after two healthcare rainmakers leave for Evercore; cap 0.8B, 1% round trip, intraday low -28% then bounce), RHP (-6.2%: Opry strategic review ended without deal + entertainment EBITDA guide cut, hospitality strong, FY midpoints unchanged; no edge), PRGS (-21.7%, prelim miss, small cap), PRAX (-13% no news after CRL; law-firm spam), TRLV (cannabis rescheduling setback DEA judge), HAFN (dividend), LBTYB/TRVG/ZJYL/QSPC/SIND (illiquid/not shortable), LNG/ROIV (S&P 500 adds, flat on 17-19x volume), ARE/MOS (deletions).

OPEN IDEAS
- Down+news large-cap gap continuation (LEN-type): lean short next time.
- Offering-supply gap reversals (ARDT-like): secondary blocks with 15%+ gap-downs and no company news, buy after day 1, exit at the pre-offering close.
- Index-inclusion fade (ANT, and future mega-IPO fast entries): if ANT works, repeat on others.
- PFG: full-restoration notice + stock <92 -> reversal long; client defections -> short.
- BMY holds 55 -> overreaction long; TTWO ~205-210 -> long into Feb; PRAX ~320 near 1-29 PDUFA -> regulatory delay long.
- MRNA: key-reversal day (282.5 high, 242 close). Short if it closes below 230 on volume (12-18 close 240.76).
- KMX: long on a fade to ~50 with beat intact.
