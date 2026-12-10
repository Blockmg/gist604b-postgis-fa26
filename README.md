# Python GIS & Containerization

**Student:** Maiya Block Ngaybe
**Course:** GIST 604B – Open Source GIS
**Module:** Module 3 – Python GIS & Containerization
**University of Arizona**

## Project Description
This project builds reusable, tested Python functions for geospatial data processing inside a containerized development environment (GitHub Codespaces). It covers tabular analysis with pandas, vector analysis with GeoPandas (reading files, CRS transformation, geometry operations, spatial relationships, spatial joins and overlays), and a raster remote-sensing workflow with Rasterio.

## Tools and Technologies
- Python, pandas, GeoPandas, Shapely, Rasterio, matplotlib
- pytest and uv for testing and environment management
- GitHub Codespaces (Docker dev container)
- Jupyter notebooks

## What I Did
- Implemented pandas functions for loading, filtering and summarizing tabular data
- Implemented seven GeoPandas functions for reading data, exploring properties, transforming CRS, geometry operations, spatial relationships, spatial joins, and overlays with visualization
- Developed and tested each function in notebooks, then moved it into `src/`
- Ran the pytest test suites to verify each function
- Completed a Rasterio remote-sensing workflow notebook

## How to View / Run
1. Open the repository in GitHub Codespaces (Code → Codespaces → Create codespace on main). The dev container installs all dependencies.
2. Run the tests: `uv run pytest tests/ -v`
3. Open the notebooks in `notebooks/` and select the project's Python kernel to explore the workflows.

## Repository Structure
- `src/` – implemented functions (`pandas_basics.py`, `geopandas_basics.py`) and a data download helper
- `notebooks/` – exploration notebooks in `pandas/`, `geopandas/` and `rasterio/` folders
- `tests/` – pytest test suites for the pandas and GeoPandas functions
- `data/` – sample datasets (cities, ecoregions, protected areas, weather and temperature data)
- `pyproject.toml`, `uv.lock` – Python environment definition
