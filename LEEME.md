# TennisSharp: muestra gratuita del paquete de datos de tenis

## Lo que nos diferencia

- **Estadísticas de saque y resto junto a la cuota de cierre, en la misma fila.** Cada partido trae su resultado, la cuota de cierre de cada jugador, la probabilidad justa sin margen y las estadísticas de los dos: aces, dobles faltas, primer y segundo saque, resto, bolas de break y DR.
- **También en ITF.** Hay cuotas de cierre desde 2019, en el 58–74 % de los partidos de cada año, y estadísticas desde 2020, en torno a la mitad (44–52 %). Cubre M15, M25, W15, W35, W50, W75 y W100.
- **Un solo ID por jugador en todos los circuitos:** el jugador que empieza en un M15 y llega al ATP conserva el mismo identificador. Puedes seguir toda su carrera sin cruzar nombres. Si lo tenemos, también va su identificador oficial de la ITF.

## Como complemento: Challenger, ATP y WTA

| Circuito | Resultados | Cuotas de cierre | Estadísticas |
|---|---|---|---|
| Challenger | desde 2009 | desde 2009 (51–60 % hasta 2013, más del 94 % desde 2016) | desde 2009 (81–95 %; 97–99 % desde 2021) |
| ATP | desde 2009 | desde 2009 (73 % en 2009, 99 % desde 2014) | desde 2009 (86–91 % hasta 2016; 95–99 % desde 2019) |
| WTA | desde 2009 | desde 2009 (68 % en 2009, 99 % desde 2015) | desde 2017 (44–62 % hasta 2021; 96–98 % en 2025–2026) |

Los porcentajes indican qué parte de los partidos de cada año trae ese dato. El detalle año a año de los cuatro circuitos está en `diccionario.md`.

## Qué incluye esta muestra

1.025 partidos individuales de 2025 elegidos al azar: 1.000 jugados completos, 20 con retirada y 5 walkovers. Sirve para ver el formato y la calidad de los datos antes de comprar el paquete completo.

| Fichero | Contenido |
|---|---|
| `matches.csv` y `matches.parquet` | 1.025 partidos de 2025: estado del partido, resultado, marcador por sets, cuota de cierre de cada jugador, probabilidad justa sin margen y estadísticas de saque y resto de cada jugador, con su DR. |
| `players.csv` y `players.parquet` | Los 1.325 jugadores y jugadoras de esos partidos: nombre, país, año de nacimiento e identificador ITF. |
| `diccionario.md` | Qué significa cada columna, en qué unidad está, de dónde salen las cuotas, cómo calculamos la probabilidad justa y el DR, y qué quiere decir un hueco vacío. |

Los ficheros, las columnas y los valores de texto están en inglés (por ejemplo `tour`, `date`, `p1_closing_odds`, `status` = `completed`). En `diccionario.md` se explica cada nombre en castellano, con su equivalencia con los nombres anteriores.

**Reparto de los 1.025 partidos:**

| Circuito | Partidos | Categorías |
|---|---|---|
| ITF | 410 | M15 146, W15 95, M25 77, W35 50, W75 18, W50 17, W100 7 (en proporción a los partidos de cada categoría en 2025) |
| Challenger | 307 | Challenger |
| ATP | 154 | Grand Slam, Masters 1000, ATP 500 y ATP 250 |
| WTA | 154 | Grand Slam, WTA 1000, WTA 500 y WTA 250 |

Incluye partidos de la previa (qualy) y del cuadro principal. De cada circuito hay unos pocos partidos con retirada o walkover, marcados en la columna `status`: ITF 8 y 2, Challenger 6 y 1, ATP 3 y 1, WTA 3 y 1. No incluye dobles.

**Sobre la muestra:** los porcentajes de este párrafo cuentan solo los 1.000 partidos jugados completos. En ATP, WTA y Challenger casi todos los partidos de 2025 tienen cuota y estadísticas, y la muestra también. En ITF no es así: en la muestra, 50 de los 400 partidos ITF no tienen cuota (12,5 %) y 80 no tienen estadísticas (20 %). Los dejamos a propósito para que veas cómo es un partido sin esos datos. Aun así, la muestra ITF está más completa que el conjunto: en todo el ITF de 2025 hay cuota en torno al 58 % de los partidos y estadísticas en torno al 46 %.

El paquete completo usa las mismas columnas y los mismos identificadores que esta muestra, así que lo que pruebes con ella te servirá con el paquete completo.

Más información y compra: https://tennissharp.com/datos
