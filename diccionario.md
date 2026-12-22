# Diccionario de datos

Cada fichero va en dos formatos con los mismos datos: CSV (`matches.csv`, `players.csv`) y Parquet (`matches.parquet`, `players.parquet`).

- **CSV:** UTF-8, separado por comas y con cabecera. Los decimales llevan punto y las fechas siguen el formato `AAAA-MM-DD`.
- **Parquet:** cada columna lleva su tipo. Los identificadores y los textos son texto, las fechas son fechas, los recuentos son enteros y las cuotas, probabilidades y porcentajes son decimales. Un hueco vacío del CSV es un nulo en Parquet.

## Nombres en inglés

Las columnas, los ficheros y los valores de texto están en inglés, en `snake_case`, con `p1_` y `p2_` para el jugador 1 y el jugador 2. Este diccionario los explica en castellano. Equivalencias con los nombres de la versión anterior de la muestra:

| Antes | Ahora |
|---|---|
| `partidos.csv` / `.parquet` | `matches.csv` / `.parquet` |
| `jugadores.csv` / `.parquet` | `players.csv` / `.parquet` |
| `circuito`, `fecha`, `torneo`, `torneo_nombre_completo`, `categoria` | `tour`, `date`, `tournament`, `tournament_full_name`, `category` |
| `superficie`, `fase`, `ronda`, `marcador`, `estado` | `surface`, `draw`, `round`, `score`, `status` |
| `jugador_1_id`, `jugador_2_id`, `ganador_id` | `p1_id`, `p2_id`, `winner_id` |
| `cuota_cierre_j1` / `_j2`, `prob_justa_j1` / `_j2`, `casas_en_media` | `p1_closing_odds` / `p2_…`, `p1_fair_prob` / `p2_…`, `bookmakers_in_avg` |
| `estadisticas_origen` | `stats_source` |
| `j1_aces`, `j1_dobles_faltas`, `j1_pct_primer_saque` | `p1_aces`, `p1_double_faults`, `p1_first_serve_in_pct` |
| `j1_pct_ganados_1er_saque`, `j1_pct_ganados_2o_saque`, `j1_pct_ganados_resto` | `p1_first_serve_won_pct`, `p1_second_serve_won_pct`, `p1_return_won_pct` |
| `j1_bp_salvados`, `j1_bp_enfrentados`, `j1_bp_convertidos`, `j1_bp_oportunidades`, `j1_dr` | `p1_bp_saved`, `p1_bp_faced`, `p1_bp_converted`, `p1_bp_chances`, `p1_dr` |
| `jugador_id`, `nombre`, `pais`, `anio_nacimiento`, `itf_id` | `player_id`, `name`, `country`, `birth_year`, `itf_id` |
| superficie `dura` / `tierra` / `hierba` / `moqueta` | `hard` / `clay` / `grass` / `carpet` |
| fase `cuadro principal` / `previa` | `main` / `qualifying` |
| estado `terminado` / `retirada` / `walkover` | `completed` / `retired` / `walkover` |
| estadísticas `corregida` / `directo` | `official` / `live` |

Las columnas del jugador 2 siguen el mismo patrón con `p2_`. Las rondas, categorías y circuitos no cambian.

## Un hueco vacío

Una celda vacía significa que **no tenemos ese dato**, nunca que valga cero. Un cero escrito es un cero real: por ejemplo, 0 aces.

- **Estadísticas vacías en todo el partido:** no tenemos estadísticas de ese partido. En la muestra pasa en el 20 % de los partidos ITF, porque así ocurre en una parte real de los ITF.
- **Una estadística vacía suelta:** la fuente no dio ese valor, o no se puede calcular. Por ejemplo, un porcentaje sobre 0 puntos.
- **Cuotas y probabilidad justa vacías:** no tenemos cuota de cierre de ese partido. Pasa en parte de los ITF.
- **`bookmakers_in_avg` vacío:** la cuota es una media ya calculada por el proveedor, y no sabemos cuántas casas entran en ella.

## Retiradas y walkovers

La muestra trae 20 partidos con `status` = `retired` y 5 con `walkover`, repartidos entre los cuatro circuitos. En todos, `winner_id` es el jugador que pasó de ronda.

- **Retirada:** el ganador es el jugador que **no** se retiró. El marcador es el del momento en que se paró el partido, así que puede no tener sentido como resultado: `6-4 0-0` o `7-5` con un set a medias. Las estadísticas, cuando las hay, cuentan solo lo jugado. La cuota es la de cierre antes de empezar. Cada casa liquida las retiradas a su manera: unas pagan al que pasa y otras anulan la apuesta si no se completa un set.
- **Walkover:** no se jugó ningún punto. No hay marcador ni estadísticas, y en la muestra tampoco hay cuota: las casas suelen retirar el partido o anular las apuestas.

Para estudios de resultados o de rendimiento, lo normal es filtrar `status` = `completed`.

## Tie-breaks sin puntos

Los sets que acabaron en tie-break aparecen como `7-6` o `6-7`, **sin los puntos del tie-break** (no `7-6(5)`). No tenemos esos puntos en ningún partido de la muestra.

## matches.csv

Una fila por partido. El jugador 1 y el jugador 2 siguen el orden del cuadro; no indican quién es el favorito ni quién ganó.

| Columna | Significado |
|---|---|
| `match_id` | Identificador del partido en TennisSharp (UUID). Es único en el fichero. |
| `tour` | `ATP`, `WTA`, `Challenger` o `ITF`. |
| `date` | Día en que se jugó el partido. |
| `tournament` | Nombre corto del torneo, normalmente la ciudad: `Miami`, `Queen's Club`, `Antalya 32`. Los cuatro Grand Slam van con su nombre: `Australian Open`, `Roland Garros`, `Wimbledon`, `US Open`. El número detrás de la ciudad distingue las semanas de un mismo lugar. |
| `tournament_full_name` | Nombre del torneo tal como lo publica la fuente, con patrocinador y país: `Miami Open presented by Itaú - Miami, FL, USA`. |
| `category` | Nivel del torneo: `atp-250`, `atp-500`, `atp-masters-1000`, `grand-slam`, `wta-250`, `wta-500`, `wta-1000`, `challenger`, o la categoría ITF (`M15`, `M25`, `W15`, `W35`, `W50`, `W75`, `W100`). |
| `surface` | Superficie: `hard` (dura), `clay` (tierra), `grass` (hierba) o `carpet` (moqueta). |
| `draw` | Cuadro: `main` (cuadro principal) o `qualifying` (previa o qualy). |
| `round` | `Q1`–`Q3` en la previa. En el cuadro principal: `R128`, `R64`, `R32`, `R16`, `QF` (cuartos), `SF` (semifinal), `F` (final). |
| `p1_id`, `p2_id` | Identificador de cada jugador en TennisSharp. Sus datos están en `players.csv`. |
| `winner_id` | Identificador del ganador. Siempre es uno de los dos jugadores. |
| `score` | Juegos de cada set separados por espacios, siempre del jugador 1 primero. En una retirada, el marcador se queda en el momento en que se paró el partido: `6-3 1-0`. En un walkover va vacío. Un set que acabó en tie-break aparece como `7-6`, sin los puntos del tie-break. Un set decisivo como `10-8` es un super tie-break a 10 puntos jugado en lugar del tercer set. |
| `status` | Cómo acabó el partido: `completed` (terminado: se jugó entero), `retired` (retirada: un jugador se retiró durante el partido) o `walkover` (no llegó a jugarse y el ganador pasó sin jugar). Ver «Retiradas y walkovers». |
| `p1_closing_odds`, `p2_closing_odds` | Cuota decimal de cierre a ganador del partido, de cada jugador. Es una media de mercado y lleva el margen de las casas (ver «Cuota de cierre»). Siempre es mayor que 1. |
| `bookmakers_in_avg` | Número de casas de apuestas que entran en la media, cuando la calculamos nosotros con las cuotas de cada casa. Vacío cuando la media viene ya hecha de la fuente. |
| `p1_fair_prob`, `p2_fair_prob` | Probabilidad de ganar de cada jugador según la cuota, sin el margen de la casa. Entre 0 y 1; las dos suman 1. |
| `stats_source` | Origen de las estadísticas. `official`: estadísticas oficiales finales, revisadas. `live` (directo): estadísticas recogidas durante el partido, sin revisión posterior. Es lo habitual en ITF. Vacío: sin estadísticas. |

### Estadísticas de cada jugador

Cada estadística aparece dos veces: con el prefijo `p1_` para el jugador 1 y con `p2_` para el jugador 2. Todas cuentan el partido completo.

| Columna | Unidad | Significado |
|---|---|---|
| `aces` | número | Aces. |
| `double_faults` | número | Dobles faltas. |
| `first_serve_in_pct` | % (0–100) | Puntos al saque jugados con primer saque dentro. |
| `first_serve_won_pct` | % (0–100) | Puntos ganados con el primer saque dentro. |
| `second_serve_won_pct` | % (0–100) | Puntos ganados con segundo saque. |
| `return_won_pct` | % (0–100) | Puntos ganados al resto, sobre todos los puntos al saque del rival. |
| `bp_saved` / `bp_faced` | número | Bolas de break salvadas al saque, y bolas de break concedidas en total. |
| `bp_converted` / `bp_chances` | número | Bolas de break ganadas al resto, y bolas de break conseguidas en total. |
| `dr` | ratio | Dominance ratio (ver abajo). |

Los porcentajes se calculan con los puntos del partido y se redondean a un decimal.

## Cuota de cierre: qué es la media de mercado

La cuota del fichero es la **media de las cuotas de cierre de varias casas de apuestas** para ese partido. Tiene dos orígenes:

- **Una media ya calculada por nuestro proveedor de cuotas históricas.** Es lo más habitual: 743 de las 950 cuotas de la muestra, que son todas las de ITF y Challenger y un tercio de las de ATP y WTA. El proveedor publica la media de las casas que sigue en cada partido. No sabemos cuántas casas entran en cada media, así que `bookmakers_in_avg` queda vacío.
- **La media que calculamos nosotros** con las cuotas de cierre de cada casa. En la muestra son Pinnacle y bet365, en 207 partidos ATP y WTA. Es la media simple de las dos casas, y `bookmakers_in_avg` dice cuántas entran: 2, o 1 en los 8 partidos en que solo había una de ellas.

**Margen:** la media **sí lleva margen**, porque es la media de cuotas de casas que lo llevan. En la muestra, `1/p1_closing_odds + 1/p2_closing_odds` da una mediana de 1,074 en las medias del proveedor (un 7,4 % de margen) y de 1,040 en la media de Pinnacle y bet365. Para quitarlo está la probabilidad justa. En 2 partidos de la muestra la suma baja de 1. Puede pasar en una media de casas distintas, pero conviene tenerlo en cuenta.

**Hora del cierre:** los dos orígenes publican estas cuotas como cuotas de cierre, es decir, las últimas antes de empezar el partido. **No sabemos la hora exacta** a la que se tomaron: las recogimos de un histórico después de jugarse el partido, así que no tenemos la hora de cada cuota. Si de un mismo partido tenemos cuotas con hora anterior al inicio, usamos la última de cada casa.

## Probabilidad justa: cómo se calcula

Una cuota lleva incluido el margen de la casa: `1/p1_closing_odds + 1/p2_closing_odds` da más de 1. Para quitarlo usamos el **método de la potencia**: se busca el exponente *k* que cumple

    (1/p1_closing_odds)^k + (1/p2_closing_odds)^k = 1

y entonces `p1_fair_prob = (1/p1_closing_odds)^k` y `p2_fair_prob = (1/p2_closing_odds)^k`. A diferencia de repartir el margen a partes iguales, este método le quita más margen al no favorito, que es donde las casas suelen cargarlo. Es el mismo método que usa la web de TennisSharp.

## DR (dominance ratio): cómo se calcula

    DR = (% de puntos ganados al resto) / (% de puntos perdidos al saque)

Un DR por encima de 1 significa que el jugador ganó al resto, en proporción, más puntos de los que perdió con su saque. Un 1,00 indica un partido igualado. El DR del jugador 1 y el del jugador 2 no son inversos exactos.

**El DR sale de las estadísticas de ese mismo partido.** Sirve para analizar cómo se jugó o para construir el nivel de un jugador con sus partidos anteriores. **No sirve para predecir ese partido**: se conoce cuando el partido ya ha terminado. Lo mismo vale para el resto de estadísticas de la fila: para un modelo que prediga un partido, usa solo las de partidos jugados antes.

## Cobertura del paquete completo por año

Qué parte de los partidos individuales terminados de cada año tiene cuota de cierre y estadísticas. Hay resultados de todos ellos.

| Año | ATP partidos | ATP cuota | ATP estad. | Challenger partidos | Challenger cuota | Challenger estad. | WTA partidos | WTA cuota | WTA estad. | ITF partidos | ITF cuota | ITF estad. |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2009 | 4.515 | 73 % | 88 % | 8.749 | 51 % | 81 % | 4.080 | 68 % | — | — | — | — |
| 2010 | 4.502 | 76 % | 90 % | 8.299 | 55 % | 82 % | 4.239 | 72 % | — | — | — | — |
| 2011 | 4.567 | 85 % | 86 % | 7.954 | 54 % | 84 % | 4.144 | 84 % | — | — | — | — |
| 2012 | 4.510 | 91 % | 90 % | 7.985 | 53 % | 89 % | 4.070 | 92 % | — | — | — | — |
| 2013 | 4.518 | 96 % | 90 % | 7.940 | 60 % | 89 % | 4.098 | 97 % | — | — | — | — |
| 2014 | 4.280 | 99 % | 90 % | 8.006 | 79 % | 90 % | 3.995 | 98 % | — | — | — | — |
| 2015 | 4.493 | 99 % | 91 % | 8.186 | 89 % | 93 % | 4.153 | 99 % | — | — | — | — |
| 2016 | 3.943 | 99 % | 91 % | 8.621 | 94 % | 93 % | 4.212 | 99 % | — | — | — | — |
| 2017 | 3.955 | 99 % | 94 % | 8.088 | 96 % | 94 % | 4.132 | 99 % | 50 % | — | — | — |
| 2018 | 3.957 | 99 % | 96 % | 8.810 | 95 % | 95 % | 4.023 | 100 % | 44 % | — | — | — |
| 2019 | 3.849 | 99 % | 97 % | 7.673 | 99 % | 85 % | 3.958 | 99 % | 46 % | 57.221 | 68 % | — |
| 2020 | 1.902 | 99 % | 99 % | 2.669 | 98 % | 96 % | 1.724 | 99 % | 59 % | 18.203 | 62 % | 44 % |
| 2021 | 3.778 | 99 % | 95 % | 6.289 | 99 % | 97 % | 3.789 | 99 % | 62 % | 49.879 | 64 % | 44 % |
| 2022 | 3.967 | 99 % | 99 % | 8.885 | 99 % | 98 % | 3.803 | 99 % | 78 % | 66.012 | 74 % | 46 % |
| 2023 | 4.050 | 99 % | 97 % | 9.547 | 99 % | 99 % | 3.895 | 99 % | 83 % | 72.032 | 71 % | 46 % |
| 2024 | 4.075 | 99 % | 98 % | 10.100 | 99 % | 97 % | 3.922 | 99 % | 88 % | 76.122 | 63 % | 46 % |
| 2025 | 3.878 | 99 % | 99 % | 10.361 | 99 % | 99 % | 3.803 | 99 % | 96 % | 79.428 | 58 % | 46 % |
| 2026 | 3.879 | 99 % | 98 % | 11.623 | 98 % | 99 % | 3.878 | 99 % | 98 % | 71.844 | 61 % | 52 % |

«—» significa que no hay datos de ese circuito ese año, o que las estadísticas no llegan al 5 % de los partidos. 2020 tiene menos partidos por la pandemia. 2026 llega hasta noviembre.

## players.csv

Una fila por jugador que aparece en `matches.csv`.

| Columna | Significado |
|---|---|
| `player_id` | Identificador del jugador en TennisSharp. Es el mismo que en `matches.csv`. |
| `name` | Nombre completo. |
| `country` | Código de país ISO de 2 letras (`ES`, `AR`…). |
| `birth_year` | Año de nacimiento (solo el año, no la fecha completa). |
| `itf_id` | Identificador del jugador en la ITF. Vacío si no lo tenemos enlazado. |
