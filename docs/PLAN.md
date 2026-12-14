# AnatomyLab – Prosjektplan

**[README](../README.md)** | **[Arkitektur](ARCHITECTURE.md)** | **[Datakilder](DATA-SOURCES.md)**

## 1. Mål

Gjøre det enklere for medisinstudenter å forstå anatomi og fysiologi gjennom interaktive 3D-modeller, faglig kvalitetssikret undervisning og en AI-foreleser. Første målgruppe er norske medisinstudenter.

## 2. Første versjon (MVP)

Avgrens til hjertet og sirkulasjonssystemet. Prioriter BodyParts3D, faglig godkjente kilder og egne quizoppgaver; ta inn tidligere eksamener først når rettighetene er avklart. Studenten kan rotere hjertet, velge strukturer, følge blodets vei, stille spørsmål og identifisere strukturer i quiz. AI skal kunne fremheve valgte strukturer og vise kilder.

## 3. Utviklingsplan

| Fase | Leveranse | Ferdig når |
|---|---|---|
| 1. Grunnlag | Brukerintervjuer, læringsmål, lisenser | Faglig omfang og lovlige datakilder er avklart |
| 2. Grensesnitt | Next.js, navigasjon, mørkt tema, 3D-visning, AI-panel | Hovedflyten kan prøves på nett |
| 3. 3D-anatomi | Hjertemodell, rotasjon, zoom, lag og strukturvalg | Modell og etiketter er verifisert av fagperson |
| 4. AI-foreleser | Norsk dialog, RAG med godkjente kilder og modellstyring | AI markerer korrekte strukturer og håndterer usikkerhet |
| 5. Sykdomssimulering | Blodstrøm og illustrert hjerteinfarkt | Illustrasjon og forklaring er faglig godkjent |
| 6. Eksamenstrening | Import av godkjente eksamenssett, strukturquiz og progresjon | Oppgaver har tydelig opphav, fasit og faglig godkjenning |
| 7. Pilot | Tilgjengelighet, ytelse, sikkerhet og studenttesting | Prioriterte funn er rettet |
| 8. Videreutvikling | Flere organer, tale, læringsplan og radiologi | Nytt omfang er prioritert ut fra pilot |

## 4. Arbeidsliste

- [ ] Intervjue medisinstudenter og faglærere
- [ ] Avklare modell- og innholdslisenser
- [ ] Kontakte UiO og NTNU om gjenbruk av oppgaver og sensorveiledninger
- [ ] Registrere kilder, versjoner og rettigheter før import
- [ ] Lage importflyt for godkjente PDF-er og API-data
- [ ] Lage faglig godkjenningsflyt og koble spørsmål til anatomiske ID-er
- [ ] Definere læringsmål for hjertet
- [ ] Lage grunnstruktur og navigasjon
- [ ] Lage 3D-visning og strukturvelger
- [ ] Lage AI-panel med kildehenvisninger og søk i godkjente kilder (RAG)
- [ ] Teste at AI avstår fra svar uten tilstrekkelig faggrunnlag
- [ ] Lage kontroll for kildeoppdateringer og tilbaketrekking av innhold
- [ ] Koble AI til tillatte 3D-handlinger
- [ ] Lage animasjon av blodstrøm
- [ ] Lage faglig kontrollert sykdomsillustrasjon
- [ ] Lage strukturquiz og læringsprogresjon
- [ ] Teste medisinsk korrekthet, sikkerhet og tilgjengelighet
- [ ] Gjennomføre studentpilot

## 5. Avgrensning

Ingen pasientdata, diagnostikk, individuell behandling eller klinisk bruk. MR/CT og fullstendig kroppsatlas utsettes til etter MVP. Designkonseptet er ikke en verifisert anatomisk modell.

## 6. Suksesskriterier

Studenter skal kunne fullføre en hjertemodul, forstå blodets vei og identifisere sentrale strukturer. Mål læringsutbytte med før- og ettertest, brukervennlighet og faglig korrekthet. Sammenlign med eksisterende læremidler før utvidelse.

## 7. Arbeidsform

Én issue per avgrenset oppgave, små pull requests på norsk og faglig gjennomgang av medisinsk innhold. Ingen datoer er fastsatt ennå.
