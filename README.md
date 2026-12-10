# PostGIS Spatial SQL: New York City

**Student:** Maiya Block Ngaybe
**Course:** GIST 604B – Open Source GIS
**Module:** Module 4 – PostGIS Database Orchestration
**University of Arizona**

## Project Description
This project runs a PostGIS spatial database in a Docker container and uses SQL to analyze New York City census blocks, neighborhoods, streets and subway stations. I wrote 20 queries that move from basic attribute queries to geometry measurements, spatial relationships, and spatial joins, and checked each result against the expected output.

## Tools and Technologies
- PostgreSQL 15 and PostGIS 3.3
- SQL (aggregation, subqueries, joins)
- Docker Compose
- psql and the VS Code PostgreSQL extension

## What I Did
- Started a PostGIS database with Docker Compose and loaded NYC shapefiles with `shp2pgsql`
- Wrote attribute queries for population totals, percentages and averages by borough
- Measured areas and lengths with `ST_Area`, `ST_Length` and `ST_Union`, and exported geometry as GeoJSON
- Answered spatial relationship questions with `ST_Intersects` and `ST_DWithin`
- Built spatial joins with GIST indexes to find subway stations by neighborhood and population density

## How to View / Run
1. Open the repository in GitHub Codespaces and start the database: `docker compose up -d`
2. Load the NYC data as described in the course instructions.
3. Run any query file, for example: `psql -h localhost -U postgres -d nyc -P pager=off -f sql/04_spatial_joins.sql`

## Repository Structure
- `sql/01_basic_sql_queries.sql` – attribute queries
- `sql/02_geometry_queries.sql` – geometry measurements
- `sql/03_spatial_relationships.sql` – spatial relationship queries
- `sql/04_spatial_joins.sql` – spatial joins and indexes
- `demos/` – instructor demo SQL scripts from the lectures
- `docker-compose.yml` – PostGIS container definition
- `.devcontainer/` – Codespaces configuration
- 
