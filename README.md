# Lottery Results — US and European lotteries, every draw, CSV

Historical draw results for US and European lotteries, one CSV file per game, **updated daily** after new draws.
The data is maintained by [lotto-predictions.com](https://lotto-predictions.com/en/), where you can browse every draw with the full prize breakdown, number statistics and frequency charts.

| Game | Country | Since | Draws | File | On the site | Kaggle |
|---|---|---|---|---|---|---|
| Powerball | USA (and the UK since July 2026) | 1992 | 3,900+ | [CSV](data/powerball-results.csv) | [results](https://lotto-predictions.com/en/powerball/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/powerball-results) |
| Mega Millions | USA | 1996 | 3,000+ | [CSV](data/mega-millions-results.csv) | [results](https://lotto-predictions.com/en/mega-millions/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/mega-millions-results) |
| EuroMillions | 9 European countries (UK, France, Spain, Ireland and others) | 2004 | 2,000+ | [CSV](data/euromillions-results.csv) | [results](https://lotto-predictions.com/en/euromillions/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/euromillions-results) |
| Eurojackpot | 19 European countries | 2012 | 1,000+ | [CSV](data/eurojackpot-results.csv) | [results](https://lotto-predictions.com/en/eurojackpot/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/eurojackpot-results) |
| EuroDreams | 8 European countries | 2023 | 320+ | [CSV](data/eurodreams-results.csv) | [results](https://lotto-predictions.com/en/eurodreams/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/eurodreams-results) |
| Polish Lotto | Poland | 1957 | 7,400+ | [CSV](data/lotto-poland-results.csv) | [results](https://lotto-predictions.com/en/lotto-poland/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/lotto-poland-results) |
| Polish Lotto Plus | Poland | 2012 | 2,200+ | [CSV](data/lotto-plus-poland-results.csv) | [results](https://lotto-predictions.com/en/lotto-plus-poland/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/lotto-plus-poland-results) |
| Polish Mini Lotto | Poland | 1979 | 7,400+ | [CSV](data/mini-lotto-results.csv) | [results](https://lotto-predictions.com/en/mini-lotto/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/mini-lotto-results) |
| Ekstra Pensja | Poland | 2014 | 3,800+ | [CSV](data/ekstra-pensja-results.csv) | [results](https://lotto-predictions.com/en/ekstra-pensja/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/ekstra-pensja-results) |
| Ekstra Premia | Poland | 2019 | 2,700+ | [CSV](data/ekstra-premia-results.csv) | [results](https://lotto-predictions.com/en/ekstra-premia/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/ekstra-premia-results) |
| La Primitiva | Spain | 1985 | 4,200+ | [CSV](data/la-primitiva-results.csv) | [results](https://lotto-predictions.com/en/la-primitiva/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/la-primitiva-results) |
| El Gordo de la Primitiva | Spain | 2005 | 1,100+ | [CSV](data/elgordodelaprimitiva-results.csv) | [results](https://lotto-predictions.com/en/elgordodelaprimitiva/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/elgordodelaprimitiva-results) |
| Bonoloto | Spain | 1988 | 9,400+ | [CSV](data/bonoloto-results.csv) | [results](https://lotto-predictions.com/en/bonoloto/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/bonoloto-results) |
| Lototurf | Spain | 2005 | 1,500+ | [CSV](data/lototurf-results.csv) | [results](https://lotto-predictions.com/en/lototurf/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/lototurf-results) |
| UK Lotto | United Kingdom | 1994 | 3,200+ | [CSV](data/lotto-uk-results.csv) | [results](https://lotto-predictions.com/en/lotto-uk/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/lotto-uk-results) |
| Thunderball | United Kingdom | 1999 | 4,000+ | [CSV](data/thunderball-results.csv) | [results](https://lotto-predictions.com/en/thunderball/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/thunderball-results) |
| Set For Life | United Kingdom | 2019 | 810+ | [CSV](data/set-for-life-results.csv) | [results](https://lotto-predictions.com/en/set-for-life/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/set-for-life-results) |
| Health Lottery | United Kingdom | 2011 | 3,400+ | [CSV](data/health-lottery-results.csv) | [results](https://lotto-predictions.com/en/health-lottery/results/) | [Kaggle](https://www.kaggle.com/datasets/lottopredictions/health-lottery-results) |

## File format

UTF-8 CSV, comma-separated, one row per draw, newest draw first.

| Column | Description |
|---|---|
| `draw_number` | Draw number |
| `draw_date` | Draw date (YYYY-MM-DD) |
| `n1` … `n6` / `white1` … `white5` | Main numbers in ascending order |
| game-specific columns | Bonus numbers (Powerball, Mega Ball, Lucky Stars, Euro Numbers, Dream Number, Thunderball, Life Ball, Bonus Ball, clave, complementario, reintegro, bonus) and multipliers — see notes below |
| `jackpot` | Jackpot amount for the draw (empty if unknown) |
| `currency` | Currency of the jackpot |
| `jackpot_winners` | Number of winning tickets in the top prize tier (not published for Health Lottery) |
| `round2_*` | UK Lotto only: numbers, Bonus Ball and jackpot winners of Round 2 (since June 10, 2026) |

Quick start (Python):

```python
import pandas as pd
url = "https://raw.githubusercontent.com/lottopredictions/lottery-results/main/data/powerball-results.csv"
df = pd.read_csv(url, parse_dates=["draw_date"])
print(df.head())
```

## Notes by game

### Powerball
- **Format:** 5/69 + Powerball 1/26 · **Draws:** Monday, Wednesday and Saturday · **Columns:** `white1`, `white2`, `white3`, `white4`, `white5`, `powerball`, `power_play`
  - `powerball` — Red Powerball
  - `power_play` — Power Play multiplier
- White ball and Powerball ranges changed several times: 1–45 (1992) … 1–69 and 1–26 since October 7, 2015 (draw 2449). Filter by date if you analyze one format.

### Mega Millions
- **Format:** 5/70 + Mega Ball 1/24 · **Draws:** Tuesday and Friday · **Columns:** `white1`, `white2`, `white3`, `white4`, `white5`, `mega_ball`, `megaplier`
  - `mega_ball` — Gold Mega Ball
  - `megaplier` — Megaplier multiplier (until April 4, 2025)
- Called The Big Game until May 2002. Number ranges changed several times; the current 5/70 + 1/24 format started on April 8, 2025 (draw 2910).
- Since April 8, 2025 the 2X–10X multiplier is assigned to each ticket at purchase and is not drawn, so `megaplier` is empty for newer draws.

### EuroMillions
- **Format:** 5/50 + 2 Lucky Stars 1/12 · **Draws:** Tuesday and Friday · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `star1`, `star2`
  - `star1` — Lucky Star 1
  - `star2` — Lucky Star 2
- Lucky Stars range: 1–9 (2004), 1–11 (2011), 1–12 (since September 2016).
- The jackpot is capped at €250 million.

### Eurojackpot
- **Format:** 5/50 + 2 Euro Numbers 1/12 · **Draws:** Tuesday and Friday · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `euro1`, `euro2`
  - `euro1` — Euro Number 1
  - `euro2` — Euro Number 2
- Euro Numbers range: 1–8 (2012), 1–10 (October 2014), 1–12 (since March 2022).
- The first draw (March 23, 2012) is no. 3 in the source numbering.

### EuroDreams
- **Format:** 6/40 + Dream Number 1/5 · **Draws:** Monday and Thursday · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `n6`, `dream`
  - `dream` — Dream Number
- The top prize is an annuity: €20,000 a month for 30 years (second prize: €2,000 a month for 5 years). `jackpot` holds its total value for one winning ticket (€7.2 million); it is fixed and does not roll over.

### Polish Lotto
- **Format:** 6/49 · **Draws:** Tuesday, Thursday and Saturday · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `n6`
- Known as Toto-Lotek (1957–1975) and Duży Lotek (1975–2009); renamed Lotto in 2009. The format has always been 6/49.
- Draw numbers run continuously since the first draw on January 27, 1957.
- Until September 1991 two separate draws were often held on the same day (mostly 1974–1991), so some dates appear twice with consecutive draw numbers.
- Jackpot amounts are available from 2005; earlier draws have an empty `jackpot` and `currency`.

### Polish Lotto Plus
- **Format:** 6/49 · **Draws:** Tuesday, Thursday and Saturday · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `n6`
- An add-on draw to Polish Lotto (since September 2012) with its own numbers; shares draw numbering and dates with Lotto.
- The top prize is fixed: each winning ticket with 6 matches receives 1,000,000 PLN. `jackpot` holds this prize for one ticket and does not roll over; `jackpot_winners` shows how many tickets won it.

### Polish Mini Lotto
- **Format:** 5/42 · **Draws:** daily (since December 2015) · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`
- The archive starts with draw no. 129 (January 1979); draws from 1976–1978 are not included.
- No draws were held between January 1998 and August 2000.
- From January 1979 to August 2011 `jackpot` holds a default amount (400,000 PLN) — the prize the draw could have offered, not an actual figure; winner counts for that period are not available and are shown as 0. Actual amounts and winners start on August 30, 2011 (draw 2580).
- There is no rollover: the top prize is a pool shared by that draw's winners.

### Ekstra Pensja
- **Format:** 5/35 + bonus number 1/4 · **Draws:** daily (since April 2017) · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `bonus`
  - `bonus` — Bonus number (1–4)
- The top prize is fixed: an annuity of 5,000 PLN a month for 20 years at the minimum stake. `jackpot` holds its total value for one winning ticket (1,200,000 PLN); it does not roll over, and each winning ticket receives it.
- Draws were held twice a week until April 2017 and daily since then.

### Ekstra Premia
- **Format:** 5/35 + bonus number 1/4 · **Draws:** daily · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `bonus`
  - `bonus` — Bonus number (1–4)
- An add-on draw to Ekstra Pensja (since June 2019) with its own numbers; shares draw numbering and dates with Ekstra Pensja.
- The top prize is fixed: each winning ticket with 5 + bonus matches receives 100,000 PLN. `jackpot` holds this prize for one ticket and does not roll over; `jackpot_winners` shows how many tickets won it.

### La Primitiva
- **Format:** 6/49 + Complementario + Reintegro 0–9 · **Draws:** Monday, Thursday and Saturday · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `n6`, `complementario`, `reintegro`
  - `complementario` — Complementario (7th ball from the 1–49 drum)
  - `reintegro` — Reintegro digit (0–9)
- `draw_number` is a running number since the first draw in 1985 (the official Spanish numbering restarts every year).
- Jackpot amounts are available from November 2012; earlier draws have an empty `jackpot`.
- The Reintegro digit is empty before June 1991.
- No draws were held from March 14 to May 21, 2020 (COVID-19 pause).
- Monday draws started in July 2022.

### El Gordo de la Primitiva
- **Format:** 5/54 + Key Number (clave) 0–9 · **Draws:** Sunday · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `clave`
  - `clave` — Key Number / número clave (0–9)
- Current format since February 2005; the archive starts with the first draw in this format (February 6, 2005).
- `draw_number` is a running number since that draw (the official Spanish numbering restarts every year).
- Draws are held on Sundays; draws 38–74 (October 22, 2005 – July 1, 2006) were held on Saturdays.
- Jackpot amounts are available from July 2009; the official results do not publish them for earlier draws.
- No draws were held from March 15 to May 31, 2020 (COVID-19 pause).

### Bonoloto
- **Format:** 6/49 + Complementario + Reintegro 0–9 · **Draws:** daily · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `n6`, `complementario`, `reintegro`
  - `complementario` — Complementario (7th ball from the 1–49 drum)
  - `reintegro` — Reintegro digit (0–9)
- `draw_number` is a running number since the first draw on February 28, 1988 (the official Spanish numbering restarts every year).
- The Reintegro digit is empty before June 23, 1991 (draw 689).
- Draws were held 4 times a week (1988–2015), 6 times a week from March 2015 and daily since September 25, 2022.
- Until 2016 `jackpot` is mostly filled only for draws where the top prize was won; from 2017 it is available for almost every draw. Amounts from the peseta era are converted to euros.
- No draws were held from March 15 to May 24, 2020 (COVID-19 pause).

### Lototurf
- **Format:** 6/31 + horse number 1–12 + Reintegro 0–9 · **Draws:** Sundays and other race days (about 80 a year) · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `n6`, `horse`, `reintegro`
  - `horse` — Winning horse number (1–12): the horse that won the Lototurf race
  - `reintegro` — Reintegro digit (0–9)
- `draw_number` is a running number since the first draw on October 23, 2005 (the official Spanish numbering restarts every year).
- The horse number is not drawn from a drum: it is the number of the horse that finishes first in the Lototurf race. Four races ended in a dead heat with two winning horses; `horse` holds one of them (July 9, 2006: 5 and 8; November 4, 2007: 10 and 8; December 4, 2020: 5 and 11; December 5, 2021: 1 and 2).
- The Reintegro digit is drawn from a separate drum; players do not choose it, the terminal assigns it to the ticket.
- The top prize tier is 6 numbers + the horse number; `jackpot_winners` counts winning bets in that tier.
- Draws were held on Sundays only in 2005–2006; since 2007 there are also draws on other race days (most often Thursday).
- Until 2016 `jackpot` is mostly filled only for draws where the top prize was won (and for most draws of 2011–2012); from 2017 it is available for every draw.
- After the jackpot is won, a new cycle starts with a guaranteed top prize: €500,000 since June 27, 2026 (previously €1,000,000).
- No draws were held from May 31 to August 15, 2015 and from March 15 to June 3, 2020 (COVID-19 pause).

### UK Lotto
- **Format:** 6/59 + Bonus Ball from the same drum, two rounds per draw · **Draws:** Wednesday and Saturday · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `n6`, `bonus`, `round2_n1`, `round2_n2`, `round2_n3`, `round2_n4`, `round2_n5`, `round2_n6`, `round2_bonus`
  - `bonus` — Bonus Ball (drawn from the same drum after the main numbers)
  - `round2_n1` — Round 2: main number 1 (ascending order; empty before June 10, 2026)
  - `round2_n2` — Round 2: main number 2 (ascending order; empty before June 10, 2026)
  - `round2_n3` — Round 2: main number 3 (ascending order; empty before June 10, 2026)
  - `round2_n4` — Round 2: main number 4 (ascending order; empty before June 10, 2026)
  - `round2_n5` — Round 2: main number 5 (ascending order; empty before June 10, 2026)
  - `round2_n6` — Round 2: main number 6 (ascending order; empty before June 10, 2026)
  - `round2_bonus` — Round 2: Bonus Ball (empty before June 10, 2026)
  - `jackpot` — Jackpot amount for the draw, shared by both rounds
  - `jackpot_winners` — Number of winning tickets with 6 matches (Round 1 since June 10, 2026)
  - `round2_jackpot_winners` — Round 2: number of winning tickets with 6 matches (empty before June 10, 2026)
- Since June 10, 2026 (draw 3179) every draw has two rounds: one line plays in both, and each round has its own 6 numbers and Bonus Ball. Round 1 is in `n1`–`n6` and `bonus`, Round 2 is in the `round2_*` columns, which are empty for earlier draws.
- The jackpot is shared by both rounds; `jackpot_winners` and `round2_jackpot_winners` count Match 6 winners in each round.
- Number range: 1–49 until October 7, 2015 (draw 2065), 1–59 since October 10, 2015 (draw 2066). Filter by date if you analyze one format.
- The Bonus Ball is not picked by players; it only counts for the Match 5 + Bonus prize.
- Draws were held on Saturdays only until February 1997; Wednesday draws started on February 5, 1997.
- If nobody matches 6 numbers in a "Must Be Won" draw, the jackpot is shared among the lower prize tiers: `jackpot` holds the amount and the winner columns show 0.

### Thunderball
- **Format:** 5/39 + Thunderball 1/14 · **Draws:** Tuesday, Wednesday, Friday and Saturday · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `thunderball`
  - `thunderball` — Thunderball (1–14, drawn from a separate drum)
  - `jackpot` — Top prize for one winning ticket (fixed)
  - `jackpot_winners` — Number of winning tickets with 5 matches + the Thunderball
- Main number range: 1–34 until 8 May 2010 (draw 964), 1–39 since 12 May 2010 (draw 965); the Thunderball has always been 1–14. Filter by date if you analyze one format.
- The top prize is fixed: £250,000 until 8 May 2010 and £500,000 since 12 May 2010. `jackpot` holds this prize for one ticket and does not roll over; `jackpot_winners` shows how many tickets won it.

### Set For Life
- **Format:** 5/47 + Life Ball 1/10 · **Draws:** Monday and Thursday · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `life_ball`
  - `life_ball` — Life Ball (1–10, drawn separately from the main numbers)
  - `jackpot` — Top prize for one winning ticket: total of £10,000 a month for 30 years (fixed)
  - `jackpot_winners` — Number of winning tickets with 5 matches + the Life Ball
- The format has not changed since the first draw on 18 March 2019: 5 main numbers from 1–47 and a Life Ball from 1–10.
- The top prize is fixed and paid monthly: £10,000 a month for 30 years. `jackpot` holds the total of these payments for one ticket, 3,600,000, and does not roll over; `jackpot_winners` shows how many tickets won it.

### Health Lottery
- **Format:** 5/50 + Bonus Ball from the same drum · **Draws:** daily (since June 2025) · **Columns:** `n1`, `n2`, `n3`, `n4`, `n5`, `bonus_ball`
  - `draw_number` — Running draw number since the first draw
  - `bonus_ball` — Bonus Ball (drawn from the same drum after the main numbers; empty before 11 May 2013)
  - `jackpot` — Top prize for matching 5 numbers (does not roll over)
  - `currency` — Currency of the top prize
- Only the main draw is included; it has been called The Big Win since August 2023. The free Superdraw is not part of this dataset.
- The main numbers have always been 5 from 1–50. The Bonus Ball was added on 11 May 2013 (draw 114), so `bonus_ball` is empty for draws 1–113. Players do not pick it.
- The top prize is £25,000 since 31 July 2018 (draw 1099) and was £100,000 before that. Four early draws offered more: £200,000 on 10 and 24 December 2011 and 18 February 2012, £250,000 on 21 January 2012.
- The top prize does not roll over and is shared if several tickets match 5 numbers. The operator does not publish the number of winners, so there is no `jackpot_winners` column.
- Draws were held on Saturdays only until October 2012, then on Wednesdays and Saturdays. Thursday was added in August 2015, Tuesday and Friday at the end of October 2015, Sunday and Monday in June 2025.
- `draw_number` counts every draw since the first one without gaps. The official website does not number its draws.

## Extended data

These files have the basic fields. On [lotto-predictions.com](https://lotto-predictions.com/en/player-guide/lottery-results/) you can also download an extended CSV with the sum of the main numbers, odd/even and low/high counts, and combination patterns for every draw.

## License

[CC BY 4.0](LICENSE) — free to use, share and adapt, including commercially. Please credit **lotto-predictions.com** with a link to the game's results page.

## Disclaimer

Lotto Predictions is an independent statistics site. It is not affiliated with, sponsored or endorsed by any official lottery operator. Results are collected from official sources and checked, but always confirm winning numbers with the official lottery.
