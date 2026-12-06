# TP Final — Simulación (UTN)

Trabajo Práctico Final de Simulación. Está basado en el trabajo que hicimos para el **TP 4** (simulación evento a evento de una
estación de carga de vehículos eléctricos), pero con un modelo bastante más complejo: red de estaciones con
expansión dinámica, demanda variable por franja horaria y por año, fallas/mantenimiento de cargadores
y análisis económico.

- Propuesta aprobada: [Propuesta_TP-FINAL.md](Propuesta_TP-FINAL.md) — fuente de verdad del modelo
  (variables, eventos, condiciones). Si se corrige el modelo, se corrige ahí.
- Base de código del TP 4: [TP 4 Simu.ipynb](TP%204%20Simu.ipynb) — ajuste de FDPs + motor evento a evento simple.

**Título:** *Estudio de la eficiencia técnica, operativa y financiera en la infraestructura de una
estación de carga de vehículos eléctricos a través de la simulación de eventos discretos en CABA.*

Equipo: Carlana Rivero, Loglen, Millán, Ojeda Cabrera.

## Entregable y forma de trabajo

- El entregable es **uno o varios notebooks** de Google Colab, que se ejecutan con el **MCP de Google
  Colab** (el entorno de referencia es Colab, no local).
  - El server está declarado en [.mcp.json](.mcp.json) (`colab-mcp`, oficial de Google) y se invoca
    como `python -m uv tool run git+https://github.com/googlecolab/colab-mcp`. Único requisito:
    `pip install uv` (el paquete de PyPI, no el instalador standalone) y aprobar el server del
    proyecto al iniciar Claude Code. Se usa `python -m uv` en lugar de `uvx` porque el ejecutable de
    `uv` no queda en el PATH tras `pip install --user`, y `python` sí está: así el `.mcp.json` no
    depende de rutas de una máquina concreta. Ver [README.md](README.md). Si el MCP no está
    disponible, avisar antes de improvisar un workaround.
- Todo el contenido (markdown, comentarios, nombres, prints) va en **español rioplatense**, con tono de
  informe técnico universitario: claro y ordenado, **sin tono de tutorial** ni explicaciones didácticas.
- No inventar datos. Si falta un dato, se adopta un supuesto razonable y se lo deja **explicitado en el
  notebook** (celda markdown corta con la suposición y su justificación).
- La nomenclatura del código debe coincidir con la de la propuesta (siglas en mayúscula, ver tablas de
  abajo). Si se cambia una sigla o su significado, actualizar también la propuesta.

### Versión local del notebook

[TP Final Simu (local).ipynb](TP%20Final%20Simu%20%28local%29.ipynb) es la versión de
[TP Final Simu.ipynb](TP%20Final%20Simu.ipynb) que se ejecuta desde VS Code, sin Colab, con el entorno
de uv (`uv sync` sobre [pyproject.toml](pyproject.toml), kernel del `.venv`). El entorno de referencia
sigue siendo Colab.

Los dos notebooks tienen **las mismas celdas, en el mismo orden**, y difieren sólo en las celdas de
entorno:

| Celda | Colab | Local |
|---|---|---|
| Montaje de Drive (antes de la sección 1) | `drive.mount('/content/drive')` | Chequea que el directorio de trabajo sea la raíz del repositorio |
| `pip install fitter` (sección 1) | Instala `fitter` | Sólo un comentario: las dependencias salen de `uv sync`, y el `.venv` no trae `pip` |
| Imports (sección 1) | Además de los comunes, `multiprocessing` y `ProcessPoolExecutor` | Además de los comunes, `joblib` (`Parallel`, `delayed`) |
| Carga de las series (2.1) | `PATH_CRECIMIENTO` en `Datos/` del Drive | `Datos/` en la raíz del repositorio, igual que el dataset de la sección 3 |
| Carga del dataset (sección 3) | `PATH_DATOS` en el Drive | `Datos/` en la raíz del repositorio: copia local de los datasets de Drive |
| `ejecutar_en_paralelo` (sección 4; la usan los ajustes de FDPs de las secciones 4 a 6) | `ProcessPoolExecutor` con `fork` | `joblib.Parallel` |

**Regla: los dos notebooks están siempre sincronizados.**

- Todo cambio en uno se replica en el otro en el mismo cambio y en el mismo commit, en la misma celda y
  en la misma posición.
- Fuera de las celdas de la tabla, el contenido de cada celda es idéntico en los dos. Una diferencia
  nueva sólo se admite si es de entorno (rutas, instalación, paralelismo), y se agrega a la tabla en el
  mismo cambio.
- Cada celda nueva que paralelice con `ProcessPoolExecutor` y `fork` (ajuste de FDPs, barrido de
  escenarios) lleva en la versión local su equivalente con `joblib.Parallel` y suma su fila a la tabla.
- Antes de dar un cambio por terminado se comparan los dos notebooks celda por celda: misma cantidad de
  celdas y diferencias sólo en las de la tabla.

**Regla: los dos notebooks se guardan con las salidas de la última ejecución completa de la versión local.**

- Después de correr entera la versión local, sus salidas (`outputs` y `execution_count`, sin los
  metadatos de tiempos de cada celda) se pegan en las celdas de código de los dos notebooks, en el mismo
  cambio. En el de Colab, las celdas de entorno de la tabla quedan sin salida: la de la versión local
  no es la que dan en Colab.
- Sólo se pegan en celdas cuyo código es idéntico al que se ejecutó. Si una celda de código cambió
  después de la corrida, se vuelve a correr antes de pegar. Un cambio sólo de markdown no obliga a
  volver a correr.
- Las salidas se pegan tal como salieron, errores incluidos: no se borra ni se omite la salida de una
  celda que falló.

**`KeyError` de joblib al cerrar el kernel local.** En Windows, al terminar una ejecución de la versión
local pueden aparecer, fuera de cualquier celda, uno o varios `KeyError` con rutas
`...\Temp\joblib_memmapping_folder_...` (uno por carpeta). Los produce joblib (backend `loky`) al borrar
sus carpetas temporales de memmapping cuando se apaga el kernel. No viene de ninguna celda, no deja salida en el
notebook y no afecta los resultados. En Colab no se espera, porque ahí se paraleliza con
`ProcessPoolExecutor` y no con joblib (no se verificó). Un `KeyError` que sí aparezca como salida de una celda es otro problema y se
investiga.

## Modelo a simular

Metodología: **evento a evento**, avance al próximo evento por mínimo de la TEF.

### Complejidades respecto de lo visto en clase

1. **Demanda por franja horaria**: 6 FDPs de intervalo entre arribos (3 franjas × semana / fin de semana).
   Franjas: 08:00–12:59, 13:00–19:59, 20:00–07:59. El fin de semana va del viernes a las 20:00 al domingo a
   las 19:59: la franja nocturna toma el tipo de día de la mañana en que termina (la del viernes es de fin
   de semana y la del domingo, de semana). El cambio de franja **no es un evento**: el `IA` se
   sortea con la FDP vigente al generarlo (un arribo puede caer en otra franja, sobre todo en la
   nocturna) y los acumuladores por franja y el costo de energía se **prorratean** entre las franjas
   que atraviesa cada tramo.
2. **Crecimiento a largo plazo**: curva de Gompertz `P(t) = K·e^(−b·e^(−c·t))` ajustada al parque de
   EV/PHEV de CABA, con el techo `K` = parque de automóviles de CABA × mediana del máximo histórico de la
   cuota de enchufables en las ventas de siete mercados maduros × 29 % que carga en estaciones (reemplaza a la
   logística de la propuesta original, que proyectaba una saturación irrealmente rápida; ver la sección 2
   del notebook). De ahí sale un **factor variable en el tiempo** que multiplica el IA generado
   (`P(T=0) / P(T)`, sobre el stock: achica los IA rápido en la fase de aceleración y cada vez más lento
   en la de desaceleración, hasta estabilizarse cuando el parque se satura).
3. **Múltiples estaciones y cargadores con expansión dinámica**: arranca con 1 estación y 4 cargadores.
   Cada mes ocurre un **Análisis de Expansión** que decide, por conveniencia económica, agregar un
   cargador y/o construir una estación. Topes: `CC_MAX` (cargadores por estación) y `CE_MAX` (estaciones).
   Cada estación tiene **su propio flujo de arribos** (`TPI(i)`, generado con la `IA` de la franja y el
   tipo de día vigentes): no hay un arribo global que después elija estación. Al ocurrir el arribo a la
   estación `i` se evalúa contra `PDCE` si el auto **efectivamente ingresa**; si no ingresa, es demanda
   no capturada (competencia) y no genera cola ni cuenta como arrepentimiento — `CARRUM(i)` sólo cuenta
   autos que ingresaron y se fueron por la cola única de la estación. Así la red capta `PDCE·CE` % de la demanda total, que es
   lo que acota la condición de construcción de estación.
4. **Fallas y mantenimiento**: cada cargador falla según `TFC` —el reloj de la falla corre sólo
   mientras el cargador está en servicio— y queda fuera de servicio según `TRC`. Si la falla ocurre
   con un auto cargando, ese auto **se pierde** (se va a la competencia): se cancela `TPC(i)(j)`,
   baja `CA(i)` además de `CD(i)`, la carga no se factura pero su energía entregada sí computa como
   costo (también en `CCUM`), y el auto va a `CAPF(i)`, no a `CARRUM(i)` ni a `PARR`.
   Mantenimiento preventivo cada `TMP` días por estación, que **repara los cargadores fallados** y
   **recalcula la próxima falla** de cada cargador.
5. **Estructura de costos dinámica**: precio de energía por franja (pico/valle), mantenimiento,
   cargos mensuales de la tarifa (fijo, potencia contratada y potencia adquirida) imputados en el
   cierre de cada mes, y amortización por minuto de la inversión por cargador (`CPN`) y por estación
   (`CEN`), incluida la red de `T = 0`. El pago de `CPN`/`CEN` no se registra aparte: contaría dos
   veces la inversión.

### Clasificación de variables (usar estos nombres en el código)

**Datos (FDPs)**

| Sigla | Significado |
|---|---|
| `IAS1` / `IAS2` / `IAS3` | Intervalo entre arribos, día de semana, franjas 08–13 / 13–20 / 20–08 (min) |
| `IAF1` / `IAF2` / `IAF3` | Ídem fin de semana (min) |
| `TC` | Tiempo de carga de un vehículo (min) |
| `TFC` | Tiempo hasta el fallo de un cargador, desde su reparación hasta que vuelve a fallar (min) |
| `TRC` | Tiempo para reparar un cargador (min) |

**Control** — `RC` (recaudación por carga, $/kWh), `TMP` (días entre mantenimientos preventivos),
`PDCE` (% de demanda a capturar por estación, aplicado como probabilidad de ingreso en cada arribo).

**Resultado** — por franja horaria `(i)` y mes `(m)` (`BM(i)(m)`, `PTO(i)(m)`, …) y su promedio:
`BM`/`BMP` (beneficio mensual), `PTO`/`PTOP`
(% tiempo ocioso), `PEC`/`PECP` (% espera en cola), `PPS`/`PPSP` (permanencia en el sistema),
`PARR`/`PARRP` (% arrepentimiento), `PDC`/`PDCP` (% disponibilidad de cargadores), `PAPF`/`PAPFP`
(% autos perdidos por falla). En los resultados `(i)` es la franja, no la estación, y `(m)` el mes de
30 días. Sólo cuentan los **meses completos**: el mes que corta `TF` se descarta de todo, `BM` incluido.
Los promedios son **total del horizonte sobre total del horizonte**: Σ numeradores / Σ denominadores
sobre todas las franjas y meses (p. ej. `PARRP` = arrepentidos totales / ingresos totales). `BM` es un
monto: las franjas de un mes se suman y `BMP` = beneficio total / cantidad de meses completos.

**Estado** — `CA(i)` autos en la estación `i` (cargando + en la cola única), `CD(i)` cargadores
disponibles (instalados y no fallados), `CC(i)` cargadores por estación, `CE` cantidad de estaciones.

**TEF** — `TPI(i)` (uno por estación, no uno global), `TPC(i)(j)`, `TPAE`, `TPIC(i)`, `TPCE` (global, sin índice), `TPFC(i)(j)`, `TPRC(i)(j)`, `TPMP(i)`.

**Auxiliares** — `CARRUM(i)` (arrepentidos del último mes), `ECP` (energía cargada promedio del
último mes, `ECUM / NCUM`), `CCP` (costo por carga promedio del último mes, `CCUM / NCUM`), `ECUM`
(energía de las cargas completadas en la red en el último mes), `CCUM` (costo de toda la energía
entregada en la red en el último mes, incluida la de las cargas cortadas por falla), `NCUM` (cargas
completadas en la red en el último mes), `CCR` (cargadores de la red, `Σ CC(i)`, instalados al momento
del Análisis de Expansión, fallados incluidos), `CPAACUM` (promedio de autos atendidos por cargador en
el último mes, `NCUM / CCR`; atendidos son los que completaron la carga), `CAPF(i)` (autos perdidos por
falla, acumulado de toda la corrida), `ICC(i)(j)` (instante de comienzo de la carga en curso),
`PU` (paciencia del usuario que llega, `FI·TC`), `EEU` (espera estimada por el usuario que llega),
`CTC(i)(j)` (`TC` del auto en la posición `j` de la cola de la estación `i`; `j` es posición en la cola,
no cargador; longitud `max(0, CA(i) − CD(i))`), `MCCUM(i)` (máximo de cargadores cargando a la vez en el
último mes), `PAUM(i)` (potencia adquirida del último mes, `PNC · MCCUM(i)`), `MEC` (mes en curso,
`⌊T / MIN_POR_MES⌋` en el último cierre de mes).
Seguro surjan más.

**Constantes** — `CC_MAX` (10; fuente: https://www.mdpi.com/2071-1050/14/17/11033), `CE_MAX` (15,
una estación por comuna de CABA), `CPN` (costo
puesto nuevo: $2 499 500), `CEN` (costo estación nueva con 4 cargadores: $11 348 000), `TIC` (tiempo de
instalación de cargador: 13,4 días = 19 296 min; tiempo de obra promedio de los proyectos sólo Nivel 2
de Puget Sound Energy 2025, ver sección 8.1), `PNC` (potencia nominal del cargador de referencia,
monofásico de 220 V y 32 A: 7,04 kW), `PCT` (potencia contratada por estación: `PNC · CC_MAX` = 70,4 kW, Tarifa 3), `TCE`
(tiempo de construcción de estación: 12 meses = 518 400 min, con el mes de 30 días como convención;
escenario mejorado de Atlas Public Policy 2026, contrastado con CPUC D.24-09-020, ver sección 8.1),
`PUNEN` (% de usuarios que no esperan nunca: 31 %), `FI` (factor de impaciencia: `41,7 / TCP`), `TCP`
(tiempo de carga promedio: `E[TC]` truncado). `FI` y `TCP` son fijos pero se calculan al reajustar la
FDP de `TC` en el TP final: no se reciclan los valores del TP 4.
`TIC` y `TCE` son los tiempos de obra entre la decisión del Análisis de Expansión y el evento que suma
la capacidad. `TRIC` y `TRIE` (tiempos en que la dirección espera recuperar la inversión en un cargador
y en una estación, en meses) dividen a `CPN` y `CEN` en las condiciones de expansión; como supuesto se
igualan a los tiempos de obra: `TRIC = TIC / MIN_POR_MES` ≈ 0,45 y `TRIE = TCE / MIN_POR_MES` = 12. El resto de la estructura de costos (tarifa T3
de Edenor, amortización, mantenimiento preventivo y correctivo) y los rangos de las variables de control
están en la sección 8 del notebook. Seguro surjan más.

### Eventos y condiciones

| Evento (no condicionado) | Evento condicionado que dispara | Condición |
|---|---|---|
| Ingreso de auto a estación `(i)` | Carga en cargador `(i)(j)` | `R1 < PDCE/100 && CA(i) ≤ CD(i)` |
| Carga en cargador `(i)(j)` | Carga en cargador `(i)(j)` | `CA(i) ≥ CD(i)` |
| Análisis de Expansión | Instalación de nuevo cargador `(i)` | `TPIC(i) = HV && CC(i) < CC_MAX && CARRUM(i)·(RC·ECP − CCP) > CPN / TRIC` |
| Análisis de Expansión | Construcción de nueva estación | `TPCE = HV && CE < CE_MAX && PDCE·CE < 100 && CPAACUM·4·(RC·ECP − CCP) > CEN / TRIE` |
| Falla de cargador `(i)(j)` | Reparación de cargador `(i)(j)` | `TPRC(i)(j) = HV` |
| Reparación de cargador `(i)(j)` | Carga en cargador `(i)(j)` | `CA(i) ≥ CD(i)` |
| Instalación de nuevo cargador `(i)` | Carga en cargador `(i)(j)` | `CA(i) ≥ CD(i)` |
| Mantenimiento preventivo `(i)` | Carga en cargador `(i)(j)` | `CA(i) ≥ CD(i)` |
| Construcción de nueva estación | — | — |

El arrepentimiento (balking) **no va en la TEI**: es una rama de la rutina del Ingreso, igual que el
filtro `PDCE`, y se decide **antes de actualizar el estado**. Si al llegar `CA(i) ≥ CD(i)`, el usuario
se va si `R2 < PUNEN/100 || PU ≤ EEU`, con `q = CA(i) − CD(i)`. El arrepentido **nunca entra a la
cola**: no toca `CA(i)`, suma a `CARRUM(i)` y la rutina termina sin evaluar condicionados.

Los eventos que suman capacidad (Reparación, Instalación y Mantenimiento preventivo) enganchan al
primero de la cola si hay cola: repiten la condición del fin de carga, con `CD(i)` ya actualizado; el
Mantenimiento preventivo puede devolver varios cargadores a servicio de una vez, así que evalúa la
condición una vez por cada cargador que vuelve a servicio. La Instalación agenda además `TPFC(i)(j)`
del cargador nuevo. La Construcción no dispara ninguna carga porque la estación nace
vacía (`CA(i) = 0`), pero agenda los eventos propios de la estación que crea: `TPI(i)`, `TPFC(i)(j)`
de cada uno de sus **4 cargadores** (la cantidad que supone `CPAACUM·4` en su condición) y `TPMP(i)`.

Cadena de falla: **instalación → fallo, fallo → reparación, reparación → fallo**. La Falla no agenda
la falla siguiente (mientras el cargador está fuera de servicio, `TPFC(i)(j) = HV`); la agendan la
Reparación, la Instalación y el Mantenimiento preventivo, que además repara los fallados
(`TPRC(i)(j) = HV` y `CD(i)` queda en `CC(i)`) sin sacar de servicio a ninguno. La Falla tampoco
dispara ninguna carga condicionada aunque se lleve un auto: `CA(i)` y `CD(i)` bajan juntos y el
invariante `autos cargando = min(CA(i), CD(i))` se sostiene solo.

El Análisis de Expansión, como parte de su actualización de estado, cierra el mes: calcula
`ECP = ECUM / NCUM`, `CCP = CCUM / NCUM` y `CPAACUM = NCUM / CCR`, evalúa las condiciones y después
**resetea `CARRUM(i)`, `ECUM`, `CCUM` y `NCUM`**: son acumuladores del último mes y si no vuelven a
cero crecen de forma monótona y las condiciones de expansión se vuelven cada vez más fáciles de
cumplir. `RC·ECP − CCP` es el margen energético por carga vendida con los valores de la simulación
(recaudación del mes menos el costo de toda su energía, sobre las cargas completadas), no con
promedios del dataset; la instalación lo aplica a los arrepentidos aunque sus cargas sean más cortas,
porque es el dato que tiene quien aprueba la inversión. El margen del mes se compara con la inversión
dividida por su horizonte de recupero (`CPN / TRIC`, `CEN / TRIE`): se aprueba si, al ritmo del último
mes, la inversión se recupera en ese plazo. Una carga completada suma en el mes en que
termina; una cortada por falla suma su costo en el mes de la falla. El caso `NCUM = 0` no se
contempla. Al disparar cada expansión agenda
`TPIC(i) = T + TIC` y `TPCE = T + TCE`, que son los tiempos de obra que les dan sentido a las guardas
`TPIC(i) = HV` y `TPCE = HV` ("no hay obra pendiente").

**Cierre de mes** (facturación; no es el cierre de los acumuladores de expansión del Análisis de
Expansión). No es un evento ni va en el Análisis de Expansión: **todas las rutinas de eventos**, antes
de actualizar su estado, comparan `⌊T / MIN_POR_MES⌋` con `MEC`, y si cambió cierran el mes: imputan a
cada estación construida `CFM + CPC·PCT` por el mes completo (aunque se haya construido en ese mes; no
se prorratea por minuto) y `CPA·PAUM(i)`; calculan el beneficio del mes (recaudación − energía −
mantenimiento − amortización − cargos mensuales), con los cargos mensuales repartidos entre las
franjas por sus horas (5, 7 y 12 de 24) para `BM(i)(m)` y la amortización prorrateada por tramo con
`minutos_por_franja`; vuelven `MCCUM(i)` a
`min(CA(i), CD(i))` y avanzan `MEC`. `MCCUM(i)` se actualiza al empezar cada carga. Un evento en
`T = k·MIN_POR_MES` ya es del mes nuevo (primero se cierra el anterior). El primer Análisis de
Expansión es en `T = MIN_POR_MES` y los siguientes cada mes, así que todo mes empieza con un evento en su
borde: el tramo `[T_anterior, T)` que termina ahí es del mes que se cierra y se acumula antes del
cierre, y **ningún tramo entre eventos atraviesa un cambio de mes** (el motor lo verifica con una
aserción; no hace falta cortar los tramos por mes, sólo por franja).

**Imputación a franja y mes** (vale igual para las dos). Lo que se acumula por tiempo (tiempo ocioso,
disponibilidad, permanencia, amortización) va tramo a tramo, prorrateado entre franjas. Lo que se
cuenta por evento va a la franja y el mes del instante del evento: ingreso y arrepentimiento, a los del
ingreso; pérdida por falla, a los de la falla; carga completada y su recaudación, a los de su fin. El
costo de la energía de una carga va al mes en que termina o la corta la falla (como `CCUM`), repartido
entre las franjas que atraviesa. Consecuencia aceptada: atendidos + arrepentidos + perdidos = 100 % de
los ingresos cierra en el horizonte, no exactamente en cada franja y mes.

## Qué se reusa del TP 4 y qué cambia

Reusar (está bien resuelto):

- Pipeline de ajuste de FDPs con `fitter`: histograma → `Fitter().fit()` → elección con el criterio de la
  sección 4 del notebook (sólo FDPs con la inversa programada en `scipy`, `ks_statistic` de la FDP truncada,
  empate según `n`, desempate por la media truncada y `bic`) → `obtener_dist()`.
- `rvs_truncado(dist, data)`: muestreo por transformada inversa **truncado** al rango observado
  (`cdf(min)`–`cdf(max)`), para no generar valores fuera del dominio real. En el motor se sortea igual pero
  **en bloque** (`SorteosEnBloque`, sección 9.2): una llamada a `ppf` por bloque y no por valor, sin aproximar
  la inversa.
- Estructura general del loop evento a evento y de los acumuladores.

Resultados ya obtenidos en el TP 4 (como referencia, pero pueden ser re-derivados): `TC` → `gumbel_r(loc=84.39, scale=60.19)`
acotada en [0.1, 1375.92] min; `IA` global → `landau(loc=4.17, scale=3.00)` acotada en [0.5, 1538] min;
energía ≈ `0.0859·TC − 1.7595` kWh; `PE = 108.48 $/kWh`. Dataset: `Dataset California.csv` en Drive
(`/content/drive/MyDrive/Colab Notebooks/TP Final Simu/Datos/`).

En el TP Final, `TC` y las seis `IA` salen de `Dataset California.csv` restringido a la ventana
1/1/2018–29/2/2020 (red estable, antes de la pandemia), y `TFC` y `TRC`, de `Dataset Escocia.xlsx`
(reportes de fallas de la red pública de Escocia), en la misma carpeta. Los supuestos de cada uno
están en las secciones 3 a 6 del notebook.

Cambia (no copiar tal cual):

- **Un solo IA global → 6 IAs por franja/tipo de día**, más el factor de crecimiento del parque. El reloj
  tiene que mapear `T` (minutos desde el inicio) a hora del día y tipo de día.
- **Elección de servidor aleatoria** (`eleccion_server` usa `random.randrange`) → en el TP final **no hay
  elección de estación ni de cargador**: cada estación tiene su propio `TPI(i)` y `PDCE` decide, arribo
  por arribo, si el auto ingresa o se pierde; adentro, la estación atiende con **una única cola FCFS**
  (el que espera toma el primer cargador que se libera). Decidido y justificado en la propuesta, con dos
  supuestos explicitados ahí: cargadores homogéneos e intercambiables, y sin reserva de turno.
- **Arrepentimiento hardcodeado** (`PORCENTAJE_ARREPENTIMIENTO = 0.93`, corte duro en ≥3 autos) →
  reemplazado por **balking voluntario** en dos pasos: filtro `PUNEN` y comparación `PU > EEU`, con
  `EEU = (q+1)·TCP/CD(i)`. `TC` pasa a sortearse **en el Ingreso**, no al empezar la carga, porque
  `PU` lo necesita antes de decidir. Sin reneging. Ver la propuesta.
- **~20 globals sueltos y `calculo_resultados` que solo imprime** → el motor debe **devolver** las
  métricas para poder correr escenarios y compararlos. Encapsular el estado (clase o dataclass).
- **Regresión energía–tiempo**: el TP 4 hace `linregress(np.sort(tiempo), np.sort(energia))`, o sea ordena
  las dos series por separado. Eso no es una regresión sobre los pares reales y **infla el R²** (0.9835).
  Rehacerla sobre los pares `(TC_k, kWh_k)` alineados y reportar el R² verdadero.
- **`CCE`** en el TP 4 se calcula como `SCE[i]*100/CLL`, mezclando fórmula de porcentaje con un costo. En
  el TP final el resultado económico se define desde cero según la propuesta (`BM`, `BMP`).
- **Horizonte**: `TF = 1_000_000` min (~1,9 años) alcanzaba para el TP 4. Acá tiene que cubrir la curva
  logística (varios años) y los análisis de expansión mensuales.

## Paralelización (importante para el tiempo de cómputo)

El modelo es pesado: horizonte de varios años, expansión dinámica y varios escenarios a comparar.
**Paralelizar siempre donde se pueda**, en particular en estos dos puntos:

1. **Ajuste de FDPs**: las 6 `IA` por franja/tipo de día más `TC`, `TFC` y `TRC` son ajustes
   independientes entre sí → correrlos todos a la vez (un worker por serie) en lugar de uno tras otro.
   Verificar además si la versión instalada de `fitter` expone paralelismo interno (`n_jobs`) en `fit()`.
2. **Ejecución de la simulación**: cada corrida con una combinación distinta de variables de control
   (`RC`, `TMP`, `PDCE`) es independiente → lanzar la grilla de combinaciones en paralelo y recolectar
   los resultados, en vez de barrerla secuencialmente. Lo mismo aplica a las réplicas de una misma
   combinación.

Condiciones para que esto funcione:

- El motor tiene que ser **una función pura**: recibe los parámetros, devuelve las métricas, sin estado
  global compartido (ver "Cambia" arriba). Es el requisito que habilita todo lo demás.
- **Semilla por corrida**, derivada de una semilla base + índice de la combinación/réplica, para que el
  resultado no dependa del orden ni de la cantidad de workers y las corridas del informe sigan siendo
  reproducibles.
- En Colab, usar `concurrent.futures.ProcessPoolExecutor` (el trabajo es CPU-bound, los hilos no sirven
  por el GIL) y dimensionar los workers según `os.cpu_count()`, que en el entorno CPU de Colab es 2.
  Definir las funciones a paralelizar a nivel de módulo para que sean serializables. En la versión
  local, `joblib.Parallel` en lugar de `ProcessPoolExecutor` (ver *Versión local del notebook*).

### Entorno de ejecución en Colab

Usar **CPU** como entorno por defecto (*Entorno de ejecución → Cambiar tipo de entorno de ejecución*).
El motor es Python puro, evento a evento, dominado por ramas y saltos: no hay álgebra lineal densa que
un acelerador pueda aprovechar, y ni `fitter`/`scipy` ni el loop de simulación tocan GPU o TPU. Lo único
que mueve la aguja es la **cantidad de vCPUs** disponibles para los procesos worker.

- **GPU T4**: no aporta nada. Trae la misma cantidad de vCPUs que el entorno CPU (2 en el nivel gratuito),
  el acelerador queda ocioso y encima consume cuota de aceleradores.
- **TPU v5e-1**: la TPU tampoco sirve, pero la VM host sí es grande — el tipo de máquina de v5e de 1 chip
  (`ct5lp-hightpu-1t`) declara **24 vCPU y 48 GB de RAM**, contra 2 vCPU y ~13 GB del entorno CPU. Es el
  único caso en que un entorno con acelerador se justifica acá, y sólo como máquina de 24 núcleos para el
  barrido de escenarios. Contras: consume cuota/unidades de cómputo y Colab pide explícitamente volver al
  entorno estándar cuando no se usa el acelerador. Si se lo usa, verificar `os.cpu_count()` al inicio
  (Colab puede no exponer los 24) y dejar la decisión explicitada en el notebook.
- **High-RAM**: innecesario. El estado de la simulación es chico; lo que crece son métricas acumuladas.

Regla práctica: arrancar en CPU y medir. Si el barrido de combinaciones se vuelve el cuello de botella y
no alcanza con ajustar réplicas u horizonte, recién ahí evaluar v5e-1 por sus vCPUs.

## Convenciones del notebook

- Estructura por secciones numeradas en markdown: contexto → datos y FDPs → funciones auxiliares → motor
  de simulación → experimentación → conclusiones.
- Encabezado estándar de Colab: `drive.mount('/content/drive')`, `pip install fitter`, imports
  (`numpy`, `pandas`, `matplotlib`, `scipy.stats`, `fitter`, `math`, `random`).
- **Todos los imports van en la celda de imports de la sección 1.** Ninguna otra celda importa
  módulos: el que necesite uno nuevo lo agrega ahí, en los dos notebooks, y si el import es de entorno
  (como los del paralelismo) la diferencia ya está cubierta por la fila "Imports" de la tabla de la
  versión local. La única excepción es la celda de entorno anterior a la sección 1 (montaje de Drive en
  Colab, chequeo del directorio de trabajo en la versión local), que se ejecuta antes que los imports e
  importa lo suyo (`google.colab`, `pathlib`).
- Cada elección de FDP va acompañada de una celda markdown que **justifica** la distribución elegida.
- Semilla fija para las corridas reproducibles del informe; escenarios de sensibilidad variando `RC`,
  `TMP` y `PDCE`.
- Si una sección depende de otra todavía no implementada, dejarla preparada con un bloque explícito y un
  comentario de qué falta — no dejarla vacía ni silenciosamente rota.

## Reglas de trabajo

Las cinco reglas que [herramientas.md](herramientas.md) propone anotar acá. El razonamiento y las
alternativas descartadas están en ese archivo; acá va sólo la regla operativa.

### Canario

Empezar cada respuesta nombrando **en qué sección del TP se está trabajando** (`[Datos y FDPs]`,
`[Motor de eventos]`, `[Validación]`, `[Experimentación]`, `[Documentación]`). Cuando el gesto
desaparece, es señal de que este archivo dejó de pesar en el contexto y conviene abrir sesión nueva.

### Objetivo verificable antes de arrancar

Traducir la tarea a algo chequeable antes de escribir la primera línea. "Ajustar las FDPs de IA" no es
un objetivo; "las seis FDPs elegidas, con su `ks_statistic` reportado y su celda de justificación" sí.
Para tareas de varios pasos, plan corto con la verificación de cada paso.

### Cambios quirúrgicos

Son cuatro personas sobre un notebook, donde un reformateo cosmético cambia el `.ipynb` entero y hace
incomparable el diff.

- No reordenar, renumerar ni reformatear celdas adyacentes al cambio.
- No reescribir la redacción de celdas markdown que escribió otro integrante.
- Si aparece código muerto del TP 4, **mencionarlo — no borrarlo**.
- Limpiar sólo lo que el propio cambio dejó huérfano (imports, variables sin uso).

### Verificación del motor

Un motor evento a evento siempre corre y siempre devuelve números: un bug en la TEF o en las
condiciones de expansión no tira excepción, produce resultados plausibles y equivocados. Por eso la
verificación se ancla en la propuesta, que es la especificación del modelo.

- Los invariantes y los asserts salen de la tabla de eventos y condiciones de
  [Propuesta_TP-FINAL.md](Propuesta_TP-FINAL.md), **nunca de leer el motor ya escrito**. Si la
  propuesta no cubre el caso, eso es un hueco de la propuesta: se frena y se pregunta, no se copia en
  silencio lo que el código ya hacía.
- Prohibido ensanchar la tolerancia hasta que el chequeo pase. Si la comparación contra M/M/c no
  cierra, el sospechoso es el motor, no el margen de error.
- Prohibido elegir la semilla que da el resultado lindo. Se fija una vez y antes de ver los
  resultados; si un escenario sólo funciona con una semilla, no funciona.
- Prohibido bajar la cantidad de réplicas para que el intervalo de confianza deje de contradecir la
  conclusión.
- Ningún chequeo vale por "no tiró excepción": tiene que afirmar sobre un valor o sobre un cambio de
  estado. Un motor que corre entero y devuelve basura es el escenario esperado, no el raro.
- Prohibido silenciar con `try/except` una excepción que aparece durante una corrida para que termine.

### Tiers de modelo al delegar

Al delegar en un subagente, `model` explícito siempre:

- `haiku` — lo mecánico: segmentar el dataset, renombrar variables al esquema de siglas de la
  propuesta, extraer tablas.
- `sonnet` — default.
- `opus` — lo genuinamente difícil: el motor de eventos, la validación contra M/M/c.

Ante la duda entre dos tiers, el más barato y escalar si falla; una tarea que ya se sabe difícil va al
de arriba de entrada.

## Pendientes / decisiones abiertas

- Condición de instalación de cargador: con `TRIC = TIC` ≈ 0,45 meses exige recuperar `CPN` en menos de
  un mes: el umbral de `CARRUM(i)` es 2,24 veces (`1 / TRIC`) el de comparar con `CPN` entero. Verificar
  con el motor que sea alcanzable con la demanda proyectada; si no, revisar el supuesto de `TRIC`.
- Cantidad de notebooks: uno solo, o separar "análisis de datos y FDPs" de "motor + experimentación".
