# Learnings log: one-time backlog review, 17 Nov to 2 Dec 2026 (16 days)

Research only. Past returns are not a forecast. Nothing here changes the rulebook, the routines or any verdict. Any rule change below is a **proposal for Vipul's yes or no**.
Written 2 Dec 2026, about 7:40 PM IST. One-time review, as Vipul approved. No recurring routine was created.

## The seven things to remember

1. **Verdicts held, but partly because the method is frozen.** Since 19 Nov, none of the 14 verdicts or pass counts has changed in 8 ledger runs. Before that there were 4 verdict changes in the first 3 days. A verdict that stays put is not the same as being right: the real test is the 1-year and 3-year forward check, and none is due yet.
2. **The thin margins are the real story.** BOI Mfg & Infra and Canara Robeco Infra clear mark 1 by only 0.012 and 0.013. ICICI Pru Mid Cap clears it by 0.006. Failing mark 1 would put each at 2 of 4, the same count as SBI PSU, our one drop candidate. BOI Mfg & Infra and Canara Infra ranged from 0.012 to 0.077 over the 16 days, so which funds are "on the line" changes with the day.
3. **Mark 2 (tail ratio) is the wobbliest mark.** 15 of 181 screened funds flipped mark 2 in 16 days, against 3, 2 and 0 for marks 3, 1 and 4. 77 of 181 funds sit between 1.20 and 1.30, right where the 1.25 line is.
4. **Calendar edges move numbers without news.** The first trading day of a month adds a one-day "month" (ICICI Pru Mid Cap 44.8% to 45.3%). A month finishing can lift a ratio (Invesco India Mid Cap 1.239 to 1.255 on 1 Dec). The 5-year start date rolling forward moved 5-year growth by up to 2 points in one day.
5. **Lagging NAVs are normal, not an accident.** SBI Focused or DSP Value was a trading day behind at 7 of the 9 recorded runs. The 7 to 11 AM rechecks sometimes catch up (SBI Focused's 1 Dec NAV appeared at 9:06 AM on 2 Dec) and sometimes don't (DSP Value stayed at 23 Nov all morning on 25 Nov). Each report already labels the NAV date.
6. **Primary documents beat aggregators.** Most of the figures we corrected came from a mixed or stale secondary source, or from our own wording: the Invesco Infra exit load, the Quant Large & Mid manager date, an SBI Focused rounding, and conflicting BOI Small Cap manager and return claims.
7. **Vipul's decision backlog is itself a risk.** Question A has been open since 19 Nov and the method has been frozen since 19 Nov, 8:30 PM IST. Four more decisions are waiting. The 8 Dec drop day is 6 days away.

## 1. Method learnings

### 1a. Which marks and margins wobble
Chart: [`charts/02-thin-margins-wobble.png`](charts/02-thin-margins-wobble.png) and [`charts/04-mark-2-sits-on-the-crowd.png`](charts/04-mark-2-sits-on-the-crowd.png).

| Item | What we saw | Why it moves | Plain reading |
|---|---|---|---|
| ICICI Pru Mid Cap, consistency score | 44.8% every run to 1 Dec, then 45.3% on 2 Dec. Tier Low to Medium, rank 10 to 8 | 1 Dec added a one-day "December" point, so one 3-year and one 5-year window were added and both beat the median | A real tier move from one day of data. It may reverse at month-end |
| BOI Mfg & Infra and Canara Infra, mark-1 skew margin | 0.075 on 18 Nov, 0.013 on 23 Nov, 0.055 on 25 Nov, 0.012 and 0.013 on 2 Dec | The category (thematic) median jumped from −0.32 to −0.26 on 23 Nov: with 36 funds the median sits between two middle funds with a wide gap. It moved again on 25 Nov | The funds barely changed. The yardstick moved |
| ICICI Pru Mid Cap, mark-1 margin | 0.006 to 0.015 all 16 days | Mid-cap median is only 0.006 away | The thinnest on the list. A 0.006 gap is smaller than rounding on the printed table (−0.85 vs −0.85) |
| Mark 2 line | Fixed at 1.25. The Nifty proxy's own ratio went 1.252 on 18 Nov to 1.280 on 1 Dec | November (+13.4%) entered the Nifty's best-10% months | With a live line, 4 of the 27 funds that pass 4 of 4 would drop to 3 of 4: BOI Small Cap, Invesco India Mid Cap, Axis Midcap and ICICI Pru Flexi Cap |
| BOI Small Cap, pillar C checks | 4/4, then 3/4 on 26 Nov (0.999 vs 1.00 line), then 4/4 on 1 Dec | One rally month moved capture a hair | The rating stayed Strong throughout. Checks flicker, ratings don't |
| Universe, funds at 4 of 4 | 23 on 18 Nov, 26 on 23 Nov, 23 on 25 Nov, 27 on 1 Dec | Mostly mark 2 flickers and November finishing | A "pass list" size is not a stable number |
| 5-year growth | SBI PSU +22.9% to +24.9% on 1 Dec, then +24.5% on 2 Dec. Nifty proxy +10.0% to +9.6% | The 5-year start date rolled from 25 Nov to 30 Nov 2021, when NAVs were 2 to 5% lower | Do not read a daily 5-year change as news |
| Mark 4 (Ulcer) | 0 of 181 funds flipped | Needs a long drawdown history to change | The steadiest mark |

**Partial-month effect:** the frozen method counts the month so far as a month. On the first trading day it is a one-day point. Recorded in the glossary on 2 Dec.
**Window-roll effect:** the 5-year and rolling windows shift one day each day, so cut-off dates add noise.

### 1b. Data lags, source blocks and missed days
Chart: [`charts/03-data-lags-and-gaps.png`](charts/03-data-lags-and-gaps.png).
- **NAV lags:** SBI Focused and DSP Value were one trading day behind the other 12 funds at 7 of the 9 recorded runs (never more than 1). Tables are labelled with each fund's own NAV date, and the 7 AM or later recheck brings the catch-up.
- **Market holiday:** 24 Nov (Guru Nanak Jayanti). The 25 Nov run found no equity NAV for 24 Nov and used 23 Nov.
- **Missed days:** 27 and 30 Nov (weekdays) had no run, so there are no ledger rows for them. 21 and 22 Nov were a weekend, no NAVs were missed. NAV history is rebuilt from the data each run, so the 1 Dec run reproduced all earlier figures. What was lost is the *day-by-day margin reading* on 27 and 30 Nov: we can't say whether any thin mark flipped in between. Day 1 (17 Nov) also started late: the 9 AM run did the work.
- **Blocked sources:** the Invesco factsheet and the Bandhan and Canara Robeco listing pages refuse the research download tool (a 403 error), though they open in a browser. I hit the same Invesco 403 today. So Invesco Infra's manager start date still isn't re-read from Invesco's own factsheet.
- **Source conflicts settled by going to the fund house:** SBI Healthcare manager (an aggregator was out of date; SBI factsheet gave Tanmaya Desai), BOI Small Cap expense ratio (0.42% base vs 0.82% total), BOI Small Cap manager start dates (AMFI sheet vs BOI's own notice). Still open: Bandhan AUM cites two sources, the BOI AUM date is 30 Oct in one place and 31 Oct in another, and Bandhan's page names two co-managers the AMFI list doesn't.

### 1c. Errors we made and corrected
| Date | What was wrong | Fix |
|---|---|---|
| 17 to 18 Nov | Day 1 used 13 Nov NAVs for SBI Focused and DSP Value | Moved to 16 Nov NAVs. SBI Focused 1-year went from 12.4% to 10.7% |
| 18 Nov | Day 1 scored on a 5-year window. Full-history v1.1 later gave different falls (SBI PSU worst fall −24.1% to −47.1%) | Not an error, but the two sets aren't comparable. Logged |
| 19 Nov | "Growth-to-fall ratio" wording didn't match the brief | Reworded. No delivered figure changed |
| 19 Nov, 8:45 PM | Quant Large & Mid history start was 2020 (an earlier manager). The rule says the lead manager's start | Corrected to Feb 2025. Tier unchanged. Proposal A count 10 to 11 of 14 |
| 23 Nov | SBI Focused Top-2 share 71%. It was rounded twice (70.498 to 70.5 to 71) | Corrected to 70% |
| 25 Nov, 11:58 AM | Invesco India Infra exit load misstated | Now: 1% within 1 year, only on units above the first 10%. No figure, verdict or mark changed |
| 26 Nov | Another agent's BOI Small Cap claims: wrong first manager, a first-era return of 38.9% (we got 30.3%), mixed peer sets for rank | Corrected from BOI's own factsheets. Our Day 1 report already named Khandelwal |
| 1 and 2 Dec | SBI Healthcare expense ratio "0.98%" in the card vs "1.00%" in our change record | Both end at 0.95%. Flagged, not yet reconciled |
| 17 Nov | The Quant SEBI front-running probe was "remembered, not sourced" | Later checked against sebi.gov.in. No final order. Hold stays |

**Lessons:** (i) keep one source per fact in the change log; (ii) never put a "from memory" claim in a verdict; (iii) a fix is not done until the report, the card and the change log all carry it.

### 1d. Proposals from this section (for Vipul's approval only, nothing applied)
- **R1. Completed months only.** Compute rolling windows and category medians on finished months, and show the month-so-far as a side note. Would stop the one-day flips. A method change, so a v1.x number and a "provisional" tag.
- **R2. "On the line" label.** Next to any mark with a margin under a set size (say 0.02 on skew, 0.01 on tail ratio), print "on the line" plus the range seen so far. Display only.
- **R3. Live Nifty line for mark 2.** Already open as Proposal B. This review adds evidence: 15 of 181 funds flip on it, and 4 of the 27 would lose a pass.
- **R4. Before 8 Dec**, show each fund's margin and its 16-day range beside the drop call, so a rounding-size gap isn't the deciding fact.

## 2. Calls that held vs flipped
Chart: [`charts/01-calls-held-vs-flipped.png`](charts/01-calls-held-vs-flipped.png).

- **Held, 19 Nov to 2 Dec (8 ledger runs):** all 14 verdicts, all 14 pass counts, all ranks except three on 2 Dec (ICICI Pru Mid Cap 10 to 8, SBI Focused 8 to 9, ICICI Pru Focused 9 to 10).
- **Flipped, 17 to 19 Nov (4 changes):** SBI PSU Watch to Drop candidate (2 of 4 on the full-history marks); BOI Mfg & Infra Watch to Keep; DSP Value Watch to Keep on 18 Nov, then back to Watch on 19 Nov when rulebook v1.0 made its tail protection "unverified" (no real fall yet under the new manager). DSP Value flipped twice in two days, and both were method changes, not new data.
- **Day 1 ranking vs now:** Day 1's tail score ranked SBI PSU #1 and Quant Infra #2 of 181. A day later SBI PSU was the drop candidate and Quant Infra was on governance hold. Lesson: a tail score alone picks funds that fall hard. The survival and unstressed rules (v1.1 and rulebook v1.0) did their job.
- **Tier changes (3):** ABSL PSU and Invesco Infra Medium to Low on 20 Nov (driver-map red flags, single theme); ICICI Pru Mid Cap Low to Medium on 2 Dec (the one-day December point). The first two came from sourced evidence. The third is fragile.
- **Report length grew:** about 11 KB on 17 Nov, 27 on 18 Nov, 34 on 19 Nov, 41 on 20 Nov, 59 and 57 KB on 1 and 2 Dec. See section 5.

## 3. Ideas from the wider financial world (ideas, not rules)
Every row is an **idea** for Vipul to consider, not a rule and not a change. Sources are cited by publication.

| # | Idea | What the source says | How it might help us |
|---|---|---|---|
| 1 | **Martin ratio (Ulcer Performance Index)** as a shadow column | Peter Martin and Byron McCann introduced the Ulcer Index in *The Investor's Guide to Fidelity Funds* (1989). The Martin ratio is excess return divided by the Ulcer Index. [Tango Tools: Ulcer Index and UPI](https://www.tangotools.com/ui/ui.htm) | We already use Ulcer for mark 4. This adds "return per unit of pain" |
| 2 | **Omega ratio** | Keating and Shadwick (*Journal of Performance Measurement*, 2002): gains vs losses against a chosen threshold, using the whole distribution including fat tails. [Keating & Shadwick, A Universal Performance Measure](http://www.performance-measurement.org/KeatingShadwick2002a.pdf) | A fat-tail-aware check beside skew and tail ratio. The threshold you pick changes the answer, so show a few |
| 3 | **Capture ratios** | Morningstar: use up- and down-capture together, compare in the same category, over periods with both rallies and falls. [Morningstar: Upside Capture Ratio](https://www.morningstar.com/investing-terms/upside-capture-ratio) | Matches our mark 3. Show the capture ratio over rolling 3-year windows, not only the full period |
| 4 | **Fat tails and exposure (Taleb)** | Taleb's *Statistical Consequences of Fat Tails* argues the payoff (exposure) matters more than predicting outcomes. [Taleb, arXiv 2001.10488](https://arxiv.org/abs/2001.10488). The barbell idea, a very safe part plus a small high-upside part and little in the middle, is from his book *Antifragile* (2012) | The barbell is a portfolio question for Vipul and his human adviser, not a fund-by-fund rule. Our marks look at one fund at a time |
| 5 | **Few big winners drive results** | Bessembinder (*Journal of Financial Economics*, 2018): about 4% of US stocks created all net stock-market wealth. [Bessembinder, Do stocks outperform Treasury bills?](https://www.sciencedirect.com/science/article/abs/pii/S0304405X18301521) | Our fund growth also comes from a few huge years (SBI Healthcare 86% of 2021 to 25 growth from its best two years). Check whether a fund's right tail came from one or two stocks |
| 6 | **Survivorship bias** | S&P SPIVA India, mid-year 2026: only 74.3% of funds alive 10 years ago survive, so the quartile figures flatter active funds. [S&P Dow Jones Indices: SPIVA India Scorecard, mid-year 2026](https://www.spglobal.com/spdji/en/documents/spiva/spiva-india-scorecard-mid-year-2026.pdf) | Our 181-fund screen only holds funds with 5+ years that are alive today, so scores flatter. Keep a list of funds that merged or closed, and tag post-2020 launches |
| 7 | **Persistence is mostly momentum and cost** | Carhart (*Journal of Finance*, 1997): after common factors and expenses, persistence is mostly explained away. The one persistent group is the worst funds. [Carhart, On Persistence in Mutual Fund Performance](https://onlinelibrary.wiley.com/doi/full/10.1111/j.1540-6261.1997.tb03808.x) | Good for "avoid", weaker for "pick". Treat 1-year strength with suspicion, and keep the 1-year and 3-year forward check as the test |
| 8 | **Luck vs skill** | Fama and French (*Journal of Finance*, 2010): after costs few US funds cover their fees; before costs, the extreme tails show both skilled and unskilled managers. [Fama & French, Luck versus Skill](https://onlinelibrary.wiley.com/doi/10.1111/j.1540-6261.2010.01598.x) | 27 of 181 pass 4 of 4. Expect some to be luck. Only the forward check can separate them |
| 9 | **Backtest overfitting** | Bailey, Borwein, López de Prado and Zhu (*Notices of the AMS*, 2014): trying many rule settings on short history makes a good-looking result likely even with no real skill. [Bailey et al., Pseudo-Mathematics and Financial Charlatanism](https://www.ams.org/notices/201405/rnoti-p458.pdf) | We have already tried v1.0, v1.1 and Proposals A to D on about 5 years of data. Keep a count of rule variants tried and keep the freeze until forward data arrives |
| 10 | **Fund size erodes returns, most in small-cap funds** | Chen, Hong, Huang and Kubik (*American Economic Review*, 2004). [Chen et al., Does Fund Size Erode Mutual Fund Performance?](https://www.aeaweb.org/articles?id=10.1257/0002828043052277) | BOI Small Cap's size rose from ₹1,517 Cr (Sep 2024) to ₹3,685 Cr (Oct 2026), about ₹1,900 Cr of it new money. Bandhan Small Cap is ₹35,204 Cr. Add "size growth in 2 years" to pillar D |
| 11 | **Costs predict success** | Morningstar's US study: the cheapest fifth of equity funds had a 62% success rate against 20% for the dearest fifth. [Morningstar: Fund Fees Predict Future Success or Failure](https://www.morningstar.com/funds/fund-fees-predict-future-success-or-failure) | All 14 are Direct plans. Show each fund's expense rank inside its category |
| 12 | **Manager tenure is context, not a score** | Morningstar: tenure alone is not a reliable predictor, and managers who switch firms often add return in the first 3 years, fading by year 5. [Morningstar: Fund Managers Switching Firms, Should You Tag Along?](https://assets.contentstack.io/v3/assets/blt4eb669caa7dc65b2/bltdaffd908bdd8439f/fund-managers-switching-firms.pdf). Chevalier and Ellison (*Journal of Finance*, 1999) link manager traits to returns. [Chevalier & Ellison, Are Some Mutual Fund Managers Better Than Others?](https://onlinelibrary.wiley.com/doi/10.1111/0022-1082.00130) | Keep tenure as a flag (we do), and add the team and the succession plan. This fits Question A on what "current manager" means |

## 4. New-fund scan (outside our 14)
The 2 Dec screen has 27 funds at 4 of 4, 14 of them with history before the 2020 crash (the rest launched later and only look good on a shorter record). Of the 14 not on our list and with full history, I looked at two properly. Direct Growth NAVs from AMFI via api.mfapi.in, to 1 Dec 2026. These are screen results under the frozen v1.1 method, not verdicts.

### 4a. Invesco India Mid Cap (120403)
Chart: [`charts/05-new-fund-invesco-india-mid-cap.png`](charts/05-new-fund-invesco-india-mid-cap.png). Pattern: grows like our ICICI Pru Mid Cap but with shallower falls.
- **Marks:** 4 of 4 for two runs (1 and 2 Dec), 3 of 4 before. Skew −0.69 vs mid-cap median −0.85. Tail ratio **1.255**, which is 0.005 over the fixed line and 0.025 *under* the Nifty proxy's live reading of 1.280. Ulcer 7.4 vs 8.7. Capture vs the Nifty 1.19 up and 0.77 down.
- **Falls:** worst fall −34.1% (Nifty −38.4%, ICICI Pru Mid Cap −44.0%). Recovered in 260 days from the 2020 peak. Worst 12 months −19.2%. History from 2013, so it has been tested by a real fall.
- **Growth:** 5-year +20.6% a year, 3-year +23.2%, 1-year +12.8%. Only one negative calendar year (2018, −3.6%). Best 12 months +100%.
- **Weak spots:** (i) the tail ratio only passes on the fixed line; (ii) size is large for a mid cap, ₹15,831 Cr on 31 Oct 2026; (iii) lead manager Aditya Khemani since 9 Nov 2023, about 3 years, so confidence would be capped at Medium (under 5 years of matched history). Invesco added Deepak Gupta on 1 Oct 2026 for arbitrage and derivatives only. (ii) and (iii) come from a web summary of Invesco's Oct 2026 factsheet: the PDF itself returned 403 to me, so **not yet confirmed from the factsheet**.
- **Human side not yet done:** no search yet for the manager's public talks, writing or contact points.

### 4b. ICICI Pru Value Fund (120323)
Chart: [`charts/06-new-fund-icici-pru-value.png`](charts/06-new-fund-icici-pru-value.png). Pattern: a comfortable pass, not a thin one, but a long wait to recover.
- **Marks:** 4 of 4 and not close to the lines. Skew −0.16 vs value-fund median −0.60. Tail ratio **1.463**, well over both the fixed and live lines. Ulcer 6.6 vs 8.0. Capture vs the Nifty 0.99 up and 0.66 down.
- **Falls:** worst fall −36.7% (Nifty −38.4%). It stayed under water for 790 days (Sep 2018 to Nov 2020). Worst 12 months −27.3%, 2 points worse than the Nifty's −25.4%.
- **Growth:** 5-year +16.2% a year, 3-year +12.9%, but 1-year −1.1% and 2026 so far −1.4%. Best 12 months +98%.
- **Context (ICICI Pru factsheet, Oct 2026, read directly):** managers Sankaran Naren and Dharmesh Kakkad since Jan 2021 and Masoomi Jhurmarvala since Nov 2024; closing size **₹57,760 Cr** on 31 Oct 2026; Direct base expense ratio 0.80%. A very large fund, which matters under idea 10. Lead tenure is about 5.9 years, enough to clear the 5-year cap.
- **Weak spots:** very large; weak last year; a long recovery in 2018 to 2020.

### 4c. Also checked, no chart
- **Axis Midcap (120505):** 4 of 4 with tail ratio 1.269, so it would fail a live Nifty line. 5-year +13.9%. Falls shallowest of the three mid-cap funds (−29.4%). Not pursued.
- **Not looked at:** Quant Mid Cap and Quant Focused (4 of 4, but the same Quant governance flag as our two Quant funds); Nippon US Equity Opportunities (a US-equity fund, so a rupee and US-market story, not the mandate); and the post-2020 launches (Business Cycle, Special Opportunities, Flexi Cap and others), which are all capped at Low until they meet a real fall.

## 5. Working-with-Vipul learnings
- **Simple, instantly digestible.** He lands on the one-line verdict and the short list of funds first. Reports grew from 11 KB to 57 KB in 16 days, and every new section so far (managers, factsheet links) was his ask. *Idea:* a 10-line front page above the full report. This needs his yes because it is a format change.
- **He asks doubts about what he sees.** "Is it fake data?" about manager names, "do you learn from the reports?" about the public repo. Answer plainly, show the source, and say what is sourced and what isn't. Put a source link beside every new kind of data.
- **Judgement calls come with options, and nothing moves without his words.** The current list: Question A, Proposal D, Invesco India Mid Cap, Proposal B, and the skin-in-the-game proposal. *Idea:* one single-page "decisions waiting" sheet with a pick-one per line.
- **Zero communication gaps.** When a method, format or glossary change happens, tell the affected teammates at once. This has held on every change in the change log. Keep doing it.
- **The human side of fund managers matters to him.** He asked for "who runs it", factsheet links, and where managers write or speak. That belongs in every new-fund look, not only in the scrapbook. The scrapbook stays private.
- **He wants me to grow, not stand still.** He asked for a "learnings" habit and for outside-world ideas. This log is the first. The only recurring part would be a Sunday review, and he chose a one-time review for now.
- **He decides faster on a short menu than on a long report.** The menu below is built that way.

## 6. Question menu for Vipul (pick any)
1. **Look deeper at Invesco India Mid Cap:** confirm the size and manager from the factsheet, and do the manager's human-side search.
2. **Invesco India Mid Cap, add now, wait a week, or leave out?** (The existing option. This review adds: it only passes on the fixed 1.25 line.)
3. **Look deeper at ICICI Pru Value Fund:** manager team and fund size.
4. **Settle Question A** (what "current manager" means). It lets the method unfreeze and a clean rerun happen.
5. **Proposal R1:** compute on finished months only, so one December day can't flip a tier.
6. **Proposals R2 and R4:** print an "on the line" label, and each fund's 16-day margin range, beside the 8 Dec drop calls.
7. **Proposal R3:** switch mark 2 to a live Nifty line (4 of 27 would lose a pass, including BOI Small Cap's 4 of 4).
8. **Add shadow-only columns** (Martin ratio, Omega) in a sandbox. Nothing scored, nothing published.

## Method notes and sources used
- Read from the store: daily/2026-11-17 to 2026-12-02 reports (not the sizing files), changes.md, watchlist.md, rulebook.md, glossary.md, data/ledger.csv, data/*-metrics.json (9 runs), research/ notes. No scrapbook, no sizing, no private files were read.
- Charts: matplotlib, built from the metrics files and AMFI NAVs (api.mfapi.in). Chart 3's lag rows use trading days (24 Nov was a holiday).
- ICICI Pru Value Fund and Invesco India Mid Cap figures are my own recomputation on the same monthly method, cross-checked against the 2 Dec screen values (skew, tail ratio, Ulcer, falls match).
- Limits: 16 days is far too short to judge a method. Everything above is about process and stability, not about which fund will do well.
