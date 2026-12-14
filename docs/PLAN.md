# OceanMap – Prosjektplan

**[README](../README.md)** | **[Arkitektur](ARCHITECTURE.md)** | **[Datakilder](DATA-SOURCES.md)**

## 1. Mål

Gjøre modellerte havdata lettere å forstå gjennom interaktiv 3D-visualisering og kildebasert AI. Første målgruppe er fagpersoner i norsk havbruk. Betalingsvilje og konkrete arbeidsbehov må undersøkes.

## 2. Første versjon (MVP)

Start med Hardangerfjorden og offentlig tilgjengelige NorKyst-data. Brukeren skal velge posisjon, tidspunkt og tilgjengelig dybde, se strømstyrke og strømretning på kartet og sammenligne vertikale profiler. Temperatur og saltholdighet legges til når datagrunnlaget er avklart. AI forklarer beregnede resultater med kilde, modellversjon og usikkerhet.

Ikke bygg en generell digital tvilling av hele havet. Ingen autonom styring, navigasjon, presise anleggsprognoser eller biologiske risikovarsler i MVP. Modelloppløsningen må vurderes mot lokal fjordgeometri og behov.

## 3. Utviklingsplan

| Fase | Leveranse | Ferdig når |
|---|---|---|
| 1. Grunnlag | Brukerintervjuer, datakilder, lisenser | Konkret arbeidsoppgave og lovlig datagrunnlag avklart |
| 2. Grensesnitt | Mørk dashboardstil, søk, kart og lagkontroller | Hovedflyt og dybdevalg kan testes |
| 3. Dataintegrasjon | NorKyst, NetCDF, tid, dybde, metadata | Verdier kan spores tilbake til originaldata |
| 4. 3D-visualisering | Kart, strømvektorer, havbunn og dybdeprofil | Visning stemmer med validerte data |
| 5. Tidsanalyse | Historikk, modellprognoser og sammenligning | Tid, datadekning og prognosetype er tydelig |
| 6. AI-analytiker | Spørsmål, dataverktøy, 3D-styring og kilder | AI bruker faktiske beregninger og avstår ved datamangel |
| 7. Pilot | Testing med havbruksbrukere og fagperson | Feil, ytelse og bruksnytte evaluert |
| 8. Videreutvikling | Lokaliteter, rapporter og flere havområder | Utvidelse begrunnet i pilot og datadekning |

## 4. Arbeidsliste

- [ ] Intervjue havbruksaktører og oseanografer
- [ ] Verifisere NorKyst-katalog, lisens, variabler og historisk dekning
- [ ] Velge et avgrenset område i Hardangerfjorden
- [ ] Lage dashboard og kartnavigasjon
- [ ] Importere et lite godkjent NetCDF-datasett
- [ ] Validere koordinater, dybdenivåer, enheter og strømkomponenter
- [ ] Lage strømvektorer, lag og tidslinje
- [ ] Lage vertikal profil og sammenligning
- [ ] Lage kildebasert AI med tillatte analyseverktøy
- [ ] Teste manglende data, modellusikkerhet og ytelse
- [ ] Gjennomføre pilot og vurdere betalingsvilje

## 5. Suksesskriterier

En bruker kan finne et område, velge dybde og tidspunkt, forstå strømforhold og hente en etterprøvbar sammenligning uten å håndtere rå NetCDF-filer. Sammenlign med eksisterende arbeidsflyt på tidsbruk, korrekthet og brukervennlighet.

## 6. Arbeidsform

Én issue per avgrenset oppgave, små pull requests på norsk og faglig kontroll av havdata. Ingen datoer er fastsatt.
