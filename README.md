<img src="docs/screenshots/readme/logo.svg" width="72" alt="OceanMap logo" />

# OceanMap

[![MIT License](https://img.shields.io/badge/License-MIT-64748B)](LICENSE)

A planned platform for exploring ocean currents, temperature and the seabed along the Norwegian coast in 3D, using real ocean data and an AI that answers with sources.

**[Project plan](docs/PLAN.md)** | **[Architecture](docs/ARCHITECTURE.md)** | **[Data sources](docs/DATA-SOURCES.md)** | **[Wiki](https://github.com/Khhashi/OceanMap/wiki)**

> [!WARNING]
> **Planning stage:** The app is not built yet. OceanMap is not a navigation system or a validated decision tool for safety-critical operations.

## Why I want to build OceanMap

Norway publishes detailed ocean models such as NorKyst, but the data comes as large NetCDF files that only specialists can read. Aquaculture, one of Norway's biggest industries, depends on currents and temperature every day. I want to make this data easy to explore in 3D, and to build an AI that explains the numbers honestly, with source and uncertainty, instead of guessing.

## Planned features

- Explore the coast and the seabed in 3D, starting with Hardangerfjorden
- See ocean currents at different depths and play back model forecasts on a timeline
- Compare temperature, salinity and conditions at selected aquaculture sites
- Ask the AI questions and get answers based on the data, with sources

**Planned technology:** Next.js, TypeScript, Tailwind CSS · CesiumJS · Python, FastAPI, xarray · PostgreSQL, PostGIS · OpenAI API · GitHub Actions

## Documentation

- [Project plan](docs/PLAN.md) · [Architecture](docs/ARCHITECTURE.md) · [Data sources](docs/DATA-SOURCES.md) · [Design](docs/DESIGN.md) · [Test plan](docs/TESTING.md)
- [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md)

[MIT License](LICENSE)
