# Sikkerhetspolicy

Ikke publiser detaljer om sårbarheter i en offentlig issue. Bruk GitHubs private sårbarhetsrapportering dersom tilgjengelig, eller be prosjekteieren om privat kontakt.

## Planlagte krav

- Ingen pasientdata eller klinisk bruk
- API-nøkler lagres på serveren, aldri i klient eller repo
- Valider AI-handlinger og brukerinput
- Tilgangskontroll for studentdata og begrenset datalagring
- Avhengighetsskanning og automatiske tester i CI
- Faglige feil rapporteres uten sensitive personopplysninger

Ingen av kontrollene er implementert ennå.
