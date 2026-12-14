# AnatomyLab – Eksamenstrening og import

**[README](../README.md)** | **[Datakilder](DATA-SOURCES.md)** | **[Arkitektur](ARCHITECTURE.md)**

## Mål

Studenten skal kunne øve på anatomi ved å identifisere strukturer i 3D, svare på spørsmål og få faglig begrunnelse med kilder. Start med hjertet og sirkulasjonssystemet.

## Oppgavetyper

| Type | Opphav | Visning |
|---|---|---|
| Tidligere eksamensoppgave | Offisielt eksamenssett med tillatelse | Universitet, emne, semester og originalkilde |
| Egen øvingsoppgave | Skrevet av prosjektet og faglig kontrollert | Merkes egenlaget |
| AI-generert øvingsoppgave | Godkjent faggrunnlag og faglig kontroll | Merkes AI-generert; ikke tidligere eksamen |

Offisielle oppgaver og AI-genererte oppgaver skal aldri blandes uten tydelig merking. Sensorveiledninger kan være utdaterte. Fasit må kontrolleres mot aktuell fagkunnskap.

## Importflyt (planlagt)

```mermaid
flowchart TD
  A[Kilderegister] --> B{Gjenbruk avklart?}
  B -->|Nei| C[Kun lenke til original]
  B -->|Ja| D[PDF eller tillatt API]
  D --> E[Uttrekk og normalisering]
  E --> F[Koble oppgave og fasit]
  F --> G[Faglig gjennomgang]
  G --> H{Godkjent?}
  H -->|Nei| I[Retting eller avvisning]
  H -->|Ja| J[Publiser i oppgavebank]
  J --> K[Quiz og 3D-visning]
```

Bruk en PDF-parser, og manuell kontroll av tabeller, figurer, nummerering og fasit. Bevar sidehenvisning, semester og versjon. Bilder kan ha egne rettigheter. Bruk innholdshash for duplikater og idempotent import. Registrer status: avventer rettigheter, kladd, til fagkontroll, godkjent eller trukket tilbake.

## Studentflyt

1. Velg emne og oppgavetype.
2. Svar på flervalg eller velg en struktur på 3D-modellen.
3. Vis fasit og faglig forklaring etter innsending.
4. Fremhev korrekt struktur dersom kobling til modellen er validert.
5. Lagre progresjon og foreslå relevante repetisjonsoppgaver.

Eksempel (egenlaget): Hvilken klaff ligger mellom venstre atrium og venstre ventrikkel? Fasit: mitralklaffen. Koble oppgaven til den validerte 3D-strukturen og vis en godkjent faglig kilde.

## Før første pilot

- [ ] Avklare rettigheter med universitetene
- [ ] Definere læringsmål og oppgaveformat
- [ ] Importere et lite godkjent testsett eller bruke egne oppgaver
- [ ] Kontrollere fasit, kildehenvisninger og 3D-koblinger
- [ ] Teste at utkast og trukket innhold aldri vises til studenter
- [ ] Gjennomføre pilot med medisinstudenter og fagperson

Ingen eksamensfiler eller fagtekster er importert ennå. Planen gir ikke tillatelse til kommersiell gjenbruk.
