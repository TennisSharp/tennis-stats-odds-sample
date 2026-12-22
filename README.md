# TennisSharp: free sample of tennis match data

1,025 singles matches from 2025 across ITF, Challenger, ATP and WTA, with serve and return statistics, closing odds and Dominance Ratio. Use it to check the format and the quality of the data before buying the full dataset.

*Versión en español: [LEEME.md](LEEME.md) and [diccionario.md](diccionario.md).*

## What makes it different

- **Serve/return stats and closing odds in the same row.** Each match has its result, each player's closing odds, the no-margin (fair) probability and both players' statistics: aces, double faults, first and second serve, return, break points and Dominance Ratio.
- **ITF included.** ITF closing odds from 2019, in 58–74 % of each year's matches, and ITF statistics from 2020, in about half of them (44–52 %). Covers M15, M25, W15, W35, W50, W75 and W100.
- **One player ID across all tours.** A player who starts at an M15 and reaches the ATP Tour keeps the same ID, so you can follow a whole career without matching names. When we have it, the player's official ITF ID is included too.

## Coverage of the full dataset

| Tour | Results | Closing odds | Statistics |
|---|---|---|---|
| ITF | from 2019 | from 2019 (58–74 % of matches) | from 2020 (44–52 %) |
| Challenger | from 2009 | from 2009 (51–60 % until 2013, over 94 % from 2016) | from 2009 (81–95 %; 97–99 % from 2021) |
| ATP | from 2009 | from 2009 (73 % in 2009, 99 % from 2014) | from 2009 (86–91 % until 2016; 95–99 % from 2019) |
| WTA | from 2009 | from 2009 (68 % in 2009, 99 % from 2015) | from 2017 (44–62 % until 2021; 96–98 % in 2025–2026) |

Percentages are the share of each year's finished singles matches that have that data. The year-by-year breakdown is in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

## What is in this sample

| File | Contents |
|---|---|
| `partidos.csv`, `partidos.parquet` | 1,025 matches from 2025: match status, result, set-by-set score, closing odds for each player, fair probability and each player's serve and return statistics with their Dominance Ratio. |
| `jugadores.csv`, `jugadores.parquet` | The 1,325 players in those matches: name, country, year of birth and ITF ID. |
| `DATA_DICTIONARY.md` | Every column, its unit, where the odds come from, how the fair probability and the Dominance Ratio are computed, and what an empty cell means. |

Column names are in Spanish; `DATA_DICTIONARY.md` explains each one in English.

| Tour | Matches | Categories |
|---|---|---|
| ITF | 410 | M15 146, W15 95, M25 77, W35 50, W75 18, W50 17, W100 7 (in proportion to each category's 2025 matches) |
| Challenger | 307 | Challenger |
| ATP | 154 | Grand Slam, Masters 1000, ATP 500, ATP 250 |
| WTA | 154 | Grand Slam, WTA 1000, WTA 500, WTA 250 |

Matches were drawn at random: 1,000 completed matches, 20 retirements and 5 walkovers, marked in the `estado` column. Qualifying and main-draw matches are included; doubles are not.

**About the sample:** in ATP, WTA and Challenger almost every 2025 match has odds and statistics, and so does the sample. ITF is different. Among the 400 completed ITF matches in the sample, 50 have no odds (12.5 %) and 80 have no statistics (20 %), so you can see what such a match looks like. Even so, the sample is more complete than ITF as a whole: across all 2025 ITF matches, about 58 % have odds and about 46 % have statistics.

## Loading the data in Python

With pandas:

```python
import pandas as pd

matches = pd.read_parquet("partidos.parquet")   # or pd.read_csv("partidos.csv")
players = pd.read_parquet("jugadores.parquet")

completed = matches[matches["estado"] == "terminado"]
itf = completed[completed["circuito"] == "ITF"]
print(itf[["fecha", "torneo", "cuota_cierre_j1", "prob_justa_j1", "j1_dr"]].head())
```

With DuckDB:

```python
import duckdb

duckdb.sql("""
    SELECT circuito,
           count(*)                         AS matches,
           avg(j1_pct_ganados_resto)        AS avg_return_points_won_p1,
           avg(prob_justa_j1)               AS avg_fair_prob_p1
    FROM 'partidos.parquet'
    WHERE estado = 'terminado'
    GROUP BY circuito
    ORDER BY matches DESC
""").show()
```

## Licence

Free for personal and research use. Redistribution and commercial use are not allowed. See [LICENSE.md](LICENSE.md).

## Full dataset

Full dataset: historical snapshot 99 €, historical + 12 monthly updates 249 €.

More information: https://tennissharp.com
