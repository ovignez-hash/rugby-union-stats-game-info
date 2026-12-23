# Rugby Union Stats & Game Info — 12 competitions, team and player statistics, match timelines (2016–2026)

10,574 rugby union matches of 12 competitions, February 6, 2016 to November 30, 2026: scores by half, venue, referee, team statistics, 208,041 player lines from 4,534 match sheets, and 225,462 timeline rows with the minute of each try, kick, card and substitution. No odds in this file: it is made to be joined to our Rugby Union Opening & Closing Odds file, on the same `match_id` (10,500 of the 10,574 matches are in it).

## At a glance

|  |  |
|---|---|
| Matches | 10,574 |
| Competitions | Top 14 · Pro D2 · Premiership · United Rugby Championship · Champions Cup · Challenge Cup · Super Rugby · Six Nations · Rugby Championship · World Cup · International tests · Lions tours and representative matches |
| Full level | 4,523 matches, since 2020: up to 19 team statistics, line-ups, player statistics, timeline |
| Basic level | 4,050 matches: tries, possession, possession in the last 10 minutes and time in the opposition 22 (these three on 92 % of them), and the scoring timeline (complete on 3,662 of them) |
| Score only | 2,001 matches: scores, venue, referee, round |
| Players | 6,105 players, 199,486 player lines with statistics, up to 26 metrics |
| Timeline | 52,400 tries, 37,927 conversions, 28,807 penalty goals, 10,973 yellow cards, 1,053 red cards, 77,316 substitutions |

**What is recorded changes with the season: read the coverage tables before you buy.**

## Files

| File | Content |
|---|---|
| Rugby_Union_Matches_2016-2026.csv | 10,574 rows, 99 columns: one match per row, game info, scores, team statistics. |
| Rugby_Union_Player_Stats_2020-2026.csv | 208,041 rows, 46 columns: one player of one match sheet per row. |
| Rugby_Union_Timelines_2016-2026.csv | 225,462 rows, 11 columns: one action per row, with the running score. |
| Coverage_by_Competition_and_Season.csv | Matches at each level, by competition and season. |
| XLSX/ | The same four tables, typed: numbers are numbers, text stays text, header frozen, filters on. |
| README.md | This file. |
| MANIFEST.csv | Rows, size and SHA-256 of each file. |

CSV: comma-separated, UTF-8 with BOM, "." decimals.

```python
import pandas as pd
matches = pd.read_csv("Rugby_Union_Matches_2016-2026.csv", dtype={"match_id": str})
players = pd.read_csv("Rugby_Union_Player_Stats_2020-2026.csv", dtype={"match_id": str})
timeline = pd.read_csv("Rugby_Union_Timelines_2016-2026.csv", dtype={"match_id": str})
# with our odds file:
# odds = pd.read_csv("Rugby_Union_Opening_Closing_Odds.csv", dtype={"match_id": str})
# df = odds.merge(matches[["match_id"] + [c for c in matches.columns if c not in odds.columns]], on="match_id", how="left")
```

## Matches

| Competition | Seasons | Matches | Full | Basic | Score only | Complete timeline |
|---|---|---:|---:|---:|---:|---:|
| Pro D2 | 2016/2017 to 2026/2027 | 2,482 | 342 | 1,305 | 835 | 1,564 |
| Top 14 | 2016/2017 to 2026/2027 | 1,880 | 1,006 | 538 | 336 | 1,440 |
| United Rugby Championship | 2016/2017 to 2026/2027 | 1,475 | 890 | 467 | 118 | 1,311 |
| Premiership Rugby | 2016/2017 to 2026/2027 | 1,243 | 698 | 502 | 43 | 1,160 |
| Super Rugby | 2016 to 2026 | 1,150 | 459 | 433 | 258 | 849 |
| International Tests | 2016 to 2026 | 687 | 256 | 260 | 171 | 480 |
| European Rugby Champions Cup | 2016/2017 to 2026/2027 | 630 | 355 | 269 | 6 | 601 |
| European Rugby Challenge Cup | 2016/2017 to 2026/2027 | 545 | 280 | 102 | 163 | 374 |
| Six Nations | 2016 to 2026 | 165 | 105 | 43 | 17 | 141 |
| Representative & Tour Matches | 2016 to 2026 | 128 | 31 | 58 | 39 | 85 |
| Rugby Championship | 2016 to 2025 | 96 | 53 | 33 | 10 | 84 |
| Rugby World Cup | 2019 to 2023 | 93 | 48 | 40 | 5 | 86 |

Men's senior rugby only, matches that were played. The United Rugby Championship includes the Pro12, the Pro14 and the 2021 Rainbow Cup; Super Rugby includes Aotearoa and AU (2020 and 2021), Unlocked 2020, Trans-Tasman 2021 and Pacific.

## Coverage by season

Share of the matches, in %, rounded down. "–": none. Super Rugby and international matches are counted under their calendar year: 2021 is in 21/22.

| Statistic | 16/17 | 17/18 | 18/19 | 19/20 | 20/21 | 21/22 | 22/23 | 23/24 | 24/25 | 25/26 | 26/27 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Matches | 1,071 | 1,108 | 1,081 | 899 | 899 | 1,004 | 1,034 | 999 | 1,002 | 1,015 | 462 |
| Full level (detailed match sheet) | – | – | – | – | 33 | 63 | 66 | 72 | 73 | 95 | 99 |
| Half-time score | 98 | 99 | 98 | 100 | 99 | 99 | 98 | 99 | 99 | 98 | 99 |
| Tries | 46 | 72 | 72 | 77 | 61 | 87 | 91 | 97 | 98 | 97 | 99 |
| Conversions, penalties, drops, cards | 42 | 63 | 64 | 73 | 50 | 87 | 90 | 97 | 97 | 97 | 99 |
| Possession | 46 | 72 | 71 | 77 | 59 | 63 | 90 | 97 | 98 | 96 | 98 |
| Possession in the last 10 minutes, time in the opposition 22 | 46 | 71 | 71 | 76 | 49 | 1 | 72 | 91 | 92 | 92 | 77 |
| Carries, tackles, missed tackles | – | – | – | – | 32 | 63 | 66 | 72 | 73 | 95 | 98 |
| Clean breaks | – | – | – | – | 32 | 63 | 66 | 72 | 73 | 95 | 98 |
| Defenders beaten | – | – | – | – | 32 | 63 | 66 | 72 | 73 | 95 | 84 |
| Metres made, offloads | – | – | – | – | 32 | 63 | 66 | 72 | 73 | 95 | 93 |
| Territory | – | – | – | – | 32 | 63 | 66 | 67 | 73 | 9 | – |
| Turnovers won | – | – | – | – | 32 | 63 | 66 | 72 | 73 | 95 | 98 |
| Turnovers conceded | – | – | – | – | – | – | – | 4 | – | 85 | 84 |
| Penalties conceded | – | – | – | – | 32 | 63 | 66 | 70 | 67 | 95 | 99 |
| Kicks in play, kick metres | – | – | – | – | 32 | 62 | 66 | 65 | 68 | 9 | – |
| Scrums and lineouts | – | – | – | – | 32 | 63 | 66 | 72 | 73 | 95 | 99 |
| Player statistics | – | – | – | – | 33 | 63 | 66 | 72 | 69 | 95 | 98 |
| Referee | 27 | 49 | 51 | 57 | 40 | 68 | 71 | 73 | 93 | 97 | 98 |
| Venue | 38 | 88 | 93 | 96 | 87 | 92 | 94 | 98 | 97 | 97 | 99 |

**Player statistics**, share of the player lines, in %

| Player metric | 20/21 | 21/22 | 22/23 | 23/24 | 24/25 | 25/26 | 26/27 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Player rows with statistics | 13,101 | 28,552 | 30,809 | 32,179 | 30,918 | 43,479 | 20,448 |
| Points | 100 | 100 | 100 | 100 | 100 | 100 | 100 |
| Tries | 100 | 100 | 100 | 100 | 99 | 100 | 99 |
| Try assists | 99 | 100 | 100 | 100 | 99 | 98 | 85 |
| Carries | 99 | 100 | 100 | 100 | 99 | 99 | 99 |
| Metres made | 99 | 100 | 100 | 100 | 99 | 99 | 99 |
| Clean breaks | 99 | 99 | 99 | 100 | 99 | 100 | 96 |
| Defenders beaten | 99 | 100 | 100 | 100 | 99 | 100 | 86 |
| Offloads | 99 | 99 | 100 | 100 | 99 | 99 | 99 |
| Tackles | 99 | 100 | 100 | 100 | 99 | 99 | 99 |
| Missed tackles | 99 | 100 | 100 | 100 | 99 | 99 | 98 |
| Total turnovers | 99 | 100 | 100 | 93 | 99 | 10 | – |
| Turnovers won | 99 | 100 | 100 | 93 | 99 | 10 | 2 |
| Turnovers conceded | – | – | – | 6 | – | 86 | 86 |
| Penalties conceded | 99 | 100 | 100 | 100 | 99 | 100 | 86 |
| Conversions | 100 | 100 | 100 | 100 | 99 | 100 | 99 |
| Penalty goals | 100 | 100 | 100 | 100 | 99 | 99 | 99 |
| Drop goals | 99 | 100 | 99 | 100 | 99 | 99 | 99 |
| Yellow cards | 99 | 100 | 100 | 100 | 99 | 99 | 99 |
| Red cards | 99 | 100 | 100 | 100 | 99 | 99 | 99 |
| Scrum offences | 99 | 100 | 100 | 93 | 99 | 10 | – |
| Lineout offences | 99 | 100 | 100 | 93 | 99 | 10 | – |
| Lineout throws won | 99 | 100 | 100 | 100 | 99 | 100 | 86 |
| Lineout throws lost | 99 | 100 | 100 | 93 | 99 | 10 | – |
| Lineout steals | 99 | 100 | 100 | 93 | 99 | 10 | – |
| Kick metres | 99 | 97 | 100 | 93 | 99 | 10 | – |
| Kicks in play | 99 | 100 | 100 | 93 | 99 | 10 | – |

## Said plainly, before you pay

- **Two recording standards.** Territory, kicks in play, kick metres and, player by player, total turnovers, turnovers won, scrum and lineout offences, lineout steals and lineout throws lost stop in June 2025 (turnovers won by player come back on 12 matches of autumn 2026). Turnovers conceded start in the summer of 2025 (the 2023 World Cup has them too). Carries, metres made, tackles, missed tackles, clean breaks, defenders beaten, offloads, penalties conceded, team turnovers won, scrums, lineouts and possession are there throughout.
- **The level of some statistics changes with the standard.** Per team and per club match (Pro D2 aside), before July 2025, in the twelve months after, and since July 2026: clean breaks 7.4, then 5.3, then 6.8, offloads 8.9, then 7.4, then 7.9, turnovers won 6.6, then 5.1, then 6.0. Do not read it as a change in the game.
- **Some team totals are the sum of the players**, because the sheets no longer (or did not yet) give them: metres made and offloads at the 2023 World Cup and since the summer of 2025, penalties conceded before it. `team_totals_from_players` names them match by match. Where both exist, the two are equal on 95 to 97 % of the team totals for metres and offloads, and on 88 % for penalties (a penalty is not always given to a player).
- **The detailed sheets do not start at the same time everywhere**: Six Nations in February 2020, United Rugby Championship in October 2020, Premiership in November 2020, European cups in December 2020, Super Rugby in February 2021, Top 14 in September 2021, Pro D2 in August 2025. International tests: complete in 2024 and 2026, partial in 2023 and 2025, almost none before. Before those dates, the file gives the score, and on most matches the tries, the possession and the scoring timeline. `Coverage_by_Competition_and_Season.csv` gives the counts.
- **Possession is not measured the same way at the two levels**: official match statistic at the full level, live feed at the basic level. Possession in the last 10 minutes and time in the opposition 22 always come from the live feed. On 34 matches that feed stopped before the end of the match: its statistics are left empty. Time in the opposition 22 is also left empty for 47 teams that would have scored their tries in less than five seconds each: the counter had not run.
- **Timelines**: complete on 8,175 matches, meaning that their points add up to the final score (`timeline_sums_to_score` = 1). On 548 matches the timeline is incomplete: its rows are given as recorded, without running score, and are not used for the counts of the match. 1,851 matches have no timeline.
- **Substitutions**: when both teams made changes in the same minute, some sheets crossed them. The team is the one of the player who comes on; `player_replaced` is left empty on 356 rows where the sheet does not allow to pair them. On 161 rows (59 matches, nearly all since the summer of 2025) the sheet had the change the wrong way round, a starter "coming on" for a replacement: they were put right in the two tables. Since 2025, a player sent off can be replaced after 20 minutes: `player_replaced` is then the player sent off. For 110 teams (58 matches) no substitution was recorded: `subbed_in` and `subbed_out` are empty there, instead of 0.
- **Timelines without a detailed sheet** give the minute and the team. The player is named on 51 % of the tries, 31 % of the conversions, 22 % of the penalty goals and 24 % of the yellow cards. Apart from a handful of matches, no substitution and no missed kick. Until March 2021, the live feed wrote a penalty try as a try and a conversion, without a name: the points are right, and `*_penalty_tries` is left empty on those matches.
- **Minutes**: before the break, stoppage time is 40 with `added_time`; after it, the minute keeps running (44, not 40+4). At the end of the match, some sheets write 80 with `added_time`, others 82. Some sheets write the first minutes of the second half as 40+4: the half-time score tells on which side of the break an action belongs. The `half_time` row is placed where the running score equals the half-time score of the match; on 78 matches the sheet had none. On the timelines of the live feed, `added_time` is empty.
- **Cards**: 9 detailed sheets had no card at all while the live feed had some: those of the feed are given. A card without a name leaves the card counts of that team's players empty.
- **Player statistics**: Cardiff has none from October 2023 to September 2024, their opponents do. On 67 matches the players of one side are missing or incomplete (`player_stats_complete` = 0). On 52 matches the points of the players do not add up to the score.
- **Shirt numbers** stop in June 2025, and are missing for the 2023 World Cup.
- **Missed conversions**: on 15 matches the sheet lists one more than the tries allow, most likely a missed penalty written under the wrong name. They are given as recorded.
- **Half-time score** known on 10,500 matches. At least one head coach named on 2,067 matches, both on 1,659, mostly before 2021.
- **No player birth date, height, weight or nationality**, no tracking data, no expected points.
- **Extra time**: `score_*_80min` is the score after 80 minutes, `score_*_final` includes extra time, not the place kicks that settled Biarritz – Bayonne (June 12, 2021), Munster – Toulouse (May 7, 2022) and Sharks – Munster (May 31, 2025). On 4 Super Rugby matches settled in sudden-death extra time, the winning try or drop goal is given without its minute, which the sheet does not have.

## How the file was checked

- Final scores and half-times come from up to four independent sources, and the value most of them agree on is kept.
- Team totals were compared with the sum of the players, statistic by statistic. 57 team counters had stopped during the match (22 tackles for a team whose players made 159, for example): the sum of the players replaces them.
- A team without a single carry and tackle on its sheet was not recorded: its statistics are left empty, not given as zeros. Nothing is estimated.
- One player id, one name: several hundred players were written in two or more ways, one spelling is kept everywhere.
- The substitutions were replayed line by line to know who was on the pitch: 99.8 % of the 71,795 tries and kicks with a name come from a player who was on it at that minute, give or take two.
- The running score is recalculated from the actions, and ends on the final score on every complete timeline.
- `points` is missing from 59 sheets: it is calculated there from the tries and kicks of each player.

## Column dictionary

**Matches**

| Column | Meaning |
|---|---|
| `match_id` | Unique id of the match, text. Same id in the three tables and in our Rugby Union Opening & Closing Odds file. |
| `competition / tournament / fixture_type / season / round` | Competition; tournament or test window; Club, Test or Representative; season (2024/2025, or 2025 for Super Rugby and international rugby); round: official number, or week of the tournament where the competition gives none; then the name of the knockout stage; empty for the tests and representative matches played outside a tournament, and for the 2021 Rainbow Cup. |
| `kickoff_utc / kickoff_epoch` | Scheduled kickoff, ISO 8601 UTC and epoch seconds. |
| `home_team_id / home_team / away_team_id / away_team` | Teams, one name and one id each over the whole file. |
| `venue_name / venue_city / venue_country / venue_capacity / referee / home_head_coach / away_head_coach` | When known. |
| `score_*_h1 / score_*_h2 / score_*_80min / score_*_extra_time / score_*_final` | Points in each half, after 80 minutes, in extra time, final. |
| `went_to_extra_time / result_80min / result_final` | 1 or 0; H, D or A. |
| `stats_level` | full: team or player statistics of a detailed sheet; basic: tries and possession of the live feed, or a detailed timeline without statistics; none: score only (299 of these matches also have an incomplete scoring timeline). |
| `*_tries / *_penalty_tries / *_conversions / *_penalty_goals / *_drop_goals` | Counted on the timeline. Penalty tries are not in `*_tries` when `*_penalty_tries` is given; when it is empty, `*_tries` includes them. Where the timeline is incomplete at the basic level, only `*_tries` is given. |
| `*_missed_conversions / *_missed_penalties / *_missed_drop_goals` | Known on 4,514 matches. |
| `*_yellow_cards / *_red_cards` | Counted on the timeline. |
| `*_possession_pct / *_territory_pct` | Share of the match, in %. |
| `*_carries / *_metres_made / *_clean_breaks / *_defenders_beaten / *_offloads` | Attack. |
| `*_tackles / *_missed_tackles / *_turnovers_won / *_turnovers_conceded / *_penalties_conceded` | Defence and discipline. |
| `*_scrums_won / *_scrums_total / *_lineouts_won / *_lineouts_total` | On the team's own feed and throw. |
| `*_possession_last10min_pct / *_time_in_opp_22_s` | Last 10 minutes; seconds spent in the opposition 22. |
| `players_listed / events_listed` | Rows of the match in the two other tables, period markers (half-time, extra time) not counted. |
| `*_kicks_in_play / *_kick_metres` | Sum of the players, until June 2025. |
| `timeline_sums_to_score / player_points_sum_to_score / player_stats_complete` | Checks: 1 yes, 0 no, empty when there is nothing to check. |
| `team_totals_from_players` | Team statistics of this match that are the sum of its players. |

**Players**: `match_id`, `competition`, `season`, `kickoff_utc`, `side`, `team`, `opponent`, `role`, `player_id`, `player`, `player_short`, `shirt_number`, `position`, `subbed_in`, `sub_in_minute`, `sub_in_added_time`, `subbed_out`, `sub_out_minute`, `sub_out_added_time`, `card`, then the metrics: `points`, `tries`, `try_assists`, `conversions`, `penalty_goals`, `drop_goals`, `carries`, `metres_made`, `clean_breaks`, `defenders_beaten`, `offloads`, `tackles`, `missed_tackles`, `total_turnovers`, `turnovers_won`, `turnovers_conceded`, `penalties_conceded`, `yellow_cards`, `red_cards`, `scrum_offences`, `lineout_offences`, `lineout_throws_won`, `lineout_throws_lost`, `lineout_steals`, `kick_metres`, `kicks_in_play`. A metric that was tracked and that the player did not record is 0; a metric that was not tracked on that match, or that stopped during it, is empty. `total_turnovers` are balls lost: same level as `turnovers_conceded`, which replaces it on the newer sheets. `role` is starter or substitute, or unlisted for the 5 players who have statistics but are missing from the line-up of their sheet. `sub_in_minute` and `sub_out_minute` include temporary replacements: a starter can come off and return. They hold the last time the player came on and the last time he went off; the timeline has every change.

**Timelines**: `match_id`, `event_order`, `minute`, `added_time`, `side`, `team`, `event`, `player`, `player_replaced`, `score_home_after`, `score_away_after`. `event` is one of: `substitution`, `try`, `conversion`, `penalty_goal`, `yellow_card`, `half_time`, `missed_conversion`, `missed_penalty`, `red_card`, `penalty_try`, `drop_goal`, `missed_drop_goal`, `disallowed_try`, `disallowed_conversion`, `extra_time_start`, `extra_time_half_time`, `disallowed_penalty_try`. For a substitution, `player` comes on and `player_replaced` goes off.

## Monthly updates

This file runs through November 30, 2026. The monthly updates subscription adds the new matches month by month, starting with December 2026: same columns, ready to append.

## License

Single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

A question, an invoice or a custom extract: contact@oliviersportsdata.com

Olivier Sports Data — From Chicken Area 🐔
