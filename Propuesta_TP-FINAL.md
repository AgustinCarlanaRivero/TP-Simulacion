# Propuesta de Trabajo Práctico Final — Simulación

**UTN – FRBA** · Ingeniería en Sistemas de Información
**Cátedra:** Simulación
**Docentes:** Ing. Gladys Alfiero, Ing. Erica M. Milin, Ing. Silvia Quiroga

> Propuesta **evolucionada**: la propuesta original (`Propuesta_TP-FINAL_original.md`, la que se
> entregó a la cátedra) con los cambios y las decisiones que se tomaron durante el desarrollo. Es la
> fuente de verdad del modelo implementado: variables, eventos y condiciones. Si se corrige el modelo,
> se corrige acá.

---

## Título del trabajo

> Estudio de la eficiencia técnica, operativa y financiera en la infraestructura de una estación de
> carga de vehículos eléctricos a través de la simulación de eventos discretos en la Ciudad Autónoma
> de Buenos Aires

---

## Descripción de la simulación a realizar

El crecimiento sostenido de la movilidad eléctrica en Argentina, y especialmente en la Ciudad Autónoma
de Buenos Aires, plantea el desafío estratégico de dimensionar adecuadamente la infraestructura de
carga de vehículos eléctricos. El presente trabajo propone la simulación del funcionamiento de
estaciones de carga utilizando la metodología de simulación Evento a Evento. El objetivo es analizar
la eficiencia técnica, operativa y financiera de la infraestructura para encontrar un equilibrio
óptimo: determinar la política de expansión y los valores de las variables de control que eviten la
congestión y el arrepentimiento de los usuarios por falta de capacidad, sin incurrir en un
sobredimensionamiento que derive en recursos inactivos ni en costos de mantenimiento y pérdidas por
indisponibilidad técnica evitables.

**Características importantes:**

- **Comportamiento dinámico de la demanda:** Se contabilizan únicamente los vehículos eléctricos e
  híbridos recargables por enchufe, y se le resta el porcentaje de usuarios que cargan en su
  domicilio. A corto plazo, la variabilidad de la demanda se gestiona mediante distintas franjas
  horarias para días hábiles y fines de semana. A largo plazo, el crecimiento se modela con una curva
  en forma de "S" (Gompertz).
- **Estructura dinámica de costos:** El costo de la energía fluctúa dependiendo de las tarifas por
  franja horaria (picos y valles). A esto se le suman los costos variables de mantenimiento, la
  amortización por instalación de nueva infraestructura, y los costos directos de inversión requeridos
  para agregar cada nuevo puesto de carga o construir una nueva estación.
- **Expansión dinámica de la infraestructura:** El sistema permite agregar nuevos puestos y estaciones
  de forma dinámica durante la simulación. La decisión se basa en la conveniencia económica: se
  incorpora un nuevo cargador si la pérdida por demanda rechazada (falta de capacidad) resulta mayor
  al costo de instalarlo, o bien, se construye una nueva estación si la ganancia potencial por captar
  una mayor porción de la demanda supera los costos de agregar dicha estación.
- **Variables de control estratégico:** El modelo permite configurar distintos escenarios para buscar
  el equilibrio técnico, operativo y financiero mediante tres variables clave:
  - **Recaudación por Carga (RC):** Medida en $/kWh. Define el precio de venta de la energía al
    consumidor, permitiendo buscar el valor óptimo que maximice el beneficio financiero frente a los
    costos fluctuantes de la estación.
  - **Tiempo entre Mantenimientos Preventivos (TMP):** Medido en días. Establece la frecuencia con la
    que se revisan los cargadores. Variar el TMP permite analizar el balance entre los costos de
    realizar el mantenimiento y las pérdidas económicas por indisponibilidad técnica.
  - **Porcentaje de Demanda a Capturar por Estación (PDCE):** Determina qué porción del mercado total
    es absorbida por cada estación. Sirve para simular cómo se distribuyen los vehículos en la red y
    evaluar si capturar un mayor porcentaje justifica económicamente la construcción de nuevas
    estaciones ante el crecimiento del parque automotor eléctrico. También tiene en consideración que
    una parte de la demanda será captada por la competencia.

---

## ¿Qué complejidad que extienda los casos vistos durante las clases tiene la simulación propuesta?

Este modelo plantea varias complejidades, las cuales se detallan a continuación:

- **Variabilidad de la demanda mediante franjas horarias:** El flujo de clientes no será constante. La
  operatoria se dividirá entre días de semana y fines de semana, y a su vez, estará segmentada en
  distintas franjas horarias. Cada una de estas franjas y tipos de día (semana o fin de semana) tendrá
  asignada una función de densidad de probabilidad (FDP) de intervalos de arribos (IA) diferente,
  simulando los picos y valles de demanda reales. El fin de semana va del viernes a las 20:00 al domingo
  a las 19:59: la franja nocturna toma el tipo de día de la mañana en que termina.
- **Crecimiento de la demanda a largo plazo:** La demanda real no solo varía mediante franjas
  horarias, también varía a largo plazo, y sobre todo en un país donde la incorporación de autos
  eléctricos es reciente. En otros países bajo situaciones similares, se ha observado que por un
  tiempo la demanda crece de forma acelerada, hasta llegar a un punto de inflexión a partir del cual
  crece de forma desacelerada. Este comportamiento se describe con una curva en forma de "S".
  Originalmente se planteó la curva logística (`P(t) = K / (1 + A · e^(−r·t))`), pero al ajustarla a
  CABA su simetría proyectaba una saturación irrealmente rápida, por lo que se adopta la curva de
  Gompertz (`P(t) = K · e^(−b · e^(−c·t))`), asimétrica: crece rápido al principio y se aproxima
  lentamente a la saturación. Es por eso que ajustaremos dicha curva al historial
  en CABA (basándonos en las características de la misma para otros países), y obtendremos de ella un
  Factor (variable en el tiempo) por el cual multiplicaremos nuestros Intervalos entre Arribos: el
  cociente entre el parque inicial y el parque en cada instante (`P(0) / P(t)`), porque los arribos
  los generan todos los autos en circulación. Así, los Intervalos entre Arribos disminuyen a medida que
  crece el parque, rápido en el período de aceleración y cada vez más lento en el de desaceleración,
  hasta estabilizarse cuando el parque se satura.
- **Múltiples estaciones y cargadores:** El sistema comienza con 1 estación y 4 cargadores, pero la
  cantidad de cargadores puede ampliarse a medida que aumenta la demanda, así como pueden aumentar la
  cantidad de estaciones cuando convenga capturar una mayor porción de la demanda. Cada 1 mes, se
  realiza un análisis de expansión, en el que se evalúan ambos casos en función de su conveniencia
  económica: si la demanda perdida por falta de capacidad representa una pérdida mayor al costo de
  incorporar un nuevo cargador, se agrega un puesto; y si la demanda que se podría captar en una nueva
  estación representa una ganancia mayor al costo de construirla, se agrega una nueva estación. Ambas
  expansiones tendrán un límite, dado por el espacio físico (CC_MAX y CE_MAX). Cada estación tiene su
  propio flujo de arribos: al ocurrir un arribo en la estación (i) se evalúa contra el PDCE si el
  vehículo efectivamente ingresa, de modo que cada estación captura ese porcentaje de la demanda total
  y el resto queda en manos de la competencia. Los vehículos que ingresan son atendidos por los
  cargadores de esa estación, que atienden por una única cola FCFS. Como cada estación modela sus
  arribos por separado, la red en conjunto
  capta un PDCE * CE % de la demanda, que es justamente lo que acota la condición de construcción de
  una nueva estación. De esta forma, la cantidad de estaciones y puestos evoluciona durante la
  simulación según la demanda y la conveniencia económica de ampliar la infraestructura.
- **Falla y mantenimiento de cargadores:** Los cargadores no poseen disponibilidad permanente. Estos
  pueden fallar de manera aleatoria respecto a una FDP, cuyo reloj corre únicamente mientras el
  cargador está en servicio (se cuenta desde su puesta en servicio hasta el fallo siguiente), y cuando
  sucede permanecen fuera de servicio una cantidad de tiempo aleatoria que está dada por otra FDP
  (hasta completar su reparación). Si la falla sorprende a un vehículo cargando, la carga se
  interrumpe y ese vehículo se pierde: se retira de la estación sin completar la carga y su demanda
  queda en manos de la competencia. Además, todos los cargadores reciben mantenimiento preventivo cada
  cierta cantidad de días (nuestra variable de control "TMP"). Estos mantenimientos reparan los
  cargadores que estén fallados y hacen que se vuelva a calcular el momento de la próxima falla de
  cada uno. De esta forma, simular con distintas frecuencias de mantenimiento permite analizar cómo
  cambian los costos, la disponibilidad de los cargadores, las esperas, el arrepentimiento de los
  usuarios y, en consecuencia, el beneficio del sistema.

---

## Análisis previo (opcional)

### Metodología

**Evento a Evento**

### Clasificación de variables

#### Datos

- **IAS1** (Intervalo entre Arribos en la Semana entre las 08:00 y las 12:59, medido en minutos)
- **IAS2** (Intervalo entre Arribos en la Semana entre las 13:00 y las 19:59, medido en minutos)
- **IAS3** (Intervalo entre Arribos en la Semana entre las 20:00 y las 07:59, medido en minutos)
- **IAF1** (Intervalo entre Arribos en el Fin de Semana entre las 08:00 y las 12:59, medido en minutos)
- **IAF2** (Intervalo entre Arribos en el Fin de Semana entre las 13:00 y las 19:59, medido en minutos)
- **IAF3** (Intervalo entre Arribos en el Fin de Semana entre las 20:00 y las 07:59, medido en minutos)
- **TC** (Tiempo de Carga de un vehículo, medido en minutos)
- **TFC** (Tiempo hasta el Fallo de un Cargador, contado desde su reparación hasta que vuelve a
  fallar, medido en minutos)
- **TRC** (Tiempo para Reparar un Cargador, medido en minutos)

#### Control

- **RC** (Recaudación por Carga, medido en $/kWh)
- **TMP** (Tiempo entre Mantenimientos Preventivos, medido en días)
- **PDCE** (Porcentaje de Demanda a Capturar por Estación)

#### Resultado

- **BM(i)(m)** (Beneficio Mensual por franja horaria y mes)
- **PTO(i)(m)** (Porcentaje de Tiempo Ocioso por franja horaria y mes)
- **PEC(i)(m)** (Promedio de Espera en Cola por franja horaria y mes, en minutos)
- **PPS(i)(m)** (Promedio de Permanencia en el Sistema por franja horaria y mes)
- **PARR(i)(m)** (Porcentaje de Arrepentimiento por franja horaria y mes)
- **PDC(i)(m)** (Porcentaje de Disponibilidad de Cargadores por franja horaria y mes)
- **PAPF(i)(m)** (Porcentaje de Autos Perdidos por Falla por franja horaria y mes)
- **BMP** (Beneficio Mensual Promedio)
- **PTOP** (Porcentaje de Tiempo Ocioso Promedio)
- **PECP** (Promedio de Espera en Cola Promedio, en minutos)
- **PPSP** (Promedio de Permanencia en el Sistema Promedio)
- **PARRP** (Porcentaje de Arrepentimiento Promedio)
- **PDCP** (Porcentaje de Disponibilidad de Cargadores Promedio)
- **PAPFP** (Porcentaje de Autos Perdidos por Falla Promedio)
- **LIC** (Lista de Instantes de Instalación de Cargadores)
- **LCE** (Lista de Instantes de Construcción de Estaciones)

En los resultados, `(i)` es la franja horaria y el tipo de día, las mismas seis combinaciones que
las FDPs de IA: 1, 2 y 3 son las franjas 08:00–12:59, 13:00–19:59 y 20:00–07:59 de día de semana, y
4, 5 y 6, las mismas de fin de semana (del viernes a las 20:00 al domingo a las 19:59). `(i)` no es la
estación, y `(m)` es el mes de 30 días, numerado desde 0 como `MEC`.
El modelo no es estacionario —la demanda crece con la curva de Gompertz y la red se expande—, así que
los resultados se reportan mes a mes para mostrar su evolución. Sólo entran los **meses completos**
del horizonte: si `TF` cae a mitad de un mes, ese mes no entra en `BM` ni en ningún otro resultado, ni
en los promedios. La corrida termina en `TF` **sin vaciamiento**: la red no cierra, así que `TF` es el
fin del horizonte de análisis y no un cierre del servicio, y los autos que quedan en las estaciones no
se atienden. Ningún resultado necesita que cada ingreso tenga su salida, porque todo lo que depende del
tiempo se acumula tramo a tramo.

El **fin de la simulación** se pregunta al final de cada iteración, después de procesar el evento, como
en la metodología de la cátedra: si `T < TF` se vuelve al mínimo de la TEF y, si no, la corrida termina.
`TF` es el fin del último mes completo, `M · MIN_POR_MES`. Como todo mes empieza con un Análisis de
Expansión en su borde, el último evento procesado ocurre en `TF`: su avance del reloj cierra el mes
`M − 1`, y lo que hace después es del mes `M`, que se descarta. Por eso el estado que devuelve la
corrida (`CAFH`, `CC(i)`, `CAPF(i)`) es el del cierre del mes `M − 1`, y `LIC` y `LCE` sólo guardan los
instantes `T < TF`. Procesar ese último evento no es un vaciamiento: no se cortan los arribos ni se
sigue hasta vaciar las estaciones.

Los promedios se calculan como **total del horizonte sobre total del horizonte**. Cada resultado salvo
`BM` es un cociente, y su promedio es la suma de sus numeradores en todas las franjas y los meses
completos sobre la suma de sus denominadores: por ejemplo, `PARRP` es el total de arrepentidos del
horizonte sobre el total de ingresos. Equivale a ponderar cada franja y cada mes por su denominador,
de modo que un mes con poca demanda o pocos cargadores pesa en proporción y no hace falta fijar pesos.
`BM` es un monto: las seis franjas de un mes se suman (`Σ BM(i)(m)` es el beneficio de la red en el mes
`m`), y `BMP` es el beneficio total del horizonte sobre la cantidad de meses completos. Qué se imputa a
cada franja y mes está en *Imputación de los resultados a franja y mes*.

**Definición de cada resultado.** Cada resultado sale de los acumuladores por franja y mes (ver
*Acumuladores de resultados*):

| Resultado | Fórmula | Unidad |
|---|---|---|
| `BM(i)(m)` | `REC − CEE − CMPR − CMC − AMO − CTM` | $ |
| `PTO(i)(m)` | `100 · STO / STD` | % |
| `PEC(i)(m)` | `SEC / (CI − CARR)` | min |
| `PPS(i)(m)` | `SPS / (CI − CARR)` | min |
| `PARR(i)(m)` | `100 · CARR / CI` | % |
| `PDC(i)(m)` | `100 · STD / STI` | % |
| `PAPF(i)(m)` | `100 · CPF / CI` | % |

`PEC` y `PPS` son los promedios de la cátedra: el denominador son los autos que entraron a la estación,
los ingresos menos los arrepentidos, como el `CLL` del TP 4. `PTO` mide el ocio sobre el tiempo de los
cargadores **en servicio**: los fallados no cuentan como ociosos ni entran en la base, porque lo que les
pasa ya lo mide `PDC`. Así `PTO` mide sobredimensionamiento y `PDC`, indisponibilidad técnica, sin que
una falla larga baje el `PTO` de una estación vacía. Si un denominador es cero en una franja y mes, el
resultado de esa franja y mes queda indefinido.

`LIC` y `LCE` registran la evolución de la red: el instante `T` (en minutos) de cada evento
Instalación de nuevo cargador y de cada evento Construcción de nueva estación, en el orden en que
ocurren. No incluyen la red de `T = 0` ni los 4 cargadores con que nace cada estación nueva, que llegan
con la construcción y no con una instalación. La decisión de cada expansión es la del Análisis de
Expansión anterior, en `T − TIC` y `T − TCE`. Como el resto de los resultados, sólo registran los
eventos de los meses completos.

#### Estado

- **CA(i)** (Cantidad de Autos en la estación (i): los que están cargando más los que esperan en su
  cola única)
- **CD(i)** (Cantidad de Cargadores Disponibles de la estación (i): instalados y en servicio, es decir
  sin contar los que están fallados)
- **CC(i)** (Cantidad de Cargadores por estación)
- **CE** (Cantidad de Estaciones)

### TEF

- **TPI(i)** (Tiempo de Próximo Ingreso por estación; el primero, un `IA` después de construida la estación, también la de `T = 0`)
- **TPC(i)(j)** (Tiempo de Próxima Carga por puesto y estación)
- **TPAE** (Tiempo de Próximo Análisis de Expansión; el primero en `T = MIN_POR_MES`)
- **TPIC(i)** (Tiempo de Próxima Instalación de Cargador por estación)
- **TPCE** (Tiempo de Próxima Construcción de Estación)
- **TPFC(i)(j)** (Tiempo de Próxima Falla de Cargador)
- **TPRC(i)(j)** (Tiempo de Próxima Reparación de Cargador)
- **TPMP(i)** (Tiempo de Próximo Mantenimiento Preventivo por estación; el primero, `TMP` días después de construida la estación)

---

## TEI o Clasificación de eventos (según corresponda)

| Evento | Evento Futuro no Condicionado | Evento Futuro Condicionado | Condición |
|---|---|---|---|
| Ingreso de auto a una estación (i) | Ingreso de auto a una estación (i) | Carga de auto en un cargador de una estación (i) (j) | `CA(i) ≤ CD(i)` |
| Carga de auto en un cargador de una estación (i) (j) | – | Carga de auto en un cargador de una estación (i) (j) | `CA(i) ≥ CD(i)` |
| Análisis de Expansión | Análisis de Expansión | Instalación de nuevo cargador (i) | `TPIC(i) = HV && CC(i) < CC_MAX && CARRUM(i) * (RC * ECP - CCP) > CPN / TRIC` |
| | | Construcción de nueva estación | `TPCE = HV && CE < CE_MAX && PDCE * CE < 100 && CPAACUM * 4 * (RC * ECP - CCP) > CEN / TRIE` |
| Instalación de nuevo cargador (i) | – | Falla de un cargador (i) (j) | `TPFC(i)(j) = HV` |
| | | Carga de auto en un cargador de una estación (i) (j) | `CA(i) ≥ CD(i)` |
| Construcción de nueva estación | – | Ingreso de auto a una estación (i) | `TPI(i) = HV` |
| | | Falla de un cargador (i) (j) | `TPFC(i)(j) = HV` |
| | | Mantenimiento preventivo de cargadores (i) | `TPMP(i) = HV` |
| Falla de un cargador (i) (j) | – | Reparación de un cargador (i) (j) | `TPRC(i)(j) = HV` |
| Reparación de un cargador (i) (j) | – | Falla de un cargador (i) (j) | `TPFC(i)(j) = HV` |
| | | Carga de auto en un cargador de una estación (i) (j) | `CA(i) ≥ CD(i)` |
| Mantenimiento preventivo de cargadores (i) | Mantenimiento preventivo de cargadores (i) | Falla de un cargador (i) (j) | `TPFC(i)(j) = HV` |
| | | Carga de auto en un cargador de una estación (i) (j) | `CA(i) ≥ CD(i)` |

Una fila sin nombre de evento es del mismo evento que la anterior, con otro de sus eventos futuros
condicionados.

**Eventos futuros no condicionados.** Como pide la cátedra, en esa columna va sólo el mismo evento de la
fila, o nada: un evento no puede generar otro distinto de sí mismo sin que medie una condición. Por eso
los eventos de otro tipo que agendan la Instalación, la Construcción, la Reparación y el Mantenimiento
preventivo son condicionados, y la condición es que no haya uno ya programado: `TPFC(i)(j) = HV`,
`TPI(i) = HV` o `TPMP(i) = HV`, igual que `TPRC(i)(j) = HV` en la fila de la Falla. Se cumple en el
cargador o la estación que se estrena, que nace sin eventos programados; en el cargador que se repara,
que no tiene falla programada mientras está fuera de servicio; y en el Mantenimiento preventivo, que al
actualizar el estado cancela las fallas programadas de la estación.

Las dos filas de **Análisis de Expansión** corresponden a un mismo evento: dispara dos eventos
condicionados distintos, cada uno con su condición. Como parte de su actualización de estado, el
análisis cierra el mes: con los acumuladores del último mes calcula `ECP = ECUM / NCUM`,
`CCP = CCUM / NCUM` y `CPAACUM = NCUM / CCR`, evalúa con ellos y con `CARRUM(i)` las dos condiciones,
y recién después resetea `CARRUM(i)`, `ECUM`, `CCUM` y `NCUM`. Si no volvieran a cero en cada
análisis crecerían de forma monótona y las condiciones de expansión se irían volviendo cada vez más
fáciles de cumplir. Cuando una expansión se dispara, el análisis agenda el evento que la
concreta al cabo del tiempo de obra correspondiente: `TPIC(i) = T + TIC` para la instalación de un
cargador y `TPCE = T + TCE` para la construcción de una estación. Esos dos tiempos de obra son los
que le dan sentido a las guardas `TPIC(i) = HV` y `TPCE = HV`, que exigen que no haya una obra del
mismo tipo ya pendiente.

**Eventos simultáneos.** Si varios eventos caen en el mismo instante, el Análisis de Expansión se procesa
después de los demás. El caso no es raro: `TCE` dura doce meses exactos, así que cada Construcción de
nueva estación cae en el mismo minuto que un Análisis de Expansión, y con un `TMP` múltiplo de 30 días
también cae ahí el Mantenimiento preventivo. Con el análisis al final, la estación recién terminada ya
cuenta en `CE` y `TPCE` ya volvió a `HV`, así que ese mismo análisis puede decidir la siguiente.

**Margen por carga.** Las dos condiciones valúan cada carga con `RC * ECP - CCP`, el margen energético
de la carga promedio del último mes, calculado con los valores de la propia simulación y no con
promedios del dataset. `ECUM` y `NCUM` suman la energía y la cantidad de las cargas completadas en el
mes en toda la red; `CCUM` suma el costo de toda la energía entregada en el mes, incluida la de las
cargas interrumpidas por una falla. Así, `RC * ECP` es la recaudación por carga vendida, `CCP` lo que
se le paga a la distribuidora por cada carga vendida, y `RC * ECP - CCP` es la recaudación del mes
menos el costo de su energía, dividida por las cargas completadas: la misma contabilidad que el
beneficio mensual. La energía de una carga interrumpida no entra en `ECUM` porque no se factura; su
costo sí entra en `CCUM` porque se paga igual, y las cargas que venda un cargador o una estación
nuevos también van a cargar con esa energía perdida por fallas. Una carga completada suma en el mes en
que termina, aunque haya empezado en el anterior, y una interrumpida, en el mes de la falla. Los
acumuladores son de la red y no de cada estación: el margen de una carga no depende de la estación en
que se hace, y el de una estación con pocas cargas en el mes sería muy ruidoso.

`CPAACUM` cuenta como atendidos sólo los autos que completaron la carga, no los perdidos por falla, y
los reparte entre los `CCR` cargadores instalados en la red al momento del análisis, fallados
incluidos. Con esa definición, `CPAACUM * ECP` es la energía vendida por cargador en el mes. Un
cargador instalado a mitad de mes cuenta entero, aunque haya atendido sólo una parte del mes.

La condición de instalación aplica el margen de la carga promedio a los arrepentidos de la estación.
Los que se arrepienten tienen en promedio cargas más cortas que los atendidos (ver *Arrepentimiento*),
así que `CARRUM(i) * (RC * ECP - CCP)` sobrestima lo que habrían dejado. Se acepta: es el dato que
tiene quien aprueba la inversión, que conoce las cargas vendidas y los clientes que se fueron, pero no
cuánto habría cargado cada uno.

**Horizonte de recupero.** Las dos condiciones comparan el margen de un mes con la inversión dividida
por el tiempo, en meses, en que la dirección espera recuperarla: `TRIC` para un cargador y `TRIE` para
una estación. La expansión se aprueba si, al ritmo del último mes, la inversión se recupera dentro de
ese plazo. Sin dato de la política de inversión de la dirección, se adopta como supuesto el tiempo de
obra de cada inversión, que es el único plazo propio de cada una que tiene el modelo: `TRIC = TIC`
(unos 0,45 meses) y `TRIE = TCE` (12 meses). Comparar el margen de un mes con la inversión entera
equivale a exigir recuperarla en un mes, y con los costos relevados la condición de construcción no
se cumplía nunca: exigía que cada cargador atendiera en el mes más cargas de las que caben en un mes de uso continuo. Como `TIC` es menor que un mes, la condición de
instalación queda más exigente que con `CPN` entero.

**Inversión y amortización.** El costo de la inversión entra en el beneficio mensual a través de la
amortización: el valor que los cargadores y la infraestructura de cada estación pierden con el tiempo
hasta llegar a cero al final de su vida útil. Se amortiza por minuto, desde que el cargador se instala
o la estación se construye, y toda la red se amortiza, también la estación y los cargadores de
`T = 0`. El pago de `CPN` o `CEN` cuando el Análisis de Expansión decide la expansión no se registra
aparte como costo: sumarlo a la amortización contaría dos veces la misma inversión. `CPN` y `CEN` son
los umbrales de las condiciones de expansión y la base de la amortización; las vidas útiles están en
la sección 8.2 del notebook.

En el **Ingreso de auto a una estación (i)**, `R1` es el número aleatorio uniforme en [0, 1) que se
sortea en cada arribo y `PDCE` está expresado en porcentaje. Si `R1 ≥ PDCE / 100` el vehículo no
ingresa a la estación: es demanda no capturada, no ocupa cargador, no hace cola y no cuenta como
arrepentido en `CARRUM(i)`. El filtro es una rama de la rutina, previa a la actualización del estado,
y no una condición de la TEI: el próximo ingreso se agenda igual, y si el vehículo no pasa el filtro
la rutina termina sin modificar el estado ni evaluar ningún evento futuro condicionado. Lo mismo vale
para el arrepentimiento. Por eso la condición de la Carga en el Ingreso es sólo `CA(i) ≤ CD(i)`: se
evalúa únicamente para el auto que efectivamente entra a la estación.

Las condiciones sobre `CA(i)` se evalúan **después de actualizar el vector de estado**, como
corresponde a la metodología Evento a Evento: primero se modifica el estado por el evento actual y
recién entonces se evalúan sus eventos futuros condicionados. En el ingreso, el auto que llega y
efectivamente entra a la estación ya está sumado a `CA(i)`, y por eso hay cargador libre para él si `CA(i) ≤ CD(i)`; en el fin de carga,
el auto que se retira ya está restado, y por eso queda alguien esperando si `CA(i) ≥ CD(i)`. Las dos
condiciones no se solapan en `CA(i) = CD(i)` porque pertenecen a eventos distintos, y cuál de los dos
está ocurriendo lo determina el mínimo de la TEF antes de evaluar cualquier condición.

Los eventos que **suman capacidad** —**Reparación**, **Instalación de nuevo cargador** y
**Mantenimiento preventivo de cargadores**— disparan una carga condicionada con la misma condición
que el fin de carga y por el mismo motivo: quedó un cargador libre y hay que ver si alguien lo estaba
esperando, con `CD(i)` ya actualizado por el evento. Sin esa
condición, el cargador reparado o instalado queda ocioso al lado de la cola, porque cada fin de carga
habilita una sola carga nueva: se rompe el invariante `autos cargando = min(CA(i), CD(i))` y el
arrepentimiento sobrante se filtra a `CARRUM(i)`, que es lo que decide la instalación del cargador
siguiente. La Instalación agenda además la primera falla del cargador que instala (`TPFC(i)(j)`), que
si no quedaría en `HV` y ese cargador no fallaría nunca.

La **Construcción de nueva estación** no dispara ninguna carga: la estación se crea vacía
(`CA(i) = 0`), o sea que suma capacidad y cola al mismo tiempo, las dos en cero. Lo que sí genera son
los eventos propios de esa estación, que hasta ese momento no existían: su primer arribo `TPI(i)`, la
primera falla de cada uno de sus cargadores `TPFC(i)(j)` y su primer mantenimiento preventivo
`TPMP(i)`. En estas filas, `(i)` es la estación involucrada: la del cargador reparado o instalado,
la que se mantiene, o la que se acaba de construir. La estación se construye con **4 cargadores**,
que es la cantidad que ya supone la condición de expansión al proyectar su facturación con
`CPAACUM * 4`.

El ciclo de vida de un cargador encadena **instalación → fallo, fallo → reparación, reparación →
fallo**: `TFC` mide el tiempo hasta el fallo contado desde que el cargador entra en servicio, o sea
que el reloj de la falla corre únicamente mientras el cargador está disponible. Por eso la **Falla**
no agenda la falla siguiente —mientras el cargador está fuera de servicio `TPFC(i)(j) = HV`— y es la
**Reparación** la que agenda el próximo `TPFC(i)(j)`, igual que la **Instalación** lo hace con el
cargador que estrena.

**Falla con un vehículo cargando.** Si el cargador `(i)(j)` falla mientras está atendiendo, la carga
se interrumpe y **el vehículo se pierde**: se retira de la estación sin completar la carga y su
demanda queda en manos de la competencia. No vuelve a la cabecera de la cola ni retoma la carga
cuando el cargador se repara. La actualización de estado de la Falla, entonces, además de restar el
cargador de `CD(i)`, cancela el fin de carga pendiente (`TPC(i)(j) = HV`) y resta el vehículo de
`CA(i)`. Se eligió esta alternativa sobre las otras dos —reencolar al vehículo o dejar que retome la
carga al repararse— porque es la única que no obliga a arrastrar estado por vehículo (la fracción de
carga ya entregada y el lugar que le corresponde en la cola única) y porque es la más conservadora:
le pone precio a la falla, que es justamente el efecto que la variable de control `TMP` tiene que
poder mover.

Aun sacando un auto del sistema, la Falla sigue sin disparar ninguna carga condicionada. Si el
cargador estaba atendiendo, `CA(i)` y `CD(i)` bajan los dos en uno y los autos cargando pasan de
`min(CA(i), CD(i))` a `min(CA(i), CD(i)) − 1`, que es exactamente el que se perdió: los demás
cargadores siguen ocupados y no queda ninguno libre para ofrecerle a la cola. Si el cargador estaba
ocioso, `CA(i)` no cambia y ya se cumplía `CA(i) < CD(i)`. En los dos casos se mantiene el
invariante `autos cargando = min(CA(i), CD(i))` sin que la Falla habilite una carga nueva, y por eso
su fila en la TEI no lleva la carga condicionada que sí llevan los eventos que suman capacidad.

**Contabilidad del vehículo perdido.** La carga interrumpida no se factura: el vehículo se va sin
pagar y la estación no percibe ingreso por ella, pero sí computa como costo la energía que alcanzó a
entregar, prorrateada entre las franjas que atraviesa el tramo como cualquier otro consumo. Esa
energía se toma proporcional al tiempo efectivamente cargado, `E(TC) * (T − ICC(i)(j)) / TC`, donde
`E(TC)` es la energía de la carga completa según la regresión energía–tiempo e `ICC(i)(j)` el
instante en que empezó la carga en curso; el `TC` sorteado para esa carga se recupera como
`TPC(i)(j) − ICC(i)(j)`, así que alcanza con guardar `ICC(i)(j)`. Ese costo se suma también a
`CCUM` (ver *Margen por carga*). Con la recta por el origen que se
adopta para la regresión (sección 7 del notebook), prorratear la energía total equivale a evaluar la
recta en el tiempo efectivamente cargado; con una recta de ordenada al origen negativa, como la del
TP 4, evaluarla en el tiempo transcurrido daría energía negativa en las cargas interrumpidas temprano.

El vehículo perdido **no cuenta como arrepentido**: no entra en `CARRUM(i)` ni en `PARR(i)`. El
arrepentimiento mide impaciencia frente a la cola, y `CARRUM(i)` es el acumulador que decide la
instalación de un cargador nuevo: sumarle las pérdidas por falla haría que el modelo responda a un
problema de disponibilidad técnica comprando capacidad, cuando la palanca que le corresponde es
`TMP`. Se contabiliza aparte en `CAPF(i)` y se reporta como `PAPF(i)` sobre los vehículos que
ingresaron a la estación —los que pasaron el filtro `PDCE`—, de modo que atendidos, arrepentidos y
perdidos por falla cierren el 100 % de los ingresos. A diferencia de `CARRUM(i)`, el Análisis de
Expansión no resetea `CAPF(i)`, porque no interviene en ninguna condición. La permanencia del
vehículo perdido sí se acumula en `PPS(i)`, contada desde su ingreso hasta la falla: estuvo en el
sistema todo ese tiempo, aunque se haya ido sin cargar.

El **Mantenimiento preventivo de cargadores (i)** es instantáneo y no saca cargadores de servicio:
repara todos los cargadores fallados de la estación —cancela sus reparaciones pendientes, con
`TPRC(i)(j) = HV`, y sube `CD(i)`, que queda en `CC(i)`— y recalcula el `TPFC(i)(j)` de todos los
cargadores de la estación: cancela la falla programada (`TPFC(i)(j) = HV`) y sortea otra. Como suma
capacidad, dispara la misma carga condicionada que la Reparación y la Instalación; y como puede
devolver varios cargadores a servicio de una sola vez, la condición `CA(i) ≥ CD(i)` se evalúa una
vez por cada cargador que vuelve a estar en servicio.

**Costo correctivo.** El costo correctivo de una falla se imputa en su **Reparación**, con el `TRC`
sorteado en la Falla (`TRCF(i)(j)`). Si un Mantenimiento preventivo repara el cargador antes, la falla no tiene costo
correctivo: la arregla la visita preventiva, que ya se cobra en `CMPR`.

**Disciplina de cola dentro de la estación:** cada estación atiende con una **única cola FCFS** común a
todos sus cargadores. El auto que espera toma el primer cargador que se libera; no se forma una fila
por cargador ni se elige cargador al ingresar. Por eso el estado es `CA(i)` y no un vector por
cargador: los `CD(i)` primeros autos están cargando, el resto espera en la cola común, y el
arrepentimiento se evalúa sobre esa cola y no sobre la de un cargador en particular. La elección se
apoya en que es la disciplina que se observa en la práctica — en la playa de una estación de servicio
los autos que esperan no pueden apilarse detrás de un cargador ocupado teniendo otro libre — y es la
que las redes de carga están formalizando con listas de espera únicas por estación. Es además la
disciplina de la M/M/c, que es el modelo más usado en la literatura de estaciones de carga.

Esta disciplina supone que: (a) los `CC(i)` cargadores de una estación son homogéneos e
intercambiables, cuando en la realidad los conectores no lo son (CCS, CHAdeMO, AC) y eso generaría una
cola por tipo de conector; y (b) no hay reserva de turno, cuando las apps de las redes de carga ya
muestran disponibilidad en tiempo real y anuncian la reserva — atender por orden de llegada
sobrestima la espera respecto de un sistema con reservas.

**Arrepentimiento: sólo balking voluntario.** El auto que pasó el filtro `PDCE` y no encuentra
cargador libre decide en el acto si espera o se va; una vez que entró a la cola ya no se arrepiente.
Se descarta el *reneging* —abandonar la cola después de haber esperado un rato— porque obligaría a
arrastrar un tiempo de permanencia por vehículo dentro de la cola única, que es justamente el estado
que la disciplina FCFS evita.

La decisión es parte de la rutina del Ingreso y se toma **antes de actualizar el vector de estado**,
con el estado que el auto encuentra al llegar. Si `CA(i) < CD(i)` hay un cargador libre y no hay nada
que decidir. Si `CA(i) ≥ CD(i)`, todos los cargadores en servicio están ocupados y el usuario decide
en dos pasos:

1. **Los que no esperan nunca.** Se sortea `R2`, uniforme en [0, 1). Si `R2 < PUNEN / 100` el usuario
   se retira sin evaluar nada más: es el segmento que declara irse apenas encuentra el punto ocupado.
2. **Los demás comparan.** El usuario estima cuánto va a tardar con lo único que ve desde el auto
   —los autos que tiene adelante y los cargadores en servicio— y lo contrasta con su propia
   paciencia: `EEU = (q + 1) · TCP / CD(i)`, con `q = CA(i) − CD(i)` los autos que ya están
   esperando, y `PU = FI · TC`. Si `PU > EEU` se queda en la cola; si no, se arrepiente. `q + 1` es la
   cantidad de cargas que tienen que terminar antes de que le toque.

El auto que se arrepiente **nunca ingresa a la cola**: no modifica `CA(i)`, suma uno a `CARRUM(i)` y
la rutina termina ahí, sin evaluar ningún evento futuro condicionado. El que decide esperar suma uno a
`CA(i)` como cualquier otro ingreso, pero no dispara la carga, porque al sumarse queda
`CA(i) > CD(i)`: espera a que un fin de carga, una reparación, una instalación o un mantenimiento
preventivo liberen un cargador. Por eso el arrepentimiento no figura en la TEI: no es un evento ni
dispara uno, es una rama de la rutina del Ingreso, igual que el filtro `PDCE`.

`TC` se sortea **en el Ingreso y no al empezar la carga**, porque `PU` lo necesita antes de decidir, y
es el mismo valor que después gobierna la carga si el auto se queda. La consecuencia es que el que
espera es sistemáticamente un usuario de carga larga, así que la permanencia efectiva en cola queda
por encima de `EEU`. Es un efecto del modelo, no un desvío a corregir.

Como el `TC` ya está sorteado cuando el auto entra a la cola, se lo guarda en `CTC(i)(j)`, la cola de
tiempos de carga de la estación `i`, donde `j` es la posición en la cola única (no un cargador). El
que ingresa y espera se agrega al final; cada vez que un evento dispara una Carga en la estación `i`
con cola, el auto de la posición 1 sale de `CTC(i)` y su `TC` define `TPC(i)(j)`. Si al ingresar hay
un cargador disponible, el `TC` se usa directamente y no pasa por `CTC(i)`. En todo momento la
longitud de `CTC(i)` es `max(0, CA(i) − CD(i))`.

**De dónde sale `EEU`.** `(q + 1) · TCP / CD(i)` es la espera condicional de una fila única atendida
por `CD(i)` servidores: con todos ocupados, las salidas ocurren a razón de una cada `TCP / CD(i)` y el
que llega necesita `q + 1` salidas para que le toque. Es la regla de decisión de la **cola
observable con varios servidores** de Knudsen (1972): el que llega ve cuántos usuarios hay en el
sistema, estima así su espera y entra sólo si le conviene. La comparación contra la paciencia propia
sigue a IDEAS (Chattopadhyay y Kar, 2024), cuya ecuación (9) define la paciencia como una fracción `z`
del tiempo de carga del propio usuario —nuestro `FI`— y cuya ecuación (5) la contrasta contra la
espera estimada. Nos apartamos de IDEAS en un punto: su estimación suma aparte el remanente de la
carga en curso, y la nuestra la cuenta entera dentro del `q + 1`.

Ese apartamiento sesga `EEU` hacia arriba, y es deliberado. Mientras el coeficiente de variación de
`TC` sea menor que 1, el remanente medio de una carga en curso, `E[TC²] / (2 · E[TC])`, queda por
debajo del `TCP` que `EEU` le atribuye. Pero `EEU` no es una predicción de la espera real sino la
estimación que arma el conductor, que no ve cuánto le falta a la carga en curso y no tiene más
remedio que suponerla entera. El modelo no afirma que la espera vaya a ser `EEU`, afirma que el
usuario cree que va a ser `EEU`.

**Parámetros y supuestos del arrepentimiento.** `PUNEN` y `FI` salen los dos del EAFO Consumer
Monitor 2023, que publica la espera que los conductores declaran tolerar en un punto de carga público
ocupado: 31 % no espera, 32 % hasta 15 min, 18 % hasta 30 min, 13 % hasta 1 h y 6 % más. `PUNEN` es el
primer tramo, 31 %. `FI` se obtiene como `E[TMEU | TMEU > 0] / TCP`, donde `TMEU` es el tiempo máximo
de espera declarado: se toma la paciencia media **entre los que sí esperan**, para no contar dos veces
al segmento que ya modela `PUNEN`. Con el extremo superior de cada tramo como valor representativo, y
180 min para el tramo abierto, la media total de la encuesta es 28,8 min y la media entre los que
esperan es `28,8 / 0,69 = 41,7` min. Por construcción, la paciencia media total del modelo,
`(1 − PUNEN / 100) · FI · TCP`, reproduce los 28,8 min de la encuesta.

`FI` y `TCP` son valores fijos, pero su valor numérico se calcula recién al reajustar la FDP de `TC`
con el pipeline del TP final: `TCP` es la `E[TC]` de esa FDP truncada, y `FI` sale de dividir los
41,7 min por ese `TCP`. No se reciclan los valores del TP 4.

Se supone además que: (a) la paciencia escala proporcionalmente al `TC` propio del usuario; y (b) el
usuario distingue los cargadores fuera de servicio de los ocupados, o sea que lee `CD(i)` y no
`CC(i)`, cuando en la práctica un cargador fallado puede parecer simplemente ocupado.

El cambio de franja horaria no genera ningún evento en la TEI ni ninguna TEF propia, y eso supone
que: (a) el `IA` se sortea con la FDP de la franja y el tipo de día vigentes en el momento de
generarlo, de modo que un arribo puede terminar cayendo dentro de otra franja — se acepta ese
desfasaje, más notorio en la franja nocturna (20:00–07:59), que es la más larga y la de intervalos más
grandes; y (b) como no hay evento en los bordes de franja (08:00, 13:00 y 20:00), los acumuladores
ponderados por tiempo de los resultados por franja, y el costo de la energía, que también cambia por
franja, se calculan prorrateando cada tramo entre las franjas que atraviesa, en lugar de atribuirlo
entero a una sola.

**Cierre de mes.** Los cargos mensuales de la tarifa —el fijo (`CFM`), el de potencia contratada
(`CPC`) y el de potencia adquirida (`CPA`)— y el beneficio mensual se calculan una vez por mes, con
los datos de ese mes. El cambio de mes tampoco es un evento ni tiene TEF propia, y no se resuelve en
el Análisis de Expansión, que no tiene que ver con la facturación: **en cada evento**, el avance del
reloj, que hace el loop principal antes de la rutina del evento, compara el mes de `T`,
`⌊T / MIN_POR_MES⌋` (con el mes de 30 días como convención), con `MEC`, el mes en curso. Si cambió,
cierra el mes `MEC`:

1. Imputa a cada estación construida el cargo fijo y el de potencia contratada, `CFM + CPC * PCT`,
   por el mes completo, también a la que se construyó durante ese mes: son cargos mensuales y no se
   prorratean por minuto. Imputa además el de potencia adquirida, `CPA * PAUM(i)`, con
   `PAUM(i) = PNC * MCCUM(i)`.
2. Calcula el beneficio del mes: la recaudación de las cargas completadas en el mes, menos el costo de
   toda la energía entregada, el mantenimiento preventivo y correctivo, la amortización del mes y los
   cargos del punto 1. Para `BM(i)`, los cargos mensuales, que se imputan de una sola vez, se reparten
   entre las franjas en proporción a los minutos de cada una en el mes (un mes de 30 días no tiene
   una cantidad entera de semanas, así que la parte del fin de semana cambia de un mes a otro); el resto de
   los componentes se asigna a las franjas en las que ocurre, y la amortización, que corre por minuto,
   se prorratea entre las franjas que atraviesa cada tramo, como los demás acumuladores.
3. Vuelve `MCCUM(i)` a la cantidad de cargadores cargando en ese instante, `min(CA(i), CD(i))`, porque
   las cargas en curso siguen en el mes nuevo, y avanza `MEC` al mes de `T`.

`MCCUM(i)` se actualiza cada vez que empieza una carga en la estación `i`:
`MCCUM(i) = max(MCCUM(i), min(CA(i), CD(i)))`. Un evento que ocurre exactamente en el borde,
`T = k * MIN_POR_MES`, ya pertenece al mes nuevo: primero se cierra el anterior y después el evento
actualiza su estado. El primer Análisis de Expansión ocurre en `T = MIN_POR_MES` y los siguientes cada
un mes, así que todos caen exactamente en un borde, `T = k * MIN_POR_MES`: todo mes empieza con un
evento en su borde, y ahí se detecta el cambio de mes. El tramo `[T_anterior, T)` que termina en el
borde pertenece entero al mes que se cierra, así que la rutina lo acumula antes de cerrarlo. Por eso
ningún tramo entre dos eventos atraviesa un cambio de mes: los acumuladores ponderados por tiempo se
prorratean entre las franjas, pero no hace falta cortarlos por mes. El motor lo verifica con una
aserción.

**Imputación de los resultados a franja y mes.** Cada resultado se imputa a la franja y al mes en que
ocurre lo que mide, con dos reglas:

1. Lo que se acumula por tiempo —el tiempo ocioso, la disponibilidad de los cargadores, la permanencia
   en el sistema y la amortización— se suma tramo a tramo, prorrateado entre las franjas que atraviesa
   cada tramo, y cada tramo cae dentro de un único mes.
2. Lo que se cuenta por evento se imputa a la franja y al mes del instante del evento: el ingreso y el
   arrepentimiento, a los del ingreso; la pérdida por falla, a los de la falla; la carga completada y
   su recaudación, a los de su fin; los mantenimientos preventivo y correctivo, a los del evento en que
   se imputan. El costo de la energía de una carga va al mes en que termina o en que la corta la falla,
   como en `CCUM`, repartido entre las franjas que atraviesa la carga (ver *Contabilidad del vehículo
   perdido*).

Es la misma regla que ya usan `ECUM`, `NCUM` y `CCUM` (ver *Margen por carga*), y vale igual para las
franjas que para los meses. Un auto que ingresa en una franja o un mes y se va en otro aporta a los
dos: su ingreso a uno y su salida al otro. Por eso la identidad atendidos + arrepentidos + perdidos por
falla = 100 % de los ingresos se cumple para el horizonte en conjunto —salvo por los autos que siguen
en las estaciones al cierre del último mes completo, porque la corrida termina sin vaciamiento— y no
exactamente en cada franja y mes: la diferencia son los autos que están en la estación en el cambio.
Se acepta a cambio de que cada mes se cierre con lo que pasó en él, sin reescribir meses ya cerrados.
En el horizonte, la identidad exacta es ingresos = atendidos + arrepentidos + perdidos por falla +
`Σ CA(i)` al cierre del último mes completo.

---

## Variables Auxiliares mencionadas

- **CARRUM(i)** (Cantidad de Arrepentidos del Último Mes por estación)
- **ECP** (Energía Cargada Promedio: `ECUM / NCUM`, en kWh; se calcula en cada Análisis de Expansión)
- **CCP** (Costo por Carga Promedio: `CCUM / NCUM`, en $; se calcula en cada Análisis de Expansión)
- **ECUM** (Energía Cargada en el Último Mes: energía de las cargas completadas en la red, en kWh)
- **CCUM** (Costo de la energía Cargada en el Último Mes: costo de toda la energía entregada en la red, incluida la de las cargas interrumpidas por falla, en $)
- **NCUM** (Número de Cargas completadas en la red en el Último Mes)
- **CCR** (Cantidad de Cargadores de la Red: `Σ CC(i)`, instalados al momento del Análisis de Expansión, fallados incluidos)
- **CPAACUM** (Cantidad Promedio de Autos Atendidos por Cargador en el Último Mes: `NCUM / CCR`; atendidos son los que completaron la carga)
- **CAPF(i)** (Cantidad de Autos Perdidos por Falla en la estación (i), acumulada en toda la corrida)
- **ICC(i)(j)** (Instante de Comienzo de la Carga en curso en el cargador (i)(j))
- **TRCF(i)(j)** (`TRC` sorteado en la Falla en curso del cargador (i)(j): la Reparación lo usa para el costo correctivo, y se descarta si un Mantenimiento preventivo repara antes el cargador)
- **PU** (Paciencia del Usuario que llega: `FI · TC`, en minutos)
- **EEU** (Espera Estimada por el Usuario que llega, en minutos)
- **CTC(i)(j)** (Cola de Tiempos de Carga: `TC` del auto en la posición `j` de la cola única de la estación (i), sorteado en el Ingreso)
- **MCCUM(i)** (Máxima cantidad de Cargadores Cargando a la vez en la estación (i) en el Último Mes)
- **PAUM(i)** (Potencia Adquirida de la estación (i) en el Último Mes: `PNC · MCCUM(i)`, en kW; define el cargo por potencia adquirida del mes)
- **MEC** (Mes En Curso: `⌊T / MIN_POR_MES⌋` en el último cierre de mes; el avance del reloj de cada evento lo compara con el mes de `T` para detectar el cambio de mes)
- **CAFH** (Cantidad de Autos al Fin del Horizonte: `Σ CA(i)` al cierre del último mes completo; cierra la identidad de conservación de autos)

### Acumuladores de resultados

Todos por franja `(i)` y mes `(m)`, como los resultados. Los que se acumulan por tramo se prorratean
entre las franjas que atraviesa cada tramo; los demás se imputan a la franja y el mes del evento (ver
*Imputación de los resultados a franja y mes*).

- **CI(i)(m)** (Cantidad de Ingresos: autos que pasaron el filtro `PDCE`, arrepentidos incluidos; en el Ingreso)
- **CARR(i)(m)** (Cantidad de ARRepentidos; en el Ingreso)
- **CAA(i)(m)** (Cantidad de Autos Atendidos: los que completaron la carga; en el fin de Carga)
- **CPF(i)(m)** (Cantidad de autos Perdidos por Falla; en la Falla)
- **SPS(i)(m)** (Sumatoria de Permanencia en el Sistema: `Σ Δt · CA(i)`, en min·auto; por tramo)
- **SEC(i)(m)** (Sumatoria de Espera en Cola: `Σ Δt · max(0, CA(i) − CD(i))`, en min·auto; por tramo)
- **STO(i)(m)** (Sumatoria de Tiempo Ocioso: `Σ Δt · (CD(i) − min(CA(i), CD(i)))`, en min·cargador; por tramo)
- **STD(i)(m)** (Sumatoria de Tiempo Disponible: `Σ Δt · CD(i)`, en min·cargador; por tramo)
- **STI(i)(m)** (Sumatoria de Tiempo Instalado: `Σ Δt · CC(i)`, en min·cargador; por tramo)
- **REC(i)(m)** (RECaudación: `RC · E(TC)` de las cargas completadas, en $; en el fin de Carga)
- **CEE(i)(m)** (Costo de la Energía Entregada, la de las cargas completadas y la de las interrumpidas, en $; en el fin de Carga o en la Falla, repartido entre las franjas que atraviesa la carga)
- **CMPR(i)(m)** (Costo de Mantenimiento PReventivo, en $; en el Mantenimiento preventivo)
- **CMC(i)(m)** (Costo de Mantenimiento Correctivo, en $; en la Reparación)
- **AMO(i)(m)** (AMOrtización de cargadores y estaciones, en $; por tramo)
- **CTM(i)(m)** (Cargos de la Tarifa Mensuales: `CFM + CPC · PCT + CPA · PAUM(i)` de cada estación construida, en $; en el cierre de mes, repartidos entre las franjas por sus minutos en el mes)

## Valores Fijos mencionados

- **CC_MAX** (Cantidad de Cargadores por estación MÁXimos: 10. Fuente: https://www.mdpi.com/2071-1050/14/17/11033)
- **CPN** (Costo de un Puesto Nuevo: equipo cargador e instalación, $2 499 500)
- **CE_MAX** (Cantidad de Estaciones MÁXimas: 15, una por comuna de CABA)
- **CEN** (Costo de una Estación Nueva: 4 puestos e infraestructura de la estación, $11 348 000)
- **PNC** (Potencia Nominal de un Cargador: 7,04 kW, la máxima del cargador de referencia, monofásico de 220 V y 32 A)
- **PCT** (Potencia ConTratada por estación: `PNC · CC_MAX` = 70,4 kW, con simultaneidad del 100 %; Tarifa 3)
- **TIC** (Tiempo de Instalación de Cargador: 13,4 días, o sea 19 296 min. Fuente: Puget Sound Energy, *Transportation Electrification Summary Report*, 2025)
- **TCE** (Tiempo de Construcción de Estación: 12 meses, o sea 518 400 min. Fuentes: Atlas Public Policy, *Cost Savings from Improving Energization Timelines for EV Charging*, 2026; CPUC, decisión 24-09-020, 2024)
- **TRIC** (Tiempo de Recupero de la Inversión en un Cargador, en meses: supuesto igual a `TIC`, o sea 19 296 / 43 200 ≈ 0,45 meses)
- **TRIE** (Tiempo de Recupero de la Inversión en una Estación, en meses: supuesto igual a `TCE`, o sea 12 meses)
- **PUNEN** (Porcentaje de Usuarios que No Esperan Nunca: 31 %)
- **FI** (Factor de Impaciencia: `41,7 / TCP`, a calcular al reajustar `TC`)
- **TCP** (Tiempo de Carga Promedio: `E[TC]` de la FDP ajustada y truncada, a calcular al reajustar `TC`)

`TIC` y `TCE` son los tiempos de obra que transcurren entre la decisión del Análisis de Expansión y el
evento que efectivamente suma la capacidad. Para pasarlos a minutos, que es la unidad en la que
trabaja el modelo, se toma el mes de 30 días como convención. `TIC` es el tiempo de obra promedio
de los proyectos con sólo cargadores Nivel 2 del programa de carga para flotas de Puget Sound
Energy. `TCE` es el escenario mejorado de Atlas Public
Policy (12 meses desde la identificación del sitio hasta la puesta en servicio, contra 18 del
escenario base), coherente con el objetivo de la CPUC para la conexión a cargo de la distribuidora
(182 días corridos en promedio, 335 como máximo). La justificación de los dos está en la sección 8.1
del notebook.

De los costos de `CPN` y `CEN`, el equipo cargador, su instalación y el tablero con su alimentación
salen de precios publicados; la obra civil, la ingeniería y la señalización son supuestos,
porque no se encontraron fuentes (sección 8.2 del notebook). El resto de la estructura de
costos (tarifa de la energía, amortización y mantenimiento) está en la sección 8 del notebook.

---

## Referencias

- Carlana Rivero, Loglen, Millán y Ojeda Cabrera. Estudio de la eficiencia técnica y operativa en la
  infraestructura de carga de vehículos eléctricos a través de la simulación de eventos discretos en
  la Ciudad Autónoma de Buenos Aires. Trabajo Práctico 4, Simulación, UTN — FRBA.
- Knudsen, N. C. (1972). Individual and Social Optimization in a Multiserver Queue with a General
  Cost-Benefit Structure. *Econometrica*, 40, 515–528.
- Chattopadhyay, A. y Kar, S. (2024). IDEAS: Information-Driven EV Admission in Charging Station
  Considering User Impatience to Improve QoS and Station Utilization. arXiv:2403.06223.
- European Alternative Fuels Observatory (2024). *Consumer Monitor 2023 — EU Aggregated Report*.
