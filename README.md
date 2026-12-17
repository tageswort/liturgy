# Liturgy Helper

Liturgy Helper is a Go service design for Christian communities preparing a worship service. It brings together the appointed readings, suggested themes, music options, and draft intercessions in a plan a team can edit and print. The initial profiles cover the Roman Rite.

## A service plan

- **Daily Readings** supplies appointed readings and their permitted options for a civil date and calendar profile. The profile identifies the tradition, country, and any local variant.
- **Verse** resolves supporting Scripture references in an edition approved for that profile and language.
- **A recipe** proposes themes, supporting passages, music from the church's repertoire, and draft intentions for the Prayer of the Faithful. The calendar and readings guide the suggestions.
- **LiturgyManager** presents the suggestions and saves the team's choices for a particular celebration. The team can edit the music, reflection notes, and intercessions before sharing a service sheet.

A saved plan belongs to a church, service date and time, calendar profile, and language. A fresh recipe run supplies new suggestions that the team can choose to apply.

## Recipes for self-hosters

The built-in recipe will work offline from the readings, liturgical season, and church settings. An operator can adjust theme weights and choose an approved repertoire through local configuration. A fork can also supply a custom recipe through the same contract.

| Recipe input | Recipe output |
| --- | --- |
| Civil date, calendar profile, language, season, and reading references | Ranked themes and supporting passage IDs |
| Eligible Bible passages and church repertoire, including permitted uses for music | Music IDs grouped by their place in the service |
| Church preferences and optional local context | Brief draft intercessions for the team to review |

A custom recipe can read its own inputs and use an optional local model. Its implementation, credentials, and raw inputs belong to the deployment that runs it. Shareable output contains the validated suggestions and the metadata needed to use them, such as verse references and hymnal numbers.

Recipe selections are checked against the approved Scripture and repertoire supplied for the service. Appointed readings and their authorized options come from Daily Readings. The church team reviews the final choices and prayer intentions.

## Example

The [Epiphany planning fixture](examples/plans/nz/en/2027-01-03.json) shows the public theme and supporting passage fields. It is an example for the New Zealand calendar in English.

## License

This project uses the [MIT License](LICENSE). The readings in the examples derive from the Liturgical Calendar API under the [Apache License 2.0](LiturgicalCalendarAPI.LICENSE).
