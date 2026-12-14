# OceanMap – Arkitektur

Planlagt arkitektur. Ingen komponenter er implementert.

**[README](../README.md)** | **[Prosjektplan](PLAN.md)** | **[Datakilder](DATA-SOURCES.md)**

## Systemoversikt

```mermaid
flowchart LR
  D[NorKyst og åpne datakilder] --> I[Python / xarray]
  I --> V[Datavalidering]
  V --> O[Objektlager / modellutdrag]
  V --> P[(PostgreSQL / PostGIS)]
  U[Bruker] --> W[Next.js]
  W --> A[FastAPI]
  A --> O
  A --> P
  A --> L[AI-agent]
  L -->|Tillatte analyseverktøy| A
  A -->|Data og validerte handlinger| W
  W --> C[CesiumJS / 3D-kart]
```

| Komponent | Ansvar |
|---|---|
| Next.js / TypeScript | Dashboard, søk, filtre, profiler og tidslinje |
| CesiumJS | Geografisk 3D-visning, terreng og strømvisualisering |
| Python / xarray | Lese NetCDF, avgrense data og beregne profiler |
| FastAPI | Spørringer, metadata, analyse og tilgangskontroll |
| PostgreSQL / PostGIS | Områder, lokaliteter, kilderegister og romlige søk |
| Objektlager | Cache av godkjente modellutdrag og visningsdata |
| AI-agent | Forklaringer og verktøykall basert på beregnede resultater |

## Datamodell

- sources: utgiver, URL, lisens, modellversjon og oppdateringstid
- model_runs: kjøretid, gyldighetstid, variabler, rutenett og vertikalkoordinat
- regions og locations: geografiske områder og eventuelle offentlige lokaliteter
- cached_subsets: utsnitt, tidsrom, dybdenivå, kilde og kontrollsum
- analysis_runs: parametere, resultat, enheter og sporbarhet

## Analyse

Regn strømstyrke fra validerte øst- og nordkomponenter med sqrt(u² + v²). Roter eventuelle rutenettorienterte komponenter til geografisk retning før visning. Dokumenter retningskonvensjon, koordinatsystem, vertikale koordinater, interpolasjon og landmasker. Skille målinger, historiske modellberegninger og prognoser. Manglende data må ikke fylles med oppdiktede verdier.

## AI-agent

Agenten bruker avgrensede verktøy som get_current_profile, compare_locations og get_forecast. Serveren utfører beregninger. AI forklarer resultatene, viser kilde, tidspunkt og usikkerhet, og kan foreslå tillatte kartoperasjoner. Ingen fri kjøring av kode, vilkårlige nettverkskall eller operative sikkerhetsråd.

## Drift og kvalitet

Bruk cache, begrensede spørringer, versjonerte modellutdrag og asynkron import ved behov. Test ytelse, datavalidering, tilgangskontroll, tilgjengelighet og faglig korrekthet. Teknologivalgene er foreløpige.
