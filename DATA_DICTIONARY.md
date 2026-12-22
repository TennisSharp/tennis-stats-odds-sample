# Data dictionary

Each file comes in two formats with the same data: CSV (`matches.csv`, `players.csv`) and Parquet (`matches.parquet`, `players.parquet`).

- **CSV:** UTF-8, comma-separated, with a header row. Decimals use a dot and dates use `YYYY-MM-DD`.
- **Parquet:** every column has its type. IDs and text are strings, dates are dates, counts are integers, and odds, probabilities and percentages are floating point. An empty CSV cell is a null in Parquet.

## Empty cells

An empty cell means **we do not have that value**, never zero. A written zero is a real zero, for example 0 aces.

- **All statistics empty for a match:** we have no statistics for that match. In the sample this happens in 20 % of the completed ITF matches, because a real share of ITF matches has none.
- **A single statistic empty:** the source did not provide it, or it cannot be computed, for example a percentage over 0 points.
- **Odds and fair probability empty:** we have no closing odds for that match. This happens in some ITF matches.
- **`bookmakers_in_avg` empty:** the odds are an average already computed by our provider, and we do not know how many bookmakers it includes.

## Retirements and walkovers

The sample includes 20 matches with `status` = `retired` and 5 with `walkover`, spread across the four tours. In all of them, `winner_id` is the player who advanced.

- **Retirement:** the winner is the player who did **not** retire. The score is the score when the match stopped, so it may not look like a final result: `6-4 0-0`, or `7-5` with an unfinished set. Statistics, when present, cover only what was played. The odds are the closing odds before the start. Bookmakers settle retirements in different ways: some pay the player who advances, others void the bet if a set was not completed.
- **Walkover:** not a single point was played. There is no score and no statistics, and in the sample there are no odds either: bookmakers usually remove the match or void bets.

For results or performance studies, filter `status` = `completed`.

## Tie-breaks without points

Sets decided by a tie-break appear as `7-6` or `6-7`, **without the tie-break points** (not `7-6(5)`). We do not have those points for any match in the sample.

## matches.csv (matches)

One row per match. Player 1 and player 2 follow the draw order; they do not say who was the favourite or who won.

| Column | Meaning |
|---|---|
| `match_id` | Match ID in TennisSharp (UUID). Unique in the file. |
| `tour` | Tour: `ATP`, `WTA`, `Challenger` or `ITF`. |
| `date` | Date the match was played. |
| `tournament` | Short tournament name, usually the city: `Miami`, `Queen's Club`, `Antalya 32`. The four Grand Slams keep their name: `Australian Open`, `Roland Garros`, `Wimbledon`, `US Open`. A number after the city tells apart different weeks at the same venue. |
| `tournament_full_name` | Full tournament name as published by the source, with sponsor and country: `Miami Open presented by Itaú - Miami, FL, USA`. |
| `category` | Tournament level: `atp-250`, `atp-500`, `atp-masters-1000`, `grand-slam`, `wta-250`, `wta-500`, `wta-1000`, `challenger`, or the ITF category (`M15`, `M25`, `W15`, `W35`, `W50`, `W75`, `W100`). |
| `surface` | Surface: `hard`, `clay`, `grass` or `carpet`. |
| `draw` | Draw: `main` (main draw) or `qualifying`. |
| `round` | Round: `Q1`–`Q3` in qualifying. In the main draw: `R128`, `R64`, `R32`, `R16`, `QF`, `SF`, `F`. |
| `p1_id`, `p2_id` | Each player's TennisSharp ID. Player details are in `players.csv`. |
| `winner_id` | Winner's ID. Always one of the two players. |
| `score` | Games per set separated by spaces, always player 1 first. For a retirement, the score stops where the match stopped: `6-3 1-0`. Empty for a walkover. A set decided by a tie-break appears as `7-6`, without the tie-break points. A deciding set such as `10-8` is a match tie-break to 10 points played instead of a third set. |
| `status` | How the match ended: `completed` (played to the end), `retired` (a player retired during the match) or `walkover` (not played; the winner advanced without playing). See «Retirements and walkovers». |
| `p1_closing_odds`, `p2_closing_odds` | Decimal closing odds to win the match, for each player. A market average that includes the bookmakers' margin (see «Closing odds»). Always greater than 1. |
| `bookmakers_in_avg` | Number of bookmakers in the average, when we compute it ourselves from each bookmaker's odds. Empty when the average comes already computed from the source. |
| `p1_fair_prob`, `p2_fair_prob` | Each player's probability of winning implied by the odds, without the bookmakers' margin. Between 0 and 1; the two add up to 1. |
| `stats_source` | Statistics origin: `official` (official final statistics, reviewed) or `live` (collected live during the match, not reviewed afterwards; usual in ITF). Empty: no statistics. |

### Each player's statistics

Each statistic appears twice: with the prefix `p1_` for player 1 and `p2_` for player 2. All cover the whole match.

| Column | Unit | Meaning |
|---|---|---|
| `aces` | count | Aces. |
| `double_faults` | count | Double faults. |
| `first_serve_in_pct` | % (0–100) | Service points played with the first serve in. |
| `first_serve_won_pct` | % (0–100) | Points won with the first serve in. |
| `second_serve_won_pct` | % (0–100) | Points won on the second serve. |
| `return_won_pct` | % (0–100) | Return points won, over all of the opponent's service points. |
| `bp_saved` / `bp_faced` | count | Break points saved on serve, and break points faced. |
| `bp_converted` / `bp_chances` | count | Break points won on return, and break point chances. |
| `dr` | ratio | Dominance Ratio (see below). |

Percentages are computed from the match's points and rounded to one decimal.

## Closing odds: what the market average is

The odds in the file are the **average of several bookmakers' closing odds** for the match. They have two origins:

- **An average already computed by our historical odds provider.** This is the usual case: 743 of the 950 odds in the sample, which are all the ITF and Challenger odds and a third of the ATP and WTA odds. The provider publishes the average of the bookmakers it follows for each match. We do not know how many bookmakers each average includes, so `bookmakers_in_avg` is empty.
- **An average we compute ourselves** from each bookmaker's closing odds. In the sample these are Pinnacle and bet365, in 207 ATP and WTA matches. It is the simple average of the two, and `bookmakers_in_avg` says how many are included: 2, or 1 in the 8 matches where only one of them was available.

**Margin:** the average **does include margin**, because it averages odds that include it. In the sample, `1/p1_closing_odds + 1/p2_closing_odds` has a median of 1.074 for the provider's averages (a 7.4 % margin) and 1.040 for the Pinnacle and bet365 average. The fair probability removes it. In 2 matches of the sample the sum is below 1; this can happen with an average of different bookmakers, but keep it in mind.

**Closing time:** both origins publish these odds as closing odds, that is, the last odds before the match starts. **We do not know the exact time** they were taken: we collected them from a historical record after the matches were played, so we do not have each quote's time. When a match has quotes timed before its start, we use each bookmaker's last one.

## Fair probability: how it is computed

Odds include the bookmaker's margin: `1/p1_closing_odds + 1/p2_closing_odds` is above 1. To remove it we use the **power method**: find the exponent *k* such that

    (1/p1_closing_odds)^k + (1/p2_closing_odds)^k = 1

and then `p1_fair_prob = (1/p1_closing_odds)^k` and `p2_fair_prob = (1/p2_closing_odds)^k`. Unlike splitting the margin equally, this method removes more margin from the underdog, where bookmakers usually load it. It is the same method the TennisSharp website uses.

## Dominance Ratio: how it is computed

    DR = (% of return points won) / (% of service points lost)

A DR above 1 means the player won, proportionally, more points on return than they lost on serve. 1.00 means an even match. Player 1's and player 2's DR are not exact inverses.

**The DR comes from the statistics of that same match.** Use it to analyse how the match was played, or to build a player's level from their previous matches. **It cannot predict that match**: it is only known once the match is over. The same applies to the other statistics in the row: a model that predicts a match should use only statistics from matches played before it.

## Full dataset coverage by year

Share of each year's finished singles matches that have closing odds and statistics. All of them have results.

| Year | ATP matches | ATP odds | ATP stats | Challenger matches | Challenger odds | Challenger stats | WTA matches | WTA odds | WTA stats | ITF matches | ITF odds | ITF stats |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2009 | 4,515 | 73 % | 88 % | 8,749 | 51 % | 81 % | 4,080 | 68 % | — | — | — | — |
| 2010 | 4,502 | 76 % | 90 % | 8,299 | 55 % | 82 % | 4,239 | 72 % | — | — | — | — |
| 2011 | 4,567 | 85 % | 86 % | 7,954 | 54 % | 84 % | 4,144 | 84 % | — | — | — | — |
| 2012 | 4,510 | 91 % | 90 % | 7,985 | 53 % | 89 % | 4,070 | 92 % | — | — | — | — |
| 2013 | 4,518 | 96 % | 90 % | 7,940 | 60 % | 89 % | 4,098 | 97 % | — | — | — | — |
| 2014 | 4,280 | 99 % | 90 % | 8,006 | 79 % | 90 % | 3,995 | 98 % | — | — | — | — |
| 2015 | 4,493 | 99 % | 91 % | 8,186 | 89 % | 93 % | 4,153 | 99 % | — | — | — | — |
| 2016 | 3,943 | 99 % | 91 % | 8,621 | 94 % | 93 % | 4,212 | 99 % | — | — | — | — |
| 2017 | 3,955 | 99 % | 94 % | 8,088 | 96 % | 94 % | 4,132 | 99 % | 50 % | — | — | — |
| 2018 | 3,957 | 99 % | 96 % | 8,810 | 95 % | 95 % | 4,023 | 100 % | 44 % | — | — | — |
| 2019 | 3,849 | 99 % | 97 % | 7,673 | 99 % | 85 % | 3,958 | 99 % | 46 % | 57,221 | 68 % | — |
| 2020 | 1,902 | 99 % | 99 % | 2,669 | 98 % | 96 % | 1,724 | 99 % | 59 % | 18,203 | 62 % | 44 % |
| 2021 | 3,778 | 99 % | 95 % | 6,289 | 99 % | 97 % | 3,789 | 99 % | 62 % | 49,879 | 64 % | 44 % |
| 2022 | 3,967 | 99 % | 99 % | 8,885 | 99 % | 98 % | 3,803 | 99 % | 78 % | 66,012 | 74 % | 46 % |
| 2023 | 4,050 | 99 % | 97 % | 9,547 | 99 % | 99 % | 3,895 | 99 % | 83 % | 72,032 | 71 % | 46 % |
| 2024 | 4,075 | 99 % | 98 % | 10,100 | 99 % | 97 % | 3,922 | 99 % | 88 % | 76,122 | 63 % | 46 % |
| 2025 | 3,878 | 99 % | 99 % | 10,361 | 99 % | 99 % | 3,803 | 99 % | 96 % | 79,428 | 58 % | 46 % |
| 2026 | 3,879 | 99 % | 98 % | 11,623 | 98 % | 99 % | 3,878 | 99 % | 98 % | 71,844 | 61 % | 52 % |

«—» means no data for that tour that year, or statistics in under 5 % of matches. 2020 has fewer matches because of the pandemic. 2026 runs to November.

## players.csv (players)

One row per player appearing in `matches.csv`.

| Column | Meaning |
|---|---|
| `player_id` | Player's TennisSharp ID. The same as in `matches.csv`. |
| `name` | Full name. |
| `country` | Two-letter ISO country code (`ES`, `AR`…). |
| `birth_year` | Year of birth (only the year, not the full date). |
| `itf_id` | Player's ITF ID. Empty if we have not linked it. |
