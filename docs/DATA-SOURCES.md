# Data Sources

**[README](../README.md)** | **[Architecture](ARCHITECTURE.md)**

Candidates, not finished integrations. Check terms, variables, geographic coverage and data access before implementation.

| Source | Planned use |
|---|---|
| [NorKyst](https://norkyst.github.io/model_doc/index.html) | Modelled current components, temperature and salinity at different depths |
| [MET Norway THREDDS](https://thredds.met.no/) | Catalogue of relevant NetCDF model products, history and forecasts where available |
| [Institute of Marine Research current catalogue](https://stromkatalogen.hi.no/) | Additional current data and scientific comparison |
| [Copernicus Marine](https://data.marine.copernicus.eu/) | Ocean data for larger geographic areas |
| [Norwegian Mapping Authority (Kartverket)](https://www.kartverket.no/api-og-data/terrengdata) | Public terrain and depth data where allowed |
| [MAREANO](https://www.mareano.no/) | Publicly available seabed information |
| [BarentsWatch](https://developer.barentswatch.no/) | Possible aquaculture sites and relevant indicators, once access is clarified |

## Before import

1. Find the specific dataset and document model version, access, licence and attribution.
2. Check grid, resolution, depth coordinates, time coverage, units and land masks.
3. Fetch a limited subset through an allowed interface, for example OPeNDAP or NetCDF download where supported.
4. Validate against the original data and any available measurements.
5. Store metadata, data version and checksum together with derived products.
6. Show the model's limitations, missing data and timestamps in the interface.

NorKyst is the first choice, but coarse model resolution may give too little local precision in narrow fjords and around individual sites. Oxygen is not a confirmed MVP variable and will only be shown once a relevant, approved source has been integrated. Do not bypass access restrictions on detailed depth data. Third-party data is not automatically covered by the MIT License.
