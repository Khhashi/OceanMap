# Datakilder

**[README](../README.md)** | **[Arkitektur](ARCHITECTURE.md)**

Kandidater, ikke ferdige integrasjoner. Kontroller vilkår, variabler, geografisk dekning og datatilgang før implementering.

| Kilde | Planlagt bruk |
|---|---|
| [NorKyst](https://norkyst.github.io/model_doc/index.html) | Modellerte strømkomponenter, temperatur og saltholdighet på ulike dybder |
| [MET Norway THREDDS](https://thredds.met.no/) | Katalog for relevante NetCDF-modellprodukter, historikk og prognoser der tilgjengelig |
| [Havforskningsinstituttets strømkatalog](https://stromkatalogen.hi.no/) | Supplerende strømdata og faglig sammenligning |
| [Copernicus Marine](https://data.marine.copernicus.eu/) | Havdata for større geografiske områder |
| [Kartverket](https://www.kartverket.no/api-og-data/terrengdata) | Offentlige terreng- og dybdedata der tillatt |
| [MAREANO](https://www.mareano.no/) | Offentlig tilgjengelig havbunnsinformasjon |
| [BarentsWatch](https://developer.barentswatch.no/) | Eventuelle havbrukslokaliteter og relevante indikatorer, etter tilgangsavklaring |

## Før import

1. Finn konkret datasett og dokumenter modellversjon, tilgang, lisens og kreditering.
2. Kontroller rutenett, oppløsning, dybdekoordinater, tidsdekning, enheter og landmasker.
3. Hent et begrenset utsnitt via tillatt grensesnitt, for eksempel OPeNDAP eller NetCDF-nedlasting når støttet.
4. Valider mot originaldata og eventuelle tilgjengelige målinger.
5. Lagre metadata, dataversjon og kontrollsum sammen med beregnede produkter.
6. Vis modellens begrensninger, manglende data og tidspunkt i grensesnittet.

NorKyst er førstevalg, men grov modelloppløsning kan gi utilstrekkelig lokal presisjon i trange fjorder og rundt enkeltanlegg. Oksygen er ikke en bekreftet MVP-variabel og skal kun vises når en relevant, godkjent kilde er integrert. Ikke omgå tilgangsrestriksjoner for detaljerte dybdedata. Tredjepartsdata omfattes ikke automatisk av MIT-lisensen.
