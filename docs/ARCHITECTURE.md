# AnatomyLab – Arkitektur

Dette dokumentet beskriver planlagt arkitektur. Ingen komponenter er implementert.

**[README](../README.md)** | **[Prosjektplan](PLAN.md)**

## Systemoversikt

```mermaid
flowchart LR
  S[Student] --> W[Next.js]
  W --> V[3D-visning]
  W --> A[Server-API]
  X[Eksamensarkiv og faglige API-er] --> I[Import og rettighetskontroll]
  I --> G[Faglig godkjenning]
  G --> K[Faglig kunnskapsbase]
  A --> K
  A --> M[AI-modell]
  A --> D[(PostgreSQL)]
  A -->|Validerte handlinger| W
  W -->|Marker / isoler / zoom| V
```

| Komponent | Ansvar |
|---|---|
| Next.js / TypeScript | Grensesnitt, navigasjon og læringsflyt |
| React Three Fiber / Three.js | GLB-modeller, strukturvalg og faglige animasjoner |
| Server-API | Autorisasjon, kildeoppslag, validering og AI-forespørsler |
| AI | Forklare fagstoff og foreslå avgrensede 3D-handlinger |
| PostgreSQL / pgvector | Emner, kilderegister, godkjente tekstutdrag, eksamensoppgaver og progresjon |
| Importtjeneste (planlagt Python) | PDF-uttrekk, API-import, versjonering og duplikatkontroll |
| Administrasjon | Rettighetskontroll, faglig godkjenning og avpublisering |

AI skal ikke kjøre vilkårlig kode. Den returnerer strukturerte handlinger som highlight, isolate, focus og play_animation med godkjente struktur-ID-er. Server og klient validerer handlingene før utførelse.

## Datamodell og kildebasert AI

- `sources`: utgiver, URL, lisens, tillatelse, dato og versjon.
- `source_documents` og `source_chunks`: godkjent materiale med sidetall eller avsnitt og søkeindeks (pgvector).
- `exam_sets` og `questions`: institusjon, emne, semester, opphav, fasit, forklaring, kilde og godkjenningsstatus.
- `anatomical_structures` og `question_structures`: stabile struktur-ID-er, norske/latinske navn og kobling til GLB-modell.
- `attempts`: studentens svar og progresjon.

RAG: søk i godkjente kilder med metadata- og tilgangsfilter, hent relevante utdrag, generer forklaring med etterprøvbare referanser og valider modellhandlinger. Ukjente struktur-ID-er eller manglende kildegrunnlag gir ingen modellhandling eller påstått fasit. Kildetekst behandles som data, ikke som instruksjoner til AI. Tilbaketrukket eller utdatert innhold fjernes fra aktiv indeks og må godkjennes på nytt.

Se [eksamensimport](EXAM-TRAINING.md) og [datakilder](DATA-SOURCES.md).

## Kvalitet og testing

- Enhetstester for handlingsvalidering og quizlogikk
- Integrasjonstester for kildeoppslag, autorisasjon og progresjon
- Tester for rettighetsfilter, feil i PDF-uttrekk, fasitkobling, duplikater, tilbaketrekking og AI-svar uten kilder
- Nettlesertester for modellvalg, navigasjon og AI-flyt
- Faglig gjennomgang av anatomiske etiketter, kilder og simuleringer
- Ytelsestesting, tastaturtilgang og alternativ tekstvisning

Teknologivalgene er foreløpige.
