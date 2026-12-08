# 3rd place: Second Foundation Quant Hackathon 2026

![Team Meow with the 3rd place board](images/team_3rd_place.jpg)

**Team Meow:** Denys Kot, Denis Gorbunov, Alisa Skulakova, Vazgen Arutyunyan
**Result:** 3rd place out of 21 teams, about **+€7.2M** simulated P&L
**Format:** one night (about 11 hours) of live algorithmic trading in a simulated European electricity market

This repository is a write-up of how we competed: the task, the main decisions we made, and the evidence behind each one. The trading code stays private.

---

## The task

Second Foundation (a proprietary energy trading firm) ran a live trading game:

- Every simulated day has a **day-ahead auction** with 24 hourly products. Producers and consumers send buy and sell orders, and the auction sets the clearing price.
- Teams trade as **speculators**. A position earns `(settlement price − day-ahead price) × MW` for a buy, and the opposite for a sell. So the job is to predict the **spread** between the auction price and the price that is realised later.
- Before each auction we got the gate outlook: four providers' forecasts of load, wind and solar, plus announced thermal capacity. We also got two years of history (2023–2024) and the results of the earlier days of the game.
- **One simulated day = one minute of real time** at the start, and rounds got faster through the night. The game covered about 3.5 simulated years in roughly 1,400 rounds.
- The position limit per product rose during the night: **20 MW → 60 MW → 180 MW**. With 21 teams trading the same auction, our own orders and the other teams' orders moved both prices.

The bot had to send a valid book every round, with no manual step, all night.

---

## How we worked

We split the work on purpose from the first minute:

- **One live book.** Only one process may submit for the team, so exactly one strategy traded at any time. Every older strategy stayed ready as a tested rollback.
- **A replay harness before any model work.** We built a tool that replays a candidate strategy on the 2024 holdout and on every finished live day. We checked it against the bot's real results: on the first 21 live days the replay gave **€72,991** and the live bot earned **€72,951**. After that, every decision was made on replay numbers, never on intuition.
- **A clear bar for promotion.** A candidate went live only if it beat the current book on recent live days and was not worse on the holdout. We judged it on t-statistics, the worst day, and paired daily comparisons.
- **Research split by question, not by model.** One person worked on the hidden market rules, one on fundamentals and forecast errors, one on other teams' behaviour and sizing, one on infrastructure and risk.
- **A live risk monitor.** It compared live P&L with the replay's expectation every round and raised an alert at |z| > 2. It also flagged missed rounds and fallback books.

---

## The decisions, in order

### 1. Start with a fast, honest baseline: gradient boosting on history
In the first 30 minutes we put simple rules live (side by hour, then side by month × hour). Then we moved to a **gradient-boosting model** of the spread, built on forecast features. On the 2024 holdout it beat the rules (**+€38.4k vs +€30.0k** at 1 MW). Its purpose was a working bot plus a benchmark that later ideas had to beat.

### 2. Measure live skill and drop the model when it isn't there
After the first live days we checked the model against what the market actually paid. The live mean spread was **+33.5 €/MWh**, against **−1.3** in history. The market with 21 teams in it behaved differently from the history, which had no teams. The model's live correlation with the spread was **0.011**. We concluded that the history-trained edge did not transfer, and switched to an adaptive rule fitted on live days. It beat the model both on the holdout (+€647k vs +€494k) and on live days (+€141k vs +€75k).

### 3. Size is a decision of its own
Our rank fell from 4th to 13th while our side calls were fine. Leaderboard arithmetic showed why: the leaders traded at the full limit, while our book averaged 7.5 MW out of 20. We moved to full size and treated sizing as a separate problem from direction from then on.

### 4. Make live trading match the replay exactly
Live P&L ran below the replay (−€37.1k live vs −€8.2k replay on the same days). We traced it to a data-timing bug: the bot traded day D with data that ended on D−2 instead of D−1. After the fix, live and replay matched (**+€267k live vs +€268k replay** over 20 days). From then on, any gap between the two counted as an alert, not as noise.

### 5. Reverse-engineer the market instead of guessing it
Better predictors had stopped helping, so we studied the market's rules:
- The **day-ahead price** comes from a bottom-up supply curve, which we rebuilt exactly.
- The **settlement price** follows a rule we reconstructed with a **99.8% match** (R² 0.97, no fitting).
- A public results page showed every team's daily P&L. From it we recovered the other teams' implied books and built a "what the leaders do" signal (hit rate 0.61).
- Explicit "stop" decision: twelve model variants in two hours did not beat the live blend, so we stopped varying the predictor. The analysis showed that the sign of the day and the position size held most of the possible profit, not the hourly shape.

### 6. Treat our own size as a risk before the limits rise
We measured that the other teams' orders moved prices with ours (correlation 0.67, slope about **−19.5 €/MWh per GW**). A simple projection said that scaling the current book to 180 MW would turn profit into a **loss of about €3.3M**. So we:
- put our own price impact (**0.018 €/MWh per MW**) into every replay and every sizing rule;
- built a market simulator to test strategies at 60, 120 and 180 MW under different crowd behaviours;
- raised size step by step (40 → 60 MW) behind an explicit rule: go up only after 10 live days without a day worse than −€40k.

### 7. Prefer a frozen, out-of-sample model to constant refitting
We tested many refit schedules on live data (14, 30, 60, 180 and 365-day windows). None of them beat a model **calibrated once and then frozen**. The frozen hourly model scored **€7.8k/day (t 5.0)** on fully out-of-sample live days. We added a power-law size curve (+€86/day, t 1.7; +€237/day on the last 100 days) that raises small positions without raising the worst day.

### 8. At 180 MW, split the book into parts and gate each one on its record
The final phase decided the ranking, so we split the book into separate parts and judged each one on its own:
- **The hourly shape** (which hours to buy or sell inside the day) recovered and kept earning, so it stayed at full size.
- **The daily direction** stopped working (hit rate 35–41% for two simulated months), so we **removed it**.
- A new day-level signal (the overnight change in the wind forecast) had a long-run positive link to the day's spread (corr +0.23 to +0.30), but the link had turned negative recently. We added it with a **performance gate**: it trades only while it has been paying over the last 30 days.

The gated book beat the previous one on every window we checked. On the last 60 replay days it made **€12.1k/day, against €0.1k/day** for the book before it. It was the book we finished with.

### 9. Know when not to change anything
In the last hours we checked every late idea (half size, refits, extra filters) against the live book on paired, rolling windows. None had a confidence interval above zero, so we did not trade any of them. The book that had earned the lead kept trading to the end.

---

## Result

**3rd place out of 21 teams, about +€7.2M simulated P&L.** We got there by measuring first, by getting live and replay to agree, and by treating size and our own price impact as risks.

## Skills

Python · gradient boosting · ridge / Kalman filters · time-series validation (walk-forward, block bootstrap, paired tests) · market microstructure · electricity markets · live trading systems under time pressure · teamwork in a 4-person quant team
