# OceanMap – Architecture

Planned architecture. No components have been implemented.

**[README](../README.md)** | **[Project plan](PLAN.md)** | **[Data sources](DATA-SOURCES.md)**

## System overview

```mermaid
flowchart LR
  D[NorKyst and open data sources] --> I[Python / xarray]
  I --> V[Data validation]
  V --> O[Object storage / model subsets]
  V --> P[(PostgreSQL / PostGIS)]
  U[User] --> W[Next.js]
  W --> A[FastAPI]
  A --> O
  A --> P
  A --> L[AI agent]
  L -->|Allowed analysis tools| A
  A -->|Data and validated actions| W
  W --> C[CesiumJS / 3D map]
```

| Component | Responsibility |
|---|---|
| Next.js / TypeScript | Dashboard, search, filters, profiles and timeline |
| CesiumJS | Geographic 3D view, terrain and current visualisation |
| Python / xarray | Read NetCDF, subset data and calculate profiles |
| FastAPI | Queries, metadata, analysis and access control |
| PostgreSQL / PostGIS | Areas, sites, source register and spatial queries |
| Object storage | Cache of approved model subsets and display data |
| AI agent | Explanations and tool calls based on calculated results |

## Data model

- sources: publisher, URL, licence, model version and update time
- model_runs: run time, valid time, variables, grid and vertical coordinate
- regions and locations: geographic areas and any public sites
- cached_subsets: extent, time range, depth level, source and checksum
- analysis_runs: parameters, result, units and traceability

## Analysis

Calculate current speed from validated east and north components with sqrt(u² + v²). Rotate any grid-oriented components to geographic direction before display. Document the direction convention, coordinate system, vertical coordinates, interpolation and land masks. Keep measurements, historical model runs and forecasts apart. Missing data must not be filled with made-up values.

## AI agent

The agent uses limited tools such as get_current_profile, compare_locations and get_forecast. The server does the calculations. The AI explains the results, shows source, time and uncertainty, and can suggest allowed map operations. No free code execution, arbitrary network calls or operational safety advice.

## Operations and quality

Use caching, limited queries, versioned model subsets and asynchronous import when needed. Test performance, data validation, access control, accessibility and scientific correctness. The technology choices are preliminary.
