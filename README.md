# Práctica 2 – Cubo de datos Pokémon

Práctica de la asignatura **Minería de datos** que construye un **cubo de datos** (estructura tipo OLAP) a partir de estadísticas de Pokémon por generación. Incluye ETL, variables derivadas y exportación a un único CSV listo para análisis.

## Requisitos y ejecución

### Con Docker

Se usa [docker-compose.yml](docker-compose.yml) para levantar Jupyter Lab con PySpark en el puerto **8888**, montando el proyecto en `/home/jovyan/work` dentro del contenedor.

```bash
docker-compose up
```

Abre en el navegador la URL que muestre el log (token incluido) y navega a `work/notebooks/01_Cubo_Pokemon.ipynb`.

### Sin Docker

- **Requisitos**: Python 3 con `pandas` y `numpy`.
- Ejecutar todas las celdas de [notebooks/01_Cubo_Pokemon.ipynb](notebooks/01_Cubo_Pokemon.ipynb).

El notebook busca el directorio de datos en este orden: `../pokemon_data`, `pokemon_data` o `work/pokemon_data`, así que funciona tanto desde la raíz del repo como desde dentro de `notebooks/` o desde el directorio de trabajo de Jupyter en Docker.

## Estructura del proyecto

```
Practica2/
├── README.md
├── docker-compose.yml
├── notebooks/
│   └── 01_Cubo_Pokemon.ipynb
└── pokemon_data/
    ├── gen01.csv … gen09.csv
    └── cubo_pokemon.csv
```

## Descripción de archivos

| Archivo | Descripción |
|---------|-------------|
| **docker-compose.yml** | Define el servicio Jupyter con la imagen `quay.io/jupyter/pyspark-notebook`, puerto 8888 y montaje del proyecto en `/home/jovyan/work`. |
| **notebooks/01_Cubo_Pokemon.ipynb** | Pipeline completo: carga de gen01–gen09, ETL (renombrado, nulos, tipos), creación de variables derivadas (total_tier, es_dual_type, type_combo, URLs de sprites), selección de columnas del cubo, validación y guardado en `cubo_pokemon.csv`. |
| **pokemon_data/gen01.csv … gen09.csv** | CSV fuente por generación (1 a 9). Columnas: ID, Name, Form, Type1, Type2, Total, HP, Attack, Defense, Sp. Atk, Sp. Def, Speed, Generation. Codificación UTF-8. |
| **pokemon_data/cubo_pokemon.csv** | Salida del notebook: una fila por Pokémon con 18 columnas (identificadores, dimensiones y medidas del cubo). Se genera al ejecutar la celda de guardado del notebook. |

## Flujo de datos

1. **Entrada**: Los nueve CSV en `pokemon_data/` se leen y concatenan en un único DataFrame.
2. **ETL**: Renombrado de columnas a minúsculas/snake_case, relleno de nulos (type2 → "None", form → "Base"), validación de tipos numéricos y de Generation.
3. **Variables derivadas**: `total_tier` (S/A/B/C/D según Total), `es_dual_type` (True si type2 ≠ "None"), `type_combo` (type1 + type2), `url_sprite` y `url_artwork` (URLs de PokeAPI).
4. **Salida**: Selección de las 18 columnas del cubo y exportación a `pokemon_data/cubo_pokemon.csv`.

```mermaid
flowchart LR
  subgraph fuentes [Fuentes]
    G1[gen01.csv]
    G2[gen02.csv]
    G9[gen09.csv]
  end
  subgraph etl [ETL]
    Concat[Concatenar]
    Transform[Renombrar y limpiar]
    Derivadas[Variables derivadas]
  end
  subgraph salida [Salida]
    Cubo[cubo_pokemon.csv]
  end
  G1 --> Concat
  G2 --> Concat
  G9 --> Concat
  Concat --> Transform
  Transform --> Derivadas
  Derivadas --> Cubo
```

## Esquema del cubo (columnas finales)

- **Identificadores**: ID, name, form, generation.
- **Dimensiones categóricas**: type1, type2, type_combo, es_dual_type, total_tier.
- **Medidas numéricas**: total, hp, attack, defense, sp_atk, sp_def, speed.
- **Referencias**: url_sprite, url_artwork.
