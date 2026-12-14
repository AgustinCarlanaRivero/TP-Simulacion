# TP Final — Simulación (UTN)

Estudio de la eficiencia técnica, operativa y financiera en la infraestructura de una estación de
carga de vehículos eléctricos a través de la simulación de eventos discretos en CABA.

Equipo: Carlana Rivero, Loglen, Millán, Ojeda Cabrera.

El entregable son notebooks de **Google Colab**, que es el entorno de referencia. El repositorio
guarda esos notebooks, su versión local (la misma, ejecutable desde VS Code con el entorno de `uv`),
la propuesta, la documentación del modelo y la base del TP 4.

## Mapa del repositorio

| Archivo | Qué es |
|---|---|
| [Propuesta_TP-FINAL_original.md](Propuesta_TP-FINAL_original.md) | Propuesta original, tal como se entregó a la cátedra. No se modifica |
| [Propuesta_TP-FINAL.md](Propuesta_TP-FINAL.md) | Propuesta evolucionada: la original con los cambios y decisiones del desarrollo. **Fuente de verdad del modelo implementado**: variables, eventos y condiciones |
| [CLAUDE.md](CLAUDE.md) | Modelo a simular, nomenclatura y convenciones del notebook |
| [herramientas.md](herramientas.md) | Método de trabajo: qué herramienta se adopta, cuál se descarta y por qué |
| [Código/](C%C3%B3digo/) | Los dos notebooks del TP Final y las dependencias de la versión local (detalle en las filas siguientes) |
| [Código/TP Final Simulación (Colab).ipynb](C%C3%B3digo/TP%20Final%20Simulaci%C3%B3n%20%28Colab%29.ipynb) | **Entregable**: el notebook del TP Final, para ejecutar en Colab |
| [Código/TP Final Simulación (local).ipynb](C%C3%B3digo/TP%20Final%20Simulaci%C3%B3n%20%28local%29.ipynb) | El mismo notebook para ejecutar desde VS Code con el `.venv`; difiere sólo en las celdas de entorno (ver *Versión local del notebook* en [CLAUDE.md](CLAUDE.md)) |
| [Código/pyproject.toml](C%C3%B3digo/pyproject.toml) / [Código/uv.lock](C%C3%B3digo/uv.lock) | Dependencias de la versión local; `uv sync` en `Código/` crea `Código/.venv` |
| [Código/README.md](C%C3%B3digo/README.md) | Cómo instalar y ejecutar la versión local, sin depender del resto del repositorio |
| [TP 4 Simu.ipynb](TP%204%20Simu.ipynb) | Base de código: ajuste de FDPs + motor evento a evento simple |
| [analisis_sensibilidad.ipynb](analisis_sensibilidad.ipynb) | Análisis de sensibilidad sobre `Datos/resultados_sensibilidad.json`; se ejecuta con el kernel de `Código/.venv` y lee los datos desde la raíz |
| [Datos/](Datos/) | Copia local de los datasets de Drive que leen los notebooks (detalle en [Datos](#datos)) |
| [Metodologia_Evento-a-Evento.md](Metodologia_Evento-a-Evento.md) | Diagrama de flujo de la metodología evento a evento de la cátedra: el orden de cada iteración del motor |
| [Teoría/](Teor%C3%ADa/README.md) | Apuntes de la cátedra en markdown, con un índice que resume cada uno y su relevancia para el TP |
| [Bibliografia/](Bibliografia/) | Copias locales de los papers y el informe que cita el TP, con su índice |

## Instalación

Para leer la propuesta o la documentación no se instala nada. Para trabajar sobre los notebooks de
Colab hacen falta `uv` y Claude Code.

### Requisitos

- **Python 3.11+** en el PATH (`python --version`), para correr `uv` y el MCP de Colab. La versión
  local del notebook usa **Python 3.13** (`requires-python` de [pyproject.toml](C%C3%B3digo/pyproject.toml)):
  si no está instalado, `uv sync` (desde `Código/`) lo descarga para el `.venv`.
- **[Claude Code](https://claude.com/claude-code)**.
- **`uv`**, instalado **con pip**:

  ```bash
  pip install uv
  ```

  Tiene que ser el paquete de PyPI, no el instalador standalone de Astral: el `.mcp.json` invoca
  `python -m uv`, que necesita el paquete importable. En Windows, `pip install --user` deja el
  ejecutable `uv.exe` fuera del PATH, y esta forma de invocarlo justamente evita ese problema.

### Puesta en marcha

```bash
git clone https://github.com/AgustinCarlanaRivero/TP-Simulacion.git
cd TP-Simulacion
pip install uv
claude
```

Al iniciar, Claude Code pide aprobar el MCP server del proyecto (`colab-mcp`, oficial de Google,
declarado en [.mcp.json](.mcp.json)). Hay que aceptarlo: es el que edita y ejecuta los notebooks en
Colab. Se verifica con `/mcp`.

El server expone al principio una sola herramienta, `open_colab_browser_connection`; recién al abrir
esa conexión aparecen las de edición del notebook. Conviene abrirla solo en las sesiones que
efectivamente tocan el notebook (ver [herramientas.md](herramientas.md)).

### Notebooks con salidas (sin `nbstripout`)

Los notebooks se commitean **con las salidas** de la última ejecución completa de la versión local
(ver *Versión local del notebook* en [CLAUDE.md](CLAUDE.md)), así que no se usa `nbstripout`: borraría
justamente esas salidas. Quien lo haya instalado en su clon con la versión anterior de este README lo
desengancha con:

```bash
python -m nbstripout --uninstall
```

## Datos

El dataset del TP 4 (`EVChargingStationUsage.csv`) vive en Drive, en
`/content/drive/MyDrive/Colab Notebooks/TP 4 Simu/Datos/`, y se monta desde el notebook con
`drive.mount('/content/drive')`. No está versionado en este repositorio.

Los datos del TP Final están en [Datos/](Datos/). Es una copia local de la carpeta de Drive
`/content/drive/MyDrive/Colab Notebooks/TP Final Simulación/Datos/`, que es de donde los lee la versión de
Colab del notebook. Un archivo nuevo se agrega en los dos lugares.

| Archivo | Contenido | Uso |
|---|---|---|
| `Dataset California.csv` | Sesiones de la red pública de carga de Palo Alto (California, EE. UU.), 2011–2020 | FDPs de `TC` y de las seis `IA` (secciones 3 a 5) |
| `Dataset Escocia.xlsx` | Reportes de fallas de cargadores de la red pública de Escocia, 2021–2022 | FDPs de `TFC` y `TRC` (sección 6) |
| `Total Patentamientos CABA.xlsx` | Patentamientos trimestrales de automotores por tipo en CABA (IDECBA, cuadro AC_AU_AX03, sobre datos de ACARA) | Stock de enchufables de CABA (sección 2) |
| `Distribución Patentamientos CABA.xlsx` | Distribución trimestral de esos patentamientos por tipo de motor (IDECBA, cuadro AC_AU_AX08) | Stock de enchufables de CABA (sección 2) |
| `EV data by country 2026.xlsx` | Stock, ventas y cuota de autos eléctricos por país (IEA, *Global EV Outlook 2026*) | Techo de la cuota de enchufables en las ventas de los mercados maduros (sección 2.3) |
| `Parque Automotor CABA.xlsx` | Parque automotor mensual de CABA y del país, de 2010 a octubre de 2026 (IDECBA, cuadro TPTE_PA, sobre datos de la DNRPA). Incluye todos los automotores, no sólo automóviles; los datos desde mayo de 2026 son provisorios | Techo del parque (sección 2.3) |
