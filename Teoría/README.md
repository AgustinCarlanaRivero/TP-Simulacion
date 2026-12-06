# Teoría de Simulación — índice

Material teórico de la cátedra (UTN-FRBA) convertido a markdown. Para cada documento hay un resumen y su
relevancia para el TP Final (red de estaciones de carga de vehículos eléctricos, evento a evento; ver
[Propuesta_TP-FINAL.md](../Propuesta_TP-FINAL.md)). Se excluyeron algunos temas de la materia que no
aplican al TP.

## Índice

| # | Documento | Tema | Relevancia | Uso principal en el TP |
|---|---|---|---|---|
| 1 | [Clase Teórica](<1. Clase Teórica.md>) | Introducción, análisis previo, TEI/TEF | **Alta** | Clasificación de variables, formato de la TEI, algoritmo EaE |
| 1.1 | [Simulación — Teoría](<1.1. Simulacion_Teoria.md>) | Método científico, etapas, evaluación vs validación | Media | Marco teórico y validación en el informe |
| 1.2 | [Modelos y Simulación](<1.2. MODELOS Y SIMULACIÓN.md>) | Sistema, modelo, escenario/imagen, variables | Media | Marco teórico; escenarios de experimentación |
| 2 | [Clase EaE](<2. Clase EaE.md>) | Metodología evento a evento | **Alta** | Base de todo el motor: reglas de TEI, `HV`, PPS, PTO, arrepentimiento |
| 3 | [Clase PEC](<3. Clase PEC.md>) | Promedio de espera en cola | Media | Cálculo de `PEC`; TEI con una fila por servidor |
| 4 | [Variables Aleatorias](<4. Variables_Aleatorias.md>) | Generación de VA, transformada inversa, rechazo | **Alta** | Respaldo de `rvs_truncado` y `SorteosEnBloque` |
| 5 | [Clase Colas](<5. Clase Colas.md>) | N puestos con N colas y con 1 cola | **Alta** | Cola única por estación: condiciones `CA(i) ≤ CD(i)` / `CA(i) ≥ CD(i)` |
| 6 | [Tiempo Comprometido](<6. Tiempo Comprometido 1 - 2 - N puestos.md>) | Metodología de tiempo comprometido | Baja | Contraste metodológico en el informe |
| 7 | [Clase Δt constante](<7. Clase Delta t constante.md>) | Metodología Δt constante, stock | Baja | Contraste metodológico en el informe |
| 8 | [Determinación de la metodología](<8. Clase Determinación de la metodología.md>) | Criterio de 4 pasos EaE vs Δt | **Alta** | Justificación formal de EaE; patrón de guarda `= HV` |
| 8.1 | [Ejercicios de Stock — Diferencias](<8.1. Ejercicios de Stock Diferencias.md>) | Tres casos de stock comparados | Baja | Redundante con el 8 |
| 9 | [Ejercicios resueltos EaE](<9. Ej Resueltos EaE.md>) | 17 ejercicios resueltos | **Alta** | Modelos a imitar: varios servidores, balking, franjas horarias |
| 9.1 | [Transporte (E10)](<9.1. Transporte_E10.md>) | Ejercicio con tiempo comprometido | Baja | Sin aplicación directa |
| 9.2 | [Mantenimiento](<9.2. Mantenimiento_modelos.md>) | Mantenimiento preventivo y correctivo | **Alta** | Análogo de `TFC`/`TRC`/`TPMP(i)` |
| 9.3 | [EaE — Almacenamiento intermedio](<9.3. Metodología Evento a Evento Almacenamiento Intermedio.md>) | TEI/TEF con eventos periódicos | Media | Análisis de Expansión y `TPMP(i)` como eventos periódicos |

## Mapa por parte del TP

| Parte del TP | Documentos |
|---|---|
| Análisis previo y clasificación de variables | 1, 2, 1.2 |
| Motor: TEI, TEF, avance por mínimo, `HV` | 2, 1, 9 |
| Cola única por estación con cargadores variables | 5, 9 (CAC del banco, veterinaria) |
| Arrepentimiento (balking) | 2 (rutina ARR), 9 (centro médico, remisería) |
| Demanda por franja horaria | 9 (Alerta Rojo) |
| Fallas, reparación y mantenimiento preventivo | 9.2 |
| Eventos periódicos (Análisis de Expansión, `TPMP(i)`) | 9.3, 9 (pastelería, expendedor de agua), 9.2 |
| Acumuladores por tramo (`PPS`, `PTO`, costos prorrateados) | 2 (Método 2 de SPS), 8 (ej. 17), 5 |
| `PEC` | 3 |
| Ajuste de FDPs y muestreo | 4, 1 |
| Justificación de la metodología en el informe | 8, con 6 y 7 como contraste |
| Marco teórico y validación (conceptual) | 1.1, 1.2, 1 |

## Resumen por documento

### Introducción

**1. Clase Teórica** — *Relevancia alta.* Diapositivas de la primera clase (Milin y Mammana, 1C2026).
Define simulación (Churchman, Shubik), el esquema realismo vs simplicidad y la simulación como apoyo a la
decisión, `Yi = R(Ui)`. Presenta el ciclo de la simulación, clasifica los modelos (la cátedra trabaja con
estocásticos y dinámicos) y desarrolla el **análisis previo** en tres pasos: metodología de avance del
tiempo (EaE o Δt constante), clasificación de variables (exógenas: Datos y Control; endógenas: Resultado y
Estado) y definición de eventos con la **TEF** y la **TEI** (Evento / EF no condicionado / EF condicionado
/ Condición). Cubre el tratamiento de datos (histograma, ajuste de FDP, función inversa, rechazo, Fitter),
los diagramas de flujo de EaE y Δt, los 7 pasos de resolución y criterios de decisión bajo incertidumbre.
*En el TP:* de acá salen la clasificación de variables de la propuesta, el formato de la tabla de eventos y
la secuencia del motor. Es el más completo de los tres introductorios.

**1.1. Simulación — Teoría** — *Relevancia media.* Texto de J. Schmitt. Método científico de Bacon y la
simulación como sustituto de sus pasos más difíciles; definición de Churchman; modelo como abstracción;
esquema realidad → hipótesis de simplificación → modelo → validación → decisiones. Detalla las cinco etapas
del proceso (formulación, datos, modelo, decisiones sobre el modelo, decisiones sobre la realidad) y
distingue **evaluación** del modelo de **validación** respecto de la realidad. Cierra con el mecanismo de
avance del tiempo. *En el TP:* para el motor no agrega nada a la Clase Teórica; sirve para el marco teórico
del informe, la sección de validación y el diseño del experimento (barrido de `RC`, `TMP`, `PDCE`).

**1.2. Modelos y Simulación** — *Relevancia media.* Sistema (elementos, relaciones, límites endógeno /
exógeno), modelo y sus propiedades (precisión vs exactitud, realismo vs simplicidad), clasificación de
modelos, razones para simular, **escenario** (conjunto de hipótesis) e **imagen** (estado resultante),
nueve fundamentos de la simulación en computadora y clasificación de variables; define evento como cambio
del vector de estado. *En el TP:* cada combinación de variables de control es un escenario y sus métricas
su imagen; el resto es marco conceptual para la introducción.

### Metodología evento a evento

**2. Clase EaE** — *Relevancia alta.* La clase central de la metodología. Reglas de la TEI: una fila por
evento independiente, en EF no condicionado sólo el propio evento, y en la condición sólo variables de
estado, constantes o de control y tiempos de la TEF. Los **8 pasos** del EaE (condiciones iniciales, mínimo
de la TEF, avance, tipo de evento, EF no condicionados, actualización del estado, EF condicionados, fin y
resultados). Caso de colas de un puesto (`TPLL`, `TPS`, `NS`), **`HV`** como "sin evento pendiente",
**vaciamiento** al llegar a `TF`, cálculo de PPS por diferencia de sumatorias o por acumulación por tramo
(`SPS += Δt·NS`), PTO con `ITO`/`STO` y el **arrepentimiento como rutina** de la rama de llegada que no
actualiza el estado. Incluye el software Victoria IV y la prueba de escritorio. *En el TP:* el motor sigue
estas convenciones (TEI de la propuesta, `HV`, acumulación por tramo, arrepentimiento fuera de la TEI). Dos
diferencias a justificar: el TP reemplaza los umbrales fijos de la rutina ARR por balking (`PUNEN`,
`PU ≤ EEU`), y en lugar de vaciar el sistema descarta el mes que corta `TF`.

**3. Clase PEC** — *Relevancia media.* Repasa la Clase EaE y agrega el **Promedio de Espera en Cola**:
`PEC = PPS − PTA = (STS − STLL − STA) / CLL`, con `STA` acumulado al generar cada `TA`. Resuelve un ejercicio
con PPS, PEC, PTO y PARR, y presenta el caso de dos puestos con una fila de salida por servidor (`TPS1`,
`TPS2`). *En el TP:* base de `PEC`; la TEI con una fila por servidor es el antecedente de los eventos
indexados por cargador (`TPC(i)(j)`, `TPFC(i)(j)`). El resto repite la clase anterior.

**9.3. EaE — Almacenamiento intermedio** — *Relevancia media.* Introduce la TEI/TEF con dos casos (banco de
sangre y pastelería) y concluye que el intervalo de un EF no condicionado sale de una **FDP**, de una
**variable de control** o de una **constante**. *En el TP:* respalda el Análisis de Expansión mensual como
evento periódico de intervalo constante y `TPMP(i)` como evento de intervalo dado por una variable de
control (`TMP`).

### Datos y variables aleatorias

**4. Variables Aleatorias** — *Relevancia alta.* Texto de J. Schmitt. Los datos aleatorios se conocen por su
FDP; generación de pseudoaleatorios (cuadrados medios, congruenciales); **transformada inversa**
`x = F⁻¹(τ)` con los casos uniforme y exponencial; **método del rechazo** con su eficiencia y la
función envolvente. Concluye que la simulación vale lo que vale la FDP. *En el TP:* fundamento de
`rvs_truncado` y `SorteosEnBloque` (inversa vía `ppf`) y del criterio de ajuste de las FDPs. El
**truncamiento** al rango observado y las inversas numéricas de `scipy` no están en el documento; el rechazo
no se usa.

### Colas

**5. Clase Colas** — *Relevancia alta.* Colas con N puestos y N colas, y con **N puestos y una cola**
(condición de EF condicionado `NS ≤ N` en la llegada y `NS ≥ N` en la salida, puesto libre marcado con
`TPS(i) = HV`). Cálculo de PPS y de `PTO(i)`, búsqueda del menor `TPS(i)`, vaciamiento y colas con
prioridades. *En el TP:* cada estación es un caso de N puestos y una cola, con `CA(i)` en lugar de `NS` y
`CD(i)` en lugar de `N` (los servidores varían por fallas). La elección de puesto por cola más corta no
aplica, y las prioridades tampoco.

**6. Tiempo Comprometido** — *Relevancia baja.* Metodología alternativa para cuando el tiempo de atención se
conoce al llegar y hay un único evento (llegada): el estado es el instante hasta el que cada puesto está
comprometido (`TC`), con 1, 2 y N puestos y resultados PEC y PTO. *En el TP:* no aplica, porque hay varios
eventos y las fallas pueden cortar una carga ya comprometida. Sirve como contraste en el informe. Ojo: en
este documento `TC` es "tiempo comprometido", no el tiempo de carga del TP.

### Otras metodologías

**7. Clase Δt constante** — *Relevancia baja.* Avance de a un Δt fijo con mirada hacia atrás, tres tipos de
evento, elección del Δt según la unidad de los datos, y modelos de stock con ventas perdidas y acumuladas
(`TP`, `SR`, `FLL`). No usa TEI. *En el TP:* sólo contraste metodológico.

**8. Determinación de la metodología** — *Relevancia alta.* Criterio de la cátedra: la metodología **se
determina, no se elige**, aplicando cuatro pasos en orden (unidad de los datos, unidad de los valores
fijos, objetivos de la simulación, eficiencia). Lo muestra con ejercicios de stock; el ejercicio 17 se
resuelve por EaE con la guarda `FLL = HV` ("no hay pedido en curso") y el costo de almacenamiento
acumulado por tramo al principio de cada rama. *En el TP:* justificación formal de EaE para el informe
(datos como intervalos entre arribos, resultados a nivel evento, eventos espaciados) y antecedente de las
guardas `TPIC(i) = HV` / `TPCE = HV` y del costo prorrateado por tramo.

**8.1. Ejercicios de Stock — Diferencias** — *Relevancia baja.* Cuadro comparativo de tres variantes de un
mismo problema de stock (Δt = 1 día, EaE, y Δt con subrutina EaE) según la unidad de los datos. *En el TP:*
redundante con el 8.

### Ejercicios resueltos

**9. Ejercicios resueltos EaE** — *Relevancia alta.* 17 ejercicios con análisis previo, TEI/TEF y, en varios,
diagrama: servidor web y BD, banco de sangre, droguería, ferrocarril, expendedor de agua, remisería (repetida),
aeropuerto, rosquillas, call center de un banco, estación de servicio, ascensor, e-mail, veterinaria, centro
médico, taller, pastelería y Alerta Rojo. *En el TP*, los que conviene tener a mano:

- **Call center del banco** y **veterinaria**: varios servidores con condición para encadenar la siguiente
  atención (`NSH ≥ N`), análoga a `CA(i) ≥ CD(i)`.
- **Centro médico** y **remisería**: arrepentimiento por largo de cola o por espera, con `CARR` y `PARR`.
- **Alerta Rojo**: tres FDP de arribo según la banda horaria; el único ejemplo de la cátedra con demanda por
  franja.
- **Pastelería** y **expendedor de agua**: eventos periódicos (`TPP = T + N`).
- **Estación de servicio**: costos fijos y variables por evento y ganancia como resultado.

**9.1. Transporte (E10)** — *Relevancia baja.* Camiones repartidos cíclicamente entre una balsa y un túnel;
cada recurso de capacidad 1 se modela con un tiempo comprometido y el recorrido se resuelve en una sola
rutina, sin agendar eventos intermedios. *En el TP:* sin aplicación; es el enfoque opuesto al del motor.

**9.2. Mantenimiento** — *Relevancia alta.* Dos ejercicios. **Dos piezas A y B**: vida útil aleatoria
(`VUA`, `VUB`), mantenimiento preventivo periódico (`TMP`) que cambia las dos piezas y **vuelve a sortear sus
tiempos de falla**, y rotura correctiva que, si el preventivo está cerca, adelanta el recambio de ambas.
**Fórmula 1**: entradas a boxes con dos eventos condicionados entre sí. *En el TP:* análogo directo del
bloque de fallas y preventivo (`TFC`, `TPMP(i)`, recálculo de `TPFC(i)(j)` en el preventivo, costo por
evento). Diferencia: en la cátedra el recambio es instantáneo; el TP agrega `TRC` y el estado fuera de
servicio.

## Lo que la teoría no cubre

Ningún documento trata estos puntos del TP; su respaldo tiene que venir de la bibliografía o quedar como
supuesto explícito en el notebook:

- Validación contra M/M/c (fórmulas analíticas de colas).
- Réplicas, intervalos de confianza y manejo de semillas.
- Crecimiento de la demanda en el largo plazo (Gompertz) y factor variable sobre el `IA`.
- Expansión dinámica de la capacidad y condiciones económicas de inversión.
- Truncamiento de la FDP al rango observado.
- Fallas con tiempo de reparación (el 9.2 sólo tiene recambio instantáneo).

## Observaciones sobre los archivos

- Los títulos internos del 7 y del 8 conservan la numeración original de la cátedra ("5- Clase…",
  "6- Clase…"), distinta del nombre del archivo.
- En el 9, el ejercicio de la remisería aparece dos veces.
- En el 9.2, el costo del mantenimiento preventivo es $5000 en el enunciado y 500 en los diagramas.
- En el 3, la fórmula de `PARR` del ejercicio resuelto está marcada como ilegible en la diapositiva.
