# Propuesta de Trabajo Práctico Final — Simulación

**UTN – FRBA** · Ingeniería en Sistemas de Información
**Cátedra:** Simulación
**Docentes:** Ing. Gladys Alfiero, Ing. Erica M. Milin, Ing. Silvia Quiroga

> Propuesta **original**, tal como se entregó a la cátedra (conversión a markdown del `.docx`
> entregado). No se modifica: los cambios al modelo van en [Propuesta_TP-FINAL.md](Propuesta_TP-FINAL.md),
> la versión evolucionada.

---

| Calificación | Fecha otorgada | Correcciones |
|---|---|---|
| | | |

### Datos de los integrantes del equipo

| | Apellido | Nombres | Legajo | Primer parcial | Segundo parcial |
|---|---|---|---|---|---|
| 1 | Carlana Rivero | Agustín | 212.953-0 | 6 | - |
| 2 | Loglen | Luca Manuel | 213.000-2 | 6 | - |
| 3 | Millán | Juan Ignacio | 208.780-7 | 6 | - |
| 4 | Ojeda Cabrera | Carlos Daniel | 209.116-1 | 7 | - |
| **Promedio general del equipo** | | | | 6,25 | |

### Fechas preferidas para defensa oral del trabajo

(la 1 es la de mayor prioridad; la 6 es la de menor prioridad)

| | Fecha | | Fecha |
|---|---|---|---|
| 1 | 22 de Septiembre de 2026 | 4 | 8 de Diciembre de 2026 |
| 2 | 23 de Septiembre de 2026 | 5 | 15 de Diciembre de 2026 |
| 3 | 1 de Diciembre de 2026 | 6 | 16 de Febrero de 2027 |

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

***<u>Características importantes:</u>***

- **Comportamiento dinámico de la demanda**: Se contabilizan únicamente los vehículos eléctricos e
  híbridos recargables por enchufe, y se le resta el porcentaje de usuarios que cargan en su
  domicilio. A corto plazo, la variabilidad de la demanda se gestiona mediante distintas franjas
  horarias para días hábiles y fines de semana. A largo plazo, el crecimiento se modela con una curva
  logística, en forma de "S".
- **Estructura dinámica de costos**: El costo de la energía fluctúa dependiendo de las tarifas por
  franja horaria (picos y valles). A esto se le suman los costos variables de mantenimiento, la
  amortización por instalación de nueva infraestructura, y los costos directos de inversión requeridos
  para agregar cada nuevo puesto de carga o construir una nueva estación.
- **Expansión dinámica de la infraestructura**: El sistema permite agregar nuevos puestos y estaciones
  de forma dinámica durante la simulación. La decisión se basa en la conveniencia económica: se
  incorpora un nuevo cargador si la pérdida por demanda rechazada (falta de capacidad) resulta mayor
  al costo de instalarlo, o bien, se construye una nueva estación si la ganancia potencial por captar
  una mayor porción de la demanda supera los costos de agregar dicha estación.
- **Variables de control estratégico:** El modelo permite configurar distintos escenarios para buscar
  el equilibrio técnico, operativo y financiero mediante tres variables clave:
  - *<u>Recaudación por Carga (RC)</u>*: Medida en $/kWh. Define el precio de venta de la energía al
    consumidor, permitiendo buscar el valor óptimo que maximice el beneficio financiero frente a los
    costos fluctuantes de la estación.
  - *<u>Tiempo entre Mantenimientos Preventivos (TMP):</u>* Medido en días. Establece la frecuencia con
    la que se revisan los cargadores. Variar el TMP permite analizar el balance entre los costos de
    realizar el mantenimiento y las pérdidas económicas por indisponibilidad técnica.
  - *<u>Porcentaje de Demanda a Capturar por Estación (PDCE):</u>* Determina qué porción del mercado
    total es absorbida por cada estación. Sirve para simular cómo se distribuyen los vehículos en la
    red y evaluar si capturar un mayor porcentaje justifica económicamente la construcción de nuevas
    estaciones ante el crecimiento del parque automotor eléctrico. También tiene en consideración que
    una parte de la demanda será captada por la competencia.

---

## ¿Qué complejidad que extienda los casos vistos durante las clases tiene la simulación propuesta?

Este modelo plantea varias complejidades, las cuales se detallan a continuación:

- **Variabilidad de la demanda mediante franjas horarias**: El flujo de clientes no será constante. La
  operatoria se dividirá entre días de semana y fines de semana, y a su vez, estará segmentada en
  distintas franjas horarias. Cada una de estas franjas y tipos de día (semana o fin de semana) tendrá
  asignada una función de densidad de probabilidad (FDP) de intervalos de arribos (IA) diferente,
  simulando los picos y valles de demanda reales.
- **Crecimiento de la demanda a largo plazo:** La demanda real no solo varía mediante franjas
  horarias, también varía a largo plazo, y sobre todo en un país donde la incorporación de autos
  eléctricos es reciente. En otros países bajo situaciones similares, se ha observado que por un
  tiempo la demanda crece de forma acelerada, hasta llegar a un punto de inflexión a partir del cual
  crece de forma desacelerada. Este comportamiento se describe con una curva logística, la cual tiene
  forma de "S" (P(t) = K / (1 + A . e<sup>- r.t</sup>)). Es por eso que ajustaremos dicha curva al
  historial en CABA (basándonos en las características de la misma para otros países), y obtendremos
  de ella un Factor (variable en el tiempo) por el cual multiplicaremos nuestros Intervalos entre
  Arribos, para que disminuyan en el periodo de aceleración y aumenten en el período de
  desaceleración.
- **Múltiples estaciones y cargadores:** El sistema comienza con 1 estación y 4 cargadores, pero la
  cantidad de cargadores puede ampliarse a medida que aumenta la demanda, así como pueden aumentar la
  cantidad de estaciones cuando convenga capturar una mayor porción de la demanda. Cada 1 mes, se
  realiza un análisis de expansión, en el que se evalúan ambos casos en función de su conveniencia
  económica: si la demanda perdida por falta de capacidad representa una pérdida mayor al costo de
  incorporar un nuevo cargador, se agrega un puesto; y si la demanda que se podría captar en una nueva
  estación representa una ganancia mayor al costo de construirla, se agrega una nueva estación. Ambas
  expansiones tendrán un límite, dado por el espacio físico (CC_MAX y CE_MAX). Cada estación captura
  un porcentaje determinado de la demanda total (PDCE), por lo que los vehículos se distribuyen entre
  las distintas estaciones, y dentro de cada una son atendidos por sus respectivos cargadores. De esta
  forma, la cantidad de estaciones y puestos evoluciona durante la simulación según la demanda y la
  conveniencia económica de ampliar la infraestructura.
- **Falla y mantenimiento de cargadores**: Los cargadores no poseen disponibilidad permanente. Estos
  pueden fallar de manera aleatoria respecto a una FDP, y cuando sucede permanecen fuera de servicio
  una cantidad de tiempo aleatoria que está dada por otra FDP (hasta completar su reparación). Además,
  todos los cargadores reciben mantenimiento preventivo cada cierta cantidad de días (nuestra variable
  de control "TMP"). Estos mantenimientos hacen que se vuelva a calcular el momento de la próxima
  falla de cada uno. De esta forma, simular con distintas frecuencias de mantenimiento permite analizar
  cómo cambian los costos, la disponibilidad de los cargadores, las esperas, el arrepentimiento de los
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
- **TFC** (Tiempo entre Fallas de un Cargador, medido en minutos)
- **TRC** (Tiempo para Reparar un Cargador, medido en minutos)

#### Control

- **RC** (Recaudación por Carga, medido en $/kWh)
- **TMP** (Tiempo entre Mantenimientos Preventivos, medido en días)
- **PDCE** (Porcentaje de Demanda a Capturar por Estación)

#### Resultado

- **BM(i)** (Beneficio Mensual por franja horaria)[^1]
- **PTO(i)** (Porcentaje de Tiempo Ocioso por franja horaria)
- **PEC(i)** (Porcentaje de Espera en Cola por franja horaria)
- **PPS(i)** (Promedio de Permanencia en el Sistema por franja horaria)
- **PARR(i)** (Porcentaje de Arrepentimiento por franja horaria)
- **PDC(i)** (Porcentaje de Disponibilidad de Cargadores por franja horaria)
- **BMP** (Beneficio Mensual Promedio)
- **PTOP** (Porcentaje de Tiempo Ocioso Promedio)
- **PECP** (Porcentaje de Espera en Cola Promedio)
- **PPSP** (Promedio de Permanencia en el Sistema Promedio)
- **PARRP** (Porcentaje de Arrepentimiento Promedio)
- **PDCP** (Porcentaje de Disponibilidad de Cargadores Promedio)

#### Estado

- **CA(i)(j)** (Cantidad de Autos por cargador de cada estación)[^2]
- **CC(i)** (Cantidad de Cargadores por estación)
- **CE** (Cantidad de Estaciones)

### TEF

**TPI(i)** (Tiempo de Próximo Ingreso por estación),
**TPC(i)(j)** (Tiempo de Próxima Carga por puesto y estación),
**TPAE** (Tiempo de Próximo Análisis de Expansión),
**TPIC** (Tiempo de Próxima Instalación de Cargador),
**TPCE** (Tiempo de Próxima Construcción de Estación),
**TPFC(i)(j)** (Tiempo de Próxima Falla de Cargador),
**TPRC(i)(j)** (Tiempo de Próxima Reparación de Cargador),
**TPMP(i)** (Tiempo de Próximo Mantenimiento Preventivo por estación)

---

## <u>TEI</u> o Clasificación de eventos (según corresponda)

| Evento | Evento Futuro no Condicionado | Evento Futuro Condicionado | Condición |
|---|---|---|---|
| Ingreso de auto a una estación | Ingreso de auto a una estación (i) | Carga de auto en un cargador de una estación (i) (j) | `CA(i)(j) ≤ CC(i)` |
| Carga de auto en un cargador de una estación (i) (j) | - | Carga de auto en un cargador de una estación (i) (j) | `CA(i)(j) ≥ CC(i)` |
| Análisis de Expansión | Análisis de Expansión | Instalación de nuevo cargador (i) | `TPIC = HV && CC(i) < CC_MAX && CARRUM(i) * (RC * ECP - CCP) > CPN` |
| | | Construcción de nueva estación | `TPCE = HV && CE < CE_MAX && PDCE * CE < 100 && CPAACUM * 4 * (RC * ECP - CCP) > CEN` |
| Instalación de nuevo cargador (i) | - | - | - |
| Construcción de nueva estación | - | - | - |
| Falla de un cargador (i) (j) | Falla de un cargador (i) (j) | Reparación de un cargador (i) (j) | `TPRC(i)(j) = HV` |
| Reparación de un cargador (i) (j) | - | - | - |
| Mantenimiento preventivo de cargadores (i) | Mantenimiento preventivo de cargadores (i) | - | - |

En el documento original, las dos filas del Análisis de Expansión son una sola celda de evento que
ocupa dos renglones, uno por cada evento futuro condicionado.

**Variables Auxiliares mencionadas**

- CARRUM(i) (Cantidad de Arrepentidos del Último Mes por estación)
- ECP (Energía Cargada Promedio)
- CPAACUM (Cantidad Promedio de Autos Atendidos por Cargador en el Último Mes)

**Valores Fijos mencionados**

- CC_MAX (Cantidad de Cargadores por estación MÁXimos)\
  CCP (Costo por Carga Promedio)
- CPN (Costo de un Puesto Nuevo)
- CE_MAX (Cantidad de Estaciones MÁXimas)
- CEN (Costo de una Estación Nueva)

---

## Comentarios del documento

El `.docx` entregado tiene dos comentarios del equipo, anclados en estos lugares:

[^1]: Sobre la lista de resultados, de `BM(i)` a `PDCP` (Agustín Carlana Rivero): "i: franja horaria".
[^2]: Sobre `CA(i)(j)` (Juan Ignacio Millán): "i: numero de estacion j: numero de cargador/puesto".
