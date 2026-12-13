# Anatix – Arkitektur

Dette dokumentet beskriver planlagt arkitektur. Ingen komponenter er implementert.

**[README](../README.md)** | **[Prosjektplan](PLAN.md)**

## Systemoversikt

```mermaid
flowchart LR
  S[Student] --> W[Next.js]
  W --> V[3D-visning]
  W --> A[Server-API]
  A --> K[Faglig kunnskapsbase]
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
| PostgreSQL | Emner, strukturer, faglige kilder og progresjon |

AI skal ikke kjøre vilkårlig kode. Den returnerer strukturerte handlinger som highlight, isolate, focus og play_animation med godkjente struktur-ID-er. Server og klient validerer handlingene før utførelse.

## Kvalitet og testing

- Enhetstester for handlingsvalidering og quizlogikk
- Integrasjonstester for kildeoppslag, autorisasjon og progresjon
- Nettlesertester for modellvalg, navigasjon og AI-flyt
- Faglig gjennomgang av anatomiske etiketter, kilder og simuleringer
- Ytelsestesting, tastaturtilgang og alternativ tekstvisning

Teknologivalgene er foreløpige.
