# OceanMap – Project Plan

**[README](../README.md)** | **[Architecture](ARCHITECTURE.md)** | **[Data sources](DATA-SOURCES.md)**

## 1. Goal

Make modelled ocean data easier to understand through interactive 3D visualisation and source-based AI. The first target group is professionals in Norwegian aquaculture. Willingness to pay and specific work needs must be investigated.

## 2. First version (MVP)

Start with Hardangerfjorden and publicly available NorKyst data. The user should be able to choose a position, time and available depth, see current speed and direction on the map and compare vertical profiles. Temperature and salinity will be added once the data basis is clear. The AI explains calculated results with source, model version and uncertainty.

Do not build a general digital twin of the whole ocean. No autonomous control, navigation, precise site forecasts or biological risk alerts in the MVP. Model resolution must be assessed against local fjord geometry and needs.

## 3. Development plan

| Phase | Deliverable | Done when |
|---|---|---|
| 1. Foundation | User interviews, data sources, licences | A specific work task and a lawful data basis are clear |
| 2. Interface | Dark dashboard style, search, map and layer controls | The main flow and depth selection can be tested |
| 3. Data integration | NorKyst, NetCDF, time, depth, metadata | Values can be traced back to the original data |
| 4. 3D visualisation | Map, current vectors, seabed and depth profile | The view matches validated data |
| 5. Time analysis | History, model forecasts and comparison | Time, data coverage and forecast type are clear |
| 6. AI analyst | Questions, data tools, 3D control and sources | The AI uses actual calculations and holds back when data is missing |
| 7. Pilot | Testing with aquaculture users and an expert | Errors, performance and usefulness evaluated |
| 8. Further development | Sites, reports and more ocean areas | Expansion justified by the pilot and data coverage |

## 4. Task list

- [ ] Interview aquaculture companies and oceanographers
- [ ] Verify the NorKyst catalogue, licence, variables and historical coverage
- [ ] Choose a limited area in Hardangerfjorden
- [ ] Build the dashboard and map navigation
- [ ] Import a small approved NetCDF dataset
- [ ] Validate coordinates, depth levels, units and current components
- [ ] Build current vectors, layers and timeline
- [ ] Build the vertical profile and comparison
- [ ] Build source-based AI with allowed analysis tools
- [ ] Test missing data, model uncertainty and performance
- [ ] Run a pilot and assess willingness to pay

## 5. Success criteria

A user can find an area, choose depth and time, understand current conditions and get a verifiable comparison without handling raw NetCDF files. Compare with existing workflows on time spent, correctness and usability.

## 6. Way of working

One issue per well-defined task, pull requests of about 150–200 lines of code in English and expert review of ocean data. No dates have been set.
