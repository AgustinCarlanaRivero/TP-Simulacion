# Ejecución local del notebook

Esta carpeta tiene dos versiones del mismo notebook:

| Archivo | Entorno |
|---|---|
| `TP Final Simulación (Colab).ipynb` | Google Colab (lee los datos desde Google Drive) |
| `TP Final Simulación (local).ipynb` | Ejecución local, con el entorno que definen `pyproject.toml` y `uv.lock` |

Las dos tienen las mismas celdas y difieren sólo en las de entorno: el montaje de Drive (sólo en la de
Colab), las rutas de los datos y la forma de paralelizar (`ProcessPoolExecutor` en Colab, `joblib` en
la local). Las dos están guardadas con las salidas de la última ejecución completa,
así que los resultados se pueden leer sin volver a ejecutar nada.

## Estructura esperada

El notebook local lee los datos con rutas relativas (`../Datos/`), así que la carpeta `Datos/` tiene
que estar al lado de `Código/`:

```text
.
├── Código/
│   ├── TP Final Simulación (local).ipynb
│   ├── TP Final Simulación (Colab).ipynb
│   ├── pyproject.toml
│   └── uv.lock
└── Datos/
    ├── Dataset California.csv
    ├── Dataset Escocia.xlsx
    ├── Distribución Patentamientos CABA.xlsx
    ├── EV data by country 2026.xlsx
    ├── Parque Automotor CABA.xlsx
    └── Total Patentamientos CABA.xlsx
```

## Requisitos

- **[uv](https://docs.astral.sh/uv/)**, el gestor de entornos de Python con el que se fijaron las
  dependencias. Se instala con el instalador oficial (ver la documentación de uv) o con pip:

  ```bash
  pip install uv
  ```

  Si se instala con `pip install --user`, en Windows el ejecutable puede quedar fuera del PATH; en ese
  caso, cada comando `uv ...` de abajo se escribe `python -m uv ...`.
- **Python 3.13**. No hace falta instalarlo aparte: si no está, `uv` lo descarga para el entorno.

## Instalación

Desde la carpeta `Código/`:

```bash
uv sync
```

Crea `Código/.venv` con las versiones exactas de `uv.lock`: `numpy`, `pandas`, `matplotlib`, `scipy`,
`fitter`, `openpyxl`, `jinja2` e `ipykernel`.

## Ejecución

El kernel tiene que arrancar en la carpeta `Código/`, para que las rutas `../Datos/` resuelvan bien.

**Con VS Code** (extensiones *Python* y *Jupyter*): abrir `TP Final Simulación (local).ipynb`, elegir como
kernel el intérprete de `Código/.venv` (*Select Kernel → Python Environments*) y ejecutar con
*Run All*. VS Code arranca el kernel en la carpeta del notebook.

**Con Jupyter Lab**, desde `Código/`:

```bash
uv run --with jupyter jupyter lab
```

`--with jupyter` agrega Jupyter sólo para esa ejecución, sin modificar el entorno del proyecto. El
notebook se abre desde el navegador y se ejecuta con *Run → Run All Cells*.

## Tiempo de ejecución

La ejecución completa tardó unas **2 h 7 min** en una máquina con 12 procesadores lógicos. Casi todo
ese tiempo es la sección 11 (81 corridas de 10 años simulados, unos 17 min de CPU cada una), que se
reparte entre tantos procesos como núcleos haya (`os.cpu_count()`): con menos núcleos, el tiempo crece
en proporción. Las secciones 1 a 10 (ajuste de FDPs y motor) tardaban unos 11 min.

Al cerrar el kernel en Windows pueden aparecer uno o varios `KeyError` con rutas
`...\Temp\joblib_memmapping_folder_...`. Los produce `joblib` al borrar sus carpetas temporales; no
salen de ninguna celda ni afectan los resultados.
