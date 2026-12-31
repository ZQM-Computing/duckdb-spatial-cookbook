# duckdb-spatial-cookbook — DuckDB Spatial Cookbook for Analytical Geospatial SQL

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![GitHub](https://img.shields.io/github/stars/ZQM-Computing/duckdb-spatial-cookbook?style=social)

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

[![Validate examples](https://github.com/ZQM-Computing/duckdb-spatial-cookbook/actions/workflows/validate.yml/badge.svg)](https://github.com/ZQM-Computing/duckdb-spatial-cookbook/actions/workflows/validate.yml)

## Purpose and scope

A practical **DuckDB Spatial cookbook for analytical geospatial SQL** using GeoJSON, GeoParquet, and CSV without a separate database server. Examples cover spatial joins, nearest-neighbor queries, CRS and EPSG axis-order handling, GeoParquet export, and H3 aggregation on synthetic data. It is suited to GIS analysts and data engineers who need reproducible local analysis; validate memory, file-size, and extension-version assumptions against your workload.

This is the analytical companion to [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook): the same synthetic dataset and the same questions, answered with the embedded engine instead of the server database. Explore in DuckDB, persist and serve from PostGIS — the [pattern guide](docs/pattern-guide.md) maps when each engine earns its place.

### Who this is for

Data engineers and GIS analysts who keep spinning up a server database for what is really a file-and-notebook problem — or who are evaluating DuckDB Spatial and GeoParquet for a data-lake workflow and want patterns that run, not slides. If you already think in PostGIS, the parallel structure (same data, same questions) makes the mental translation explicit: no GiST index to design, axis order handled differently, KNN as a window function instead of an operator.

### Design principles

1. **No server, no fixtures service.** Everything runs from files in the repo with one pip install — including in CI.
2. **Verified numbers.** `tests/checks.sql` pins expected spatial results and quality invariants, so an engine upgrade that changes behavior or introduces bad geometry fails loudly.
3. **Traps documented, not hidden.** The axis-order and degree-distance pitfalls are demonstrated with the wrong answer shown and labeled — the fastest way to learn to recognize them.
4. **Formats are the interface.** Pattern outputs are GeoParquet files that open in QGIS, GeoPandas, and PostGIS pipelines unchanged.

## Status

**Status:** Active, public.

**What this repository is:** DuckDB Spatial patterns — reading GeoJSON, GeoParquet, and CSV in place, spatial joins, nearest-neighbor (KNN) queries, coordinate-system handling, GeoParquet export and partitioning, and H3 hexagon aggregation, all with no database server.

**What it contributes:** Part of the ZQM Computing public geospatial portfolio. This repository provides runnable DuckDB Spatial examples and supporting documentation; suitability for a specific workflow depends on the user's data, runtime, and validation requirements. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository contains runnable DuckDB Spatial patterns with expected-value checks. CI results apply to the tested commit and environment; they do not establish production deployment or end-to-end integration. This repository is standalone — no other repository or deployment depends on it.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Python 3.12.
- DuckDB 1.5.6, pinned in [requirements.txt](requirements.txt).
- The runner regression tests additionally require pytest. The optional interactive CLI path requires the DuckDB CLI installed separately.

## Quickstart

```bash
git clone https://github.com/ZQM-Computing/duckdb-spatial-cookbook.git
cd duckdb-spatial-cookbook
python -m pip install -r requirements.txt
python scripts/run_examples.py
```

Requires Python 3.12. The pinned runtime dependency is DuckDB 1.5.6 (see `requirements.txt`). The runner executes every pattern against a fresh in-memory database and finishes with the checks in `tests/checks.sql` (row counts, join results, distances, transform accuracy, GeoParquet round-trip, H3 cell counts). CI also runs the bounded-result-rendering unit tests on the repository's self-hosted Linux runner.

To run the runner regression tests locally, install pytest and execute:

```bash
python -m pip install pytest
python -m pytest -q tests/test_runner.py
```

You can also explore interactively: install the [DuckDB CLI](https://duckdb.org/docs/installation/), open a database, and paste any pattern after running `sql/00_setup.sql`.

## Examples / Patterns

### Usage

Run the patterns in order, or jump straight to the one you need — each is
a standalone DuckDB example that keeps all data synthetic. Start with the
[Quick start](#quickstart), then work through [The patterns](#the-patterns)
and run the examples with `python scripts/run_examples.py`.

**Runner scope:** The convenience runner splits the repository's controlled SQL
files on semicolon-newline boundaries; it is not a general-purpose SQL parser.
Use the DuckDB CLI or Python API directly for arbitrary SQL scripts with more
complex quoting, procedural blocks, or embedded semicolons.

### The patterns

| #   | Pattern                 | What it teaches                                                                                            |
| --- | ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| 01  | Reading geospatial data | `ST_Read` on GeoJSON, CSV coordinates → geometry, typed GeoParquet reads                                   |
| 02  | Spatial joins           | Points-in-polygons with `ST_Within`, orphan detection, per-area land-use summaries                         |
| 03  | Coordinate systems      | The EPSG:4326 axis-order trap and the `OGC:CRS84` fix; sphere vs. planar distances; State Plane transforms |
| 04  | Nearest neighbor        | KNN-style nearest-neighbor ranking with a `row_number()` CTE over `ST_Distance_Sphere`                     |
| 05  | GeoParquet workflows    | `COPY TO` GeoParquet export, hive-style partitioned writes, partition pruning on read                      |
| 06  | H3 aggregation          | Hexagon binning with the `h3` community extension, boundary WKT for mapping the result anywhere            |
| 07  | Geometry quality gates  | Detect null/duplicate identifiers, null/empty geometries, and invalid geometry before joins or export      |
| 08  | Unknown versus zero     | Coverage-aware parcel counts keep unknown as `NULL`, separate from observed zero                           |

### Missing geospatial data is not zero

[How to distinguish missing coverage from zero recorded observations](docs/unknown-vs-zero-parcel-screening.md) is an executable synthetic parcel-screening recipe with golden SQL checks. It demonstrates why **unknown** must remain `NULL` rather than be silently converted into a zero-count or a claim of environmental safety. Run it with the existing `python scripts/run_examples.py` command; no new cloud service or input data is required.

### Repository layout

```text
.
├── sql/00_setup.sql     # extensions + sample tables from data/
├── patterns/            # the eight patterns, in reading order
├── data/                # synthetic GeoJSON (3 areas, 9 sites, 4 parcels)
├── scripts/             # run_examples.py — full suite + checks
├── tests/checks.sql     # expected-value checks
├── docs/pattern-guide.md# DuckDB vs. PostGIS: when each earns its place
└── .github/workflows/   # CI: pip install + run the suite
```

## Validation

For setup instructions, reproducible examples, data provenance, CRS/SRID assumptions, security guidance, and dependency labels, follow the [ZQM geospatial repository documentation standard](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/repository-documentation-standard.md).

The configured CI workflow is the source of truth for automated checks. A passing workflow establishes only that its checks passed for that commit; it does not certify production deployment or prove that every dependency and operating environment was covered.

## Coordinate reference systems and spatial semantics

The patterns document CRS transformations and the EPSG axis-order trap. Check each dataset's declared CRS and coordinate order before distance, area, or overlay operations; do not assume longitude/latitude coordinates are projected metres. Transform explicitly when a measurement workflow requires a projected CRS. See the coordinate-system pattern and [pattern guide](docs/pattern-guide.md).

## Data provenance and licensing

The bundled examples use synthetic fixtures; no fixture represents observed property, infrastructure, or people. The related PostGIS cookbook uses the companion synthetic dataset and questions, but the two repositories remain independently runnable. Repository code is MIT-licensed; DuckDB, extensions, and any user-supplied datasets retain their own licenses and terms.

All data is synthetic. Coordinates fall around Volusia County, Florida for realism; nothing here represents real property, infrastructure, or people.

## Performance and operational limits

The result-fetch memory benchmark documents specific measurements and comparison methods, not a universal performance guarantee. Query plans, memory use, file sizes, extension versions, geometry complexity, and data volume vary by workload. The CI runner exercises bounded examples and tests; it does not certify production-scale performance or a production deployment.

### Result-fetch memory benchmark

The example runner deliberately renders at most `DISPLAY_ROW_LIMIT` rows plus one sentinel row; it does not materialize an entire analytical result just to print a preview. To quantify the memory trade-off on your own machine, run the opt-in subprocess benchmark:

```bash
python scripts/benchmark_result_memory.py --rows 2000000
```

It compares `fetchall()` with the runner's bounded `fetchmany(DISPLAY_ROW_LIMIT + 1)` behavior. Each strategy runs in a fresh process; the report includes rows fetched, elapsed fetch time, and process peak RSS. Peak RSS includes Python and DuckDB baseline memory, so compare the two runs on the same machine and interpret the difference rather than treating it as query-engine-only allocation. The default is two million integer rows; increase `--rows` gradually and monitor available RAM.

This diagnostic uses Python's standard-library `resource` module and currently supports Linux and macOS, not Windows. It is intentionally excluded from routine CI because peak memory and timing are machine-dependent and large full-fetch runs can consume substantial RAM. The benchmark measures result materialization after query execution, not query execution memory or end-to-end spatial workload performance.

## Security

Treat input files and database contents as untrusted. Review SQL and file paths before running examples, keep private datasets and credentials out of the repository, and do not expose local analytical files through an unreviewed service. Report vulnerabilities through [SECURITY.md](SECURITY.md), not a public issue.

## Relationships

- **Companion analytical/database patterns:** [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) covers server-side spatial SQL; the DuckDB patterns are independently runnable and do not require PostGIS.
- **Documentation index:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the pattern repositories; links do not imply runtime dependencies.

### Companion repositories

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — related server-side PostGIS examples for indexing, tiling with `ST_AsMVT`, and partitioning.
- [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) — serving spatial data over REST (OGC API – Features, FastAPI + PostGIS).
- [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) — the desktop side: QGIS expressions, PyQGIS, styles, QField.

### More from this series

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [pgrouting-cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) — pgRouting network analysis on PostGIS: shortest path, driving distance, isochrones, turn restrictions, traffic-aware routing
- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoPandas/Shapely patterns for Python geospatial workflows: spatial joins, CRS handling, overlays, interpolation, performance
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR command-line patterns: conversion, reprojection, clipping, mosaicking — runnable examples
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC patterns for geospatial data discovery: catalogs, item validation, search API, bulk operations, cloud deployment
- [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) — MapLibre GL JS patterns for frontend vector tile rendering: custom layers, 3D terrain, performance tuning, interactive maps
- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF patterns: creation, validation, TiTiler serving, xarray integration, performance benchmarking
- [geoparquet-cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook) — GeoParquet patterns for columnar geospatial analytics: partitioning, predicate pushdown, DuckDB/Spark integration
- [h3-cookbook](https://github.com/ZQM-Computing/h3-cookbook) — H3 hexagonal grid patterns: indexing, aggregation, visualization, grid comparisons, performance benchmarks
- [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) — QGIS expressions, PyQGIS snippets, Processing scripts, styles, and QField field-collection guides
- [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) — OGC API – Features reference implementation with FastAPI and PostGIS backends
- [ollama-fleet-cookbook](https://github.com/ZQM-Computing/ollama-fleet-cookbook) — Ollama fleet operations: model management, health checks, load-spreading, VRAM budgeting, dependency-light RAG
- [proxmox-ceph-operations](https://github.com/ZQM-Computing/proxmox-ceph-operations) — Proxmox VE + Ceph operations runbooks: health checks, backup discipline, OSD replacement, upgrade checklists
- [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) — Umbrella index for all ZQM geospatial cookbook repos

## Maintenance

Maintained by ZQM Computing. The pinned DuckDB dependency and configured CI workflow define the tested example environment. Check current workflow results for the exact commit; a Markdown-only change may not trigger the configured CI because documentation and image paths are ignored.

### Maintainer

Maintained by [ZQM Computing](https://github.com/ZQM-Computing). Distilled from production geospatial data-engineering and analysis work by Alex Zelenski, GISP.

## Contributing

Issues and pull requests are welcome. Contributions should keep the suite green via `python scripts/run_examples.py`, state the DuckDB version they were verified on, and keep all data synthetic. See [`CONTRIBUTING.md`](https://github.com/ZQM-Computing/duckdb-spatial-cookbook/blob/main/CONTRIBUTING.md).

## License

MIT — see [`LICENSE`](https://github.com/ZQM-Computing/duckdb-spatial-cookbook/blob/main/LICENSE).

*Part of [ZQM Computing](https://github.com/ZQM-Computing) — geospatial engineering, scientific computing, and infrastructure patterns; the geospatial arm of [ZQM Labs](https://zqmlabs.com), makers of Z's Quests & Mischief location games.*


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
