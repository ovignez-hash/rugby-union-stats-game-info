# 🏉 Rugby Union Stats & Game Info — Teams, Players & Timelines

**20 matches from 2016 to 2026, at least one per competition**, cut from the full file: the same columns, the rows copied as they are, with their players and their timelines.

The full dataset holds 10,574 matches of 12 competitions: scores by half, venue, referee, team statistics, 199,486 player lines with their statistics, and the minute of every try, kick, card and substitution. Three tables joined on `match_id`, the same key as our Rugby Union Opening & Closing Odds file.

🏉 **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/rugby-union-stats-game-info/?utm_source=github&utm_medium=dataset&utm_campaign=rugby_stats&utm_content=hero)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/rlvdtg?utm_source=github&utm_medium=dataset&utm_campaign=rugby_stats&utm_content=hero) — 10,574 matches, February 2016 to November 30, 2026

---

## One match, both teams

England – New Zealand, 21 November 2026, 37–12 (half-time 19–5):

| Statistic | England | New Zealand |
|---|---:|---:|
| Tries | 5 | 2 |
| Possession % | 64 | 36 |
| Carries | 174 | 109 |
| Metres made | 583 | 282 |
| Clean breaks | 13 | 3 |
| Defenders beaten | 31 | 9 |
| Offloads | 7 | 5 |
| Tackles | 116 | 228 |
| Missed tackles | 15 | 35 |
| Turnovers conceded | 9 | 16 |
| Penalties conceded | 7 | 10 |
| Lineouts won | 10 | 8 |
| Scrums won | 7 | 4 |

The five players with the most metres:

| Player | Team | Position | Carries | Metres | Clean breaks | Defenders beaten | Tackles | Points |
|---|---|---|---:|---:|---:|---:|---:|---:|
| Ben Earl | England | number eight | 32 | 146 | 2 | 7 | 15 | 5 |
| Will Joseph | England | right wing | 8 | 65 | 1 | 4 | 5 | 0 |
| Beauden Barrett | New Zealand | full back | 4 | 56 | 1 | 1 | 3 | 5 |
| Cadan Murley | England | left wing | 9 | 55 | 1 | 3 | 6 | 0 |
| Ellis Genge | England | substitute | 8 | 47 | 1 | 3 | 4 | 0 |

---

## What's in this sample

| File | Content |
|---|---|
| `sample/Rugby_Union_Matches_SAMPLE.csv` | 20 matches, 99 columns |
| `sample/Rugby_Union_Player_Stats_SAMPLE.csv` | 598 player rows, 46 columns |
| `sample/Rugby_Union_Timelines_SAMPLE.csv` | 566 actions, 11 columns |

Comma-separated, UTF-8 with BOM.

| Date | Competition | Match | Score | Why it is here | Level | Player rows | Actions |
|---|---|---|---|---|---|---:|---:|
| 5 Nov 2016 | International Tests | Ireland – New Zealand | 40–29 | Chicago, the first Irish win over the All Blacks | basic | – | 21 |
| 13 May 2017 | European Rugby Champions Cup | Clermont – Saracens | 17–28 | Champions Cup final | basic | – | 14 |
| 16 Mar 2019 | Six Nations | England – Scotland | 38–38 | a 38–38 draw | basic | – | – |
| 15 Jun 2019 | Top 14 | Toulouse – Clermont | 24–18 | Top 14 final | basic | – | 15 |
| 2 Nov 2019 | Rugby World Cup | England – South Africa | 12–32 | World Cup final | basic | – | 15 |
| 7 Aug 2021 | International Tests | South Africa – British & Irish Lions | 19–16 | third Test of the 2021 Lions tour | none | – | 9 |
| 7 May 2022 | European Rugby Champions Cup | Munster – Toulouse | 24–24 | level after extra time, decided on place kicks | full | 46 | 43 |
| 18 Jun 2022 | Super Rugby | Blues – Crusaders | 7–21 | Super Rugby final | full | 46 | 30 |
| 28 Oct 2023 | Rugby World Cup | New Zealand – South Africa | 11–12 | World Cup final | full | 46 | 32 |
| 25 May 2024 | European Rugby Champions Cup | Leinster – Toulouse | 22–31 | Champions Cup final, won in extra time | full | 46 | 44 |
| 8 Jun 2024 | Premiership Rugby | Northampton – Bath | 25–21 | Premiership final | full | 46 | 36 |
| 22 Jun 2024 | United Rugby Championship | Bulls – Glasgow Warriors | 16–21 | URC final | full | 46 | 25 |
| 31 Aug 2024 | Rugby Championship | South Africa – New Zealand | 31–27 | Rugby Championship | full | 46 | 42 |
| 2 Nov 2024 | International Tests | England – New Zealand | 22–24 | autumn 2024 | full | 46 | 40 |
| 7 Jun 2025 | Pro D2 | Grenoble – Montauban | 19–24 | Pro D2 final | basic | – | 14 |
| 12 Jul 2025 | Representative & Tour Matches | Anzac XV – British & Irish Lions | 0–48 | Lions tour match, representative side | full | 46 | 30 |
| 14 Mar 2026 | Six Nations | France – England | 48–46 | 94 points in a Six Nations match | full | 46 | 47 |
| 22 May 2026 | European Rugby Challenge Cup | Montpellier – Ulster | 59–26 | Challenge Cup final | full | 46 | 40 |
| 27 Jun 2026 | Top 14 | Toulouse – Montpellier | 28–20 | Top 14 final | full | 46 | 37 |
| 21 Nov 2026 | International Tests | England – New Zealand | 37–12 | Nations Championship, autumn 2026 | full | 46 | 32 |

*Level*: `full` = detailed sheet (teams, players, timeline), `basic` = tries, possession and the scoring timeline when it is complete, `none` = score, sometimes with a partial timeline.

```python
import pandas as pd
matches = pd.read_csv("sample/Rugby_Union_Matches_SAMPLE.csv", dtype={"match_id": str})
players = pd.read_csv("sample/Rugby_Union_Player_Stats_SAMPLE.csv", dtype={"match_id": str})
timelines = pd.read_csv("sample/Rugby_Union_Timelines_SAMPLE.csv", dtype={"match_id": str})
```

---

## The full file, by competition

| Competition | Matches | With a detailed sheet | Detailed sheets from |
|---|---:|---:|---|
| Pro D2 | 2,482 | 342 | August 2025 |
| Top 14 | 1,880 | 1,006 | September 2021 |
| United Rugby Championship | 1,475 | 890 | October 2020 |
| Premiership Rugby | 1,243 | 698 | November 2020 |
| Super Rugby | 1,150 | 459 | February 2021 |
| International Tests | 687 | 256 | July 2022 |
| European Rugby Champions Cup | 630 | 355 | December 2020 |
| European Rugby Challenge Cup | 545 | 280 | December 2020 |
| Six Nations | 165 | 105 | February 2020 |
| Representative & Tour Matches | 128 | 31 | July 2022 |
| Rugby Championship | 96 | 53 | August 2021 |
| Rugby World Cup | 93 | 48 | September 2023 |

The coverage of every statistic, season by season, is in [the README of the full file](sample/README.md).

---

## Said plainly

- **Three levels of detail**: before the detailed sheets start, a match has its scores, its tries and its possession, or its scores only.
- **Two recording standards**: territory, kicks in play and kick metres stop in June 2025; turnovers conceded are complete since the summer of 2025.
- **Some team totals are the sum of the players** (metres and offloads since the summer of 2025): a column names them, match by match.
- **An empty cell means not recorded.** Nothing is estimated.
- **No odds in this file, no tracking data, no player birth date, height or weight.**

The odds are in a separate file, with the same `match_id`: [its free sample holds the same 20 matches](https://github.com/ovignez-hash/rugby-union-opening-closing-odds).

---

## Licence

Sample: free to explore and evaluate.
Full file: single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**This public sample is free. If you are evaluating a purchase, a short tailored sample is also free once we have agreed on the scope and the price: up to 25 matches, from a list of your choice or picked at random by me within the scope you describe.**

A question before buying: contact@oliviersportsdata.com

Also on [Hugging Face](https://huggingface.co/datasets/oliviersportsdata/Rugby-Union-Stats-Game-Info), with a table viewer.

---

👉 🏉 **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/rugby-union-stats-game-info/?utm_source=github&utm_medium=dataset&utm_campaign=rugby_stats&utm_content=bottom)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/rlvdtg?utm_source=github&utm_medium=dataset&utm_campaign=rugby_stats&utm_content=bottom) 👈

*Olivier Sports Data — From Chicken Area 🐔*
