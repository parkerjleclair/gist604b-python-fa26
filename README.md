# Python for GIS: Tabular, Vector, and Raster Data Processing

**Student:** Parker LeClair  
**Course:** GIST 604B – Open Source GIS  
**Module:** 3 – Python for GIS  
**University of Arizona**

## Project Description

This repository contains Python-based GIS exercises focused on working with tabular, vector, and raster datasets. The project uses pandas, GeoPandas, and Rasterio to explore geospatial data processing, with Jupyter notebooks for experimentation, reusable Python scripts for implementation, and automated tests for selected functionality.

The repository also includes a development environment configuration to support consistent execution and reproducibility.

## Tools and Technologies

- **Python** – Programming language for data processing and analysis
- **pandas** – Tabular data manipulation and analysis
- **GeoPandas** – Vector geospatial data processing
- **Rasterio** – Raster data processing
- **Jupyter Notebook** – Interactive exploration and documentation
- **pytest** – Automated testing
- **Docker / Dev Containers** – Configured development environment
- **uv** – Python dependency and environment management
- **Git and GitHub** – Version control and project documentation

## What I Did

- Organized Python GIS workflows into separate exercises for pandas, GeoPandas, and Rasterio.
- Worked with CSV and GeoJSON datasets to explore tabular and geospatial data processing.
- Developed Python scripts for pandas and GeoPandas operations, alongside exploratory notebooks.
- Organized raster-processing exercises within Jupyter notebooks.
- Included automated tests for selected pandas and GeoPandas functionality and configured a reproducible development environment.

## How to View / Run

### Explore the Notebooks

The `notebooks/` directory contains the exploratory work, organized by Python library:

- `notebooks/pandas/` – Tabular data processing
- `notebooks/geopandas/` – Vector GIS processing
- `notebooks/rasterio/` – Raster data processing

These notebooks can be viewed directly on GitHub or opened in a Jupyter-compatible Python environment.

### Run the Python Scripts

Clone the repository:

```bash
git clone https://github.com/parkerjleclair/gist604b-python-fa26.git
cd gist604b-python-fa26
```

The reusable implementations are located in `src/`:

- `pandas_basics.py`
- `geopandas_basics.py`
- `download_real_data.py`

The repository includes a `pyproject.toml` file for project configuration and a `uv.lock` file for dependency management.

After setting up the Python environment and installing the project's dependencies, the scripts can be examined and executed as appropriate for their individual workflows.

### Automated Tests

The `tests/` directory contains tests covering selected pandas and GeoPandas functionality.

With the project's development dependencies installed, the test suite can be run using:

```bash
python -m pytest
```

A development container configuration is also provided in `.devcontainer/` for use with compatible development environments.

**Note:** The Rasterio exercises are implemented in notebooks rather than standalone scripts.

## Repository Structure

```text
.
├── README.md
├── .devcontainer/
│   ├── devcontainer.json
│   └── Dockerfile
├── data/
│   ├── neighborhood_samples.geojson
│   ├── temperature_readings.csv
│   └── weather_stations.csv
├── notebooks/
│   ├── pandas/
│   ├── geopandas/
│   └── rasterio/
├── src/
│   ├── pandas_basics.py
│   ├── geopandas_basics.py
│   └── download_real_data.py
├── tests/
│   ├── test_pandas_basics.py
│   └── test_geopandas_basics.py
├── pyproject.toml
└── uv.lock
```

### Directory Descriptions

- **`.devcontainer/`** – Development container configuration and Dockerfile.
- **`data/`** – Sample CSV and GeoJSON datasets used in the exercises.
- **`notebooks/`** – Interactive pandas, GeoPandas, and Rasterio exercises.
- **`src/`** – Python scripts containing reusable implementations.
- **`tests/`** – Automated tests for selected pandas and GeoPandas functionality.
- **`pyproject.toml`** – Python project and dependency configuration.
- **`uv.lock`** – Dependency lockfile for reproducible environments.

## Skills Demonstrated

- Processing tabular data with pandas
- Working with vector spatial datasets using GeoPandas
- Exploring raster datasets with Rasterio
- Reading and organizing CSV and GeoJSON data
- Developing reusable Python scripts
- Using Jupyter notebooks for interactive geospatial analysis
- Structuring Python projects with separate source code, data, notebooks, and tests
- Applying version control and reproducible development practices

## Project Notes

The notebooks are intended for exploration and learning, while the reusable pandas and GeoPandas implementations are maintained in the `src/` directory.

Automated tests cover selected pandas and GeoPandas functionality. Rasterio exercises are completed entirely within the notebooks.
