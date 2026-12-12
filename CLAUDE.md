# TP Final — Simulación (UTN)

Trabajo Práctico Final de Simulación. Está basado en el trabajo que hicimos para el **TP 4** (simulación evento a evento de una
estación de carga de vehículos eléctricos), pero con un modelo bastante más complejo: red de estaciones con
expansión dinámica, demanda variable por franja horaria y por año, fallas/mantenimiento de cargadores
y análisis económico.

- Propuesta original: [Propuesta_TP-FINAL_original.md](Propuesta_TP-FINAL_original.md) — la que se
  entregó y aprobó la cátedra. **No se modifica nunca** (ver *Las dos propuestas*).
- Propuesta evolucionada: [Propuesta_TP-FINAL.md](Propuesta_TP-FINAL.md) — fuente de verdad del modelo
  implementado (variables, eventos, condiciones). Si se corrige el modelo, se corrige ahí.
- Base de código del TP 4: [TP 4 Simu.ipynb](TP%204%20Simu.ipynb) — ajuste de FDPs + motor evento a evento simple.
- Teoría de la cátedra: [Teoría/README.md](Teor%C3%ADa/README.md) — índice de los apuntes, con un resumen
  de cada uno y su relevancia para el TP (qué documento respalda cada parte del modelo y qué no cubre
  la teoría).

Equipo: Carlana Rivero, Loglen, Millán, Ojeda Cabrera.

## Entregable y forma de trabajo

- El entregable es **un solo notebook** de Google Colab, [TP Final Simu.ipynb](C%C3%B3digo/TP%20Final%20Simu.ipynb)
  (datos y FDPs, motor y experimentación en el mismo archivo), con su versión local (ver *Versión local
  del notebook*). Los dos notebooks del TP Final, [pyproject.toml](C%C3%B3digo/pyproject.toml) y
  [uv.lock](C%C3%B3digo/uv.lock) están en [Código/](C%C3%B3digo/); los datos, en [Datos/](Datos/). Se ejecuta con el **MCP de Google Colab** (el entorno de referencia es Colab, no local).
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
- La nomenclatura del código debe coincidir con la de la propuesta evolucionada (siglas en mayúscula).
  Si se cambia una sigla o su significado, actualizar también la propuesta evolucionada (nunca la
  original).

### Las dos propuestas

- **Original** ([Propuesta_TP-FINAL_original.md](Propuesta_TP-FINAL_original.md)): conversión a
  markdown del `.docx` que se entregó a la cátedra. Es lo único que los profesores conocen del modelo.
  Es breve: descripción, complejidades, clasificación de variables, TEF y TEI, sin valores ni
  supuestos. **Nunca se modifica**, ni para corregir errores o erratas: es el registro de lo entregado.
- **Evolucionada** ([Propuesta_TP-FINAL.md](Propuesta_TP-FINAL.md)): la original más todo lo que el
  equipo fue cambiando y decidiendo durante el desarrollo, para que quede registrado. Describe el
  modelo implementado y es la especificación del motor. Los profesores no la conocen.

Diferencias principales de la evolucionada respecto de la original:

- **Cambios** (la original dice otra cosa): curva logística → Gompertz, con factor `P(0)/P(t)` sobre
  el `IA` (la original decía que los `IA` aumentaran en la desaceleración; así sólo disminuyen);
  `TFC` como tiempo hasta el fallo contado desde la reparación; estado `CA(i)(j)` por cargador →
  `CA(i)` por estación con cola única FCFS y `CD(i)`; reparto de la demanda con el filtro
  `R1 < PDCE / 100` en cada estación; condiciones del Ingreso y la Carga sobre `CD(i)`; `TPIC` →
  `TPIC(i)`; condiciones de expansión divididas por `TRIC`/`TRIE`; eventos futuros de Instalación,
  Construcción, Reparación y Mantenimiento (la Falla ya no agenda la falla siguiente); mantenimiento
  preventivo que además repara; resultados por franja **y mes** (`(i)(m)`), `PEC` como promedio en
  minutos, y resultados nuevos `PAPF`, `PAPFP`, `LIC` y `LCE`; `CCP` pasa de valor fijo a auxiliar
  calculada; la inversión (`CPN`, `CEN`) entra en el beneficio sólo por la amortización, no como costo
  directo.
- **Agregados** (la original no lo especifica): arrepentimiento por balking (`PUNEN`, `FI`, `EEU`,
  `PU`, `TCP`), falla con un auto cargando, tiempos de obra `TIC`/`TCE`, eventos simultáneos, margen
  por carga, amortización, cierre de mes y cargos de la tarifa, imputación a franja y mes, fin de
  semana de viernes 20:00 a domingo 19:59, fin sin vaciamiento, y los valores y fuentes de las
  constantes.

Reglas para el notebook, que es lo que se entrega:

- **Sin links a ninguna de las dos propuestas** (ni a ningún archivo del repositorio, que no se
  entrega). Sólo se las puede mencionar.
- "La propuesta", en el notebook, es siempre la **original**. Se la menciona sólo para algo que está
  en ella, y en particular para explicar en qué se apartó el modelo: qué planteaba, qué se hizo y por
  qué (como la logística frente a Gompertz en la sección 2).
- Lo que sólo está en la evolucionada no se atribuye a "la propuesta": se explica en el propio
  notebook, como decisión o supuesto del modelo, con la justificación completa.
- La propuesta se menciona **en pasado**, porque es un documento ya entregado: "la propuesta
  listaba…", "planteaba…", "definía…". Lo que hace el modelo va en presente.

### Versión local del notebook

[TP Final Simu (local).ipynb](C%C3%B3digo/TP%20Final%20Simu%20%28local%29.ipynb) es la versión de
[TP Final Simu.ipynb](C%C3%B3digo/TP%20Final%20Simu.ipynb) que se ejecuta desde VS Code, sin Colab, con el entorno
de uv (`uv sync` en `Código/`, sobre [pyproject.toml](C%C3%B3digo/pyproject.toml); kernel de `Código/.venv`). El entorno de referencia
sigue siendo Colab.

Los dos notebooks tienen **las mismas celdas, en el mismo orden**, y difieren sólo en las celdas de
entorno. La única excepción es el montaje de Drive, antes de la sección 1: esa celda existe sólo en
Colab, así que el de Colab tiene una celda más. La versión local no tiene ninguna en su lugar y lee
`Datos/` con rutas relativas (`../Datos/`), así que el kernel tiene que arrancar en `Código/` (en
VS Code, la carpeta del notebook).

| Celda | Colab | Local |
|---|---|---|
| Montaje de Drive (antes de la sección 1) | `drive.mount('/content/drive')` | No existe |
| `pip install fitter` (sección 1) | Instala `fitter` | Sólo un comentario: las dependencias salen de `uv sync`, y el `.venv` no trae `pip` |
| Imports (sección 1) | Además de los comunes, `multiprocessing` y `ProcessPoolExecutor` | Además de los comunes, `joblib` (`Parallel`, `delayed`) |
| Carga de las series (2.1) | `PATH_CRECIMIENTO` en `Datos/` del Drive | `../Datos/` (`Datos/` en la raíz del repositorio), igual que el dataset de la sección 3 |
| Carga del dataset (sección 3) | `PATH_DATOS` en el Drive | `../Datos/` (`Datos/` en la raíz del repositorio): copia local de los datasets de Drive |
| `ejecutar_en_paralelo` (sección 4; la usan los ajustes de FDPs de las secciones 4 a 6) | `ProcessPoolExecutor` con `fork` | `joblib.Parallel` |

**Regla: los dos notebooks están siempre sincronizados.**

- Todo cambio en uno se replica en el otro en el mismo cambio y en el mismo commit, en la misma celda y
  en la misma posición.
- Fuera de las celdas de la tabla, el contenido de cada celda es idéntico en los dos. Una diferencia
  nueva sólo se admite si es de entorno (rutas, instalación, paralelismo), y se agrega a la tabla en el
  mismo cambio.
- Cada celda nueva que paralelice con `ProcessPoolExecutor` y `fork` (ajuste de FDPs, barrido de
  escenarios) lleva en la versión local su equivalente con `joblib.Parallel` y suma su fila a la tabla.
- Antes de dar un cambio por terminado se comparan los dos notebooks celda por celda: Colab con una
  celda más (el montaje de Drive), el resto alineado y diferencias sólo en las de la tabla.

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

La especificación del modelo está entera en la propuesta evolucionada, [Propuesta_TP-FINAL.md](Propuesta_TP-FINAL.md): metodología,
complejidades, clasificación de variables (datos, control, resultado, estado, TEF, auxiliares y
constantes), TEI con sus condiciones, arrepentimiento, falla con un auto cargando, Análisis de
Expansión, cierre de mes e imputación a franja y mes. **Leerla antes de tocar el motor**: las siglas del
código son las de ahí. Acá va sólo lo que la propuesta no dice:

- Techo `K` de la Gompertz: parque de automóviles de CABA × mediana del máximo histórico de la cuota de
  enchufables en las ventas de siete mercados maduros × 29 % que carga en estaciones (sección 2 del
  notebook).
- El caso `NCUM = 0` en el Análisis de Expansión no se contempla.
- Nombres del código sin sigla en la propuesta: `MIN_POR_MES` (43 200, mes de 30 días) y
  `minutos_por_franja` (prorrateo de cada tramo entre franjas).
- Dónde está cada cosa en el notebook: regresión energía–tiempo, sección 7; estructura de costos (tarifa
  T3 de Edenor, amortización, mantenimiento preventivo y correctivo) y rangos de las variables de
  control, sección 8 (tiempos de obra en 8.1, vidas útiles en 8.2); corrida sin vaciamiento, 10.3.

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
- **Elección de servidor aleatoria** (`eleccion_server` usa `random.randrange`) → **no hay elección de
  estación ni de cargador**: `TPI(i)` por estación, filtro `PDCE` y una única cola FCFS por estación (ver
  la propuesta).
- **Arrepentimiento hardcodeado** (`PORCENTAJE_ARREPENTIMIENTO = 0.93`, corte duro en ≥3 autos) →
  **balking voluntario** (`PUNEN` y `PU > EEU`), con `TC` sorteado en el Ingreso (ver la propuesta).
- **~20 globals sueltos y `calculo_resultados` que solo imprime** → el motor debe **devolver** las
  métricas para poder correr escenarios y compararlos. Encapsular el estado (clase o dataclass).
- **Regresión energía–tiempo**: el TP 4 hace `linregress(np.sort(tiempo), np.sort(energia))`, o sea ordena
  las dos series por separado. Eso no es una regresión sobre los pares reales y **infla el R²** (0.9835).
  Rehacerla sobre los pares `(TC_k, kWh_k)` alineados y reportar el R² verdadero.
- **`CCE`** en el TP 4 se calcula como `SCE[i]*100/CLL`, mezclando fórmula de porcentaje con un costo. En
  el TP final el resultado económico se define desde cero según la propuesta (`BM`, `BMP`).
- **Horizonte**: `TF = 1_000_000` min (~1,9 años) alcanzaba para el TP 4. Acá tiene que cubrir la curva
  de Gompertz (varios años) y los análisis de expansión mensuales.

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
- **Semilla por corrida**, derivada de una semilla base + índice de la réplica, **no de la combinación**:
  la réplica *k* usa la misma semilla en todos los escenarios (números aleatorios comunes). Así la
  diferencia entre dos escenarios no arrastra ruido de muestreo y hacen falta menos réplicas para
  compararlos. El resultado
  no depende del orden ni de la cantidad de workers y las corridas del informe siguen siendo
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
  versión local. La única excepción es la celda de montaje de Drive anterior a la sección 1 (sólo en
  Colab), que se ejecuta antes que los imports e importa lo suyo (`google.colab`).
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
`[Motor de eventos]`, `[Experimentación]`, `[Documentación]`). Cuando el gesto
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

### Chequeos

El notebook no tiene una sección de verificación del motor: se quitó, junto con los chequeos de
invariantes que el motor hacía después de cada evento y los interruptores que apagaban partes del
modelo. Quedan los `assert` de las secciones 2 a 9 (generadores, arrepentimiento, costos) y los de la
experimentación. Un motor evento a evento siempre corre y siempre devuelve números: un bug en la TEF o
en las condiciones de expansión no tira excepción, produce resultados plausibles y equivocados. Por eso
todo chequeo, de los que quedan o de uno nuevo, se ancla en la propuesta, que es la especificación del
modelo.

- Lo que un chequeo del modelo afirma sale de la tabla de eventos y condiciones de la propuesta
  evolucionada, [Propuesta_TP-FINAL.md](Propuesta_TP-FINAL.md), **nunca de leer el motor ya escrito**. Si la
  propuesta no cubre el caso, eso es un hueco de la propuesta: se frena y se pregunta, no se copia en
  silencio lo que el código ya hacía.
- Prohibido ensanchar la tolerancia hasta que el chequeo pase. Si no cierra, el sospechoso es el
  código, no el margen de error.
- Prohibido elegir la semilla que da el resultado lindo. Se fija una vez y antes de ver los
  resultados; si un escenario sólo funciona con una semilla, no funciona.
- Ningún chequeo vale por "no tiró excepción": tiene que afirmar sobre un valor o sobre un cambio de
  estado. Un motor que corre entero y devuelve basura es el escenario esperado, no el raro.
- Prohibido silenciar con `try/except` una excepción que aparece durante una corrida para que termine.

### Tiers de modelo al delegar

Al delegar en un subagente, `model` explícito siempre:

- `haiku` — lo mecánico: segmentar el dataset, renombrar variables al esquema de siglas de la
  propuesta, extraer tablas.
- `sonnet` — default.
- `opus` — lo genuinamente difícil: el motor de eventos.

Ante la duda entre dos tiers, el más barato y escalar si falla; una tarea que ya se sabe difícil va al
de arriba de entrada.

## Diseño de la experimentación (decisión provisoria)

Tomada antes de escribir el motor, con el tiempo de cómputo estimado; se puede revisar cuando el motor
exista y se mida una corrida real.

- **Horizonte**: `TF` = 10 años = `10 * MIN_POR_ANIO` = 5 184 000 min (120 meses de 30 días: termina justo
  en un borde de mes, así que no hay mes incompleto que descartar).
- **Grilla completa**: se simulan todas las combinaciones de `RC`, `TMP` y `PDCE`, no un factor por vez.
- **3 valores por variable de control** → 3³ = 27 escenarios: mínimo, valor por defecto y máximo de la
  sección 8.5, `RC` ∈ {560, 700, 800} $/kWh, `TMP` ∈ {30, 90, 180} días y `PDCE` ∈ {2, 5, 6,67} %.
  Semilla base `SEMILLA_EXPERIMENTACION = 1_200`, fijada antes de ver resultados (sección 11).
- **3 réplicas por escenario** (misma combinación, distinta semilla) → 81 corridas. La réplica *k* usa
  la misma semilla en los 27 escenarios (ver *Paralelización*). Con 3 réplicas el intervalo de confianza
  del 95 % usa `t` de Student con 2 grados de libertad (4,30), así que los intervalos de cada escenario
  van a ser anchos; las comparaciones entre escenarios se apoyan en las semillas comunes.
- **Tiempo medido** en la máquina local (12 procesadores lógicos, 12 workers): 1 h 56 min para las 81
  corridas (unos 17 min de CPU cada una); el notebook local entero, unas 2 h 7 min.

## Pendientes / decisiones abiertas

- Saturación de la red en la sección 11: con `PDCE` ≥ 5 % el arrepentimiento promedio es de 85 a 90 %.
  La red crece al ritmo de las obras (una estación por año: 10 de las `CE_MAX` = 15 al mes 120, todas
  con 10 cargadores), muy por debajo de la demanda proyectada. Falta decidir si es un resultado a
  discutir en las conclusiones o una señal para revisar `TCE`, la obra única pendiente o el techo `K`.
  (La condición de instalación, que con `TRIC = TIC` ≈ 0,45 meses parecía exigente, sí se alcanza:
  de 54 a 60 instalaciones en 120 meses en los 27 escenarios.)
