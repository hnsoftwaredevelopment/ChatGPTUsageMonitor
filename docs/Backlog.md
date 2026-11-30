# Jira-backlog (concept)
Gebruik Epics, Stories en Subtasks. Onderstaande IDs zijn lokale referenties, geen bestaande Jira-keys. Maak tickets pas na akkoord. FR-referenties verwijzen naar Requirements.md.

## EPIC-01: Technisch onderzoek

**US-01: Bronvalidatie**

Als gebruiker wil ik betrouwbare accountlimieten zien.

Acceptatie: PoC voldoet aan Go/No-go of bevat expliciet No-go.

Subtaken:
- [ ] Controleer protocol en authenticatie
- [ ] Bouw console-PoC
- [ ] Vergelijk dashboardmetingen
- [ ] Test polling en reset
- [ ] Schrijf PoCResults.md

## EPIC-02: Projectinrichting

**US-02: Solution en standaarden**

Als ontwikkelaar wil ik een onderhoudbare solution.

Acceptatie: Build en tests slagen; Core heeft geen UI-afhankelijkheid.

Subtaken:
- [ ] Maak projecten na Go
- [ ] Configureer DI en nullable
- [ ] Configureer CI zonder secrets

## EPIC-03: Usage Data Providers

**US-03: Actuele meting**

Als gebruiker wil ik echte percentages en resets zien (FR-01/02).

Acceptatie: Onbekende waarden blijven null; bron en tijd zichtbaar.

Subtaken:
- [ ] Implementeer provider
- [ ] Normaliseer vensters
- [ ] Test ontbrekende velden

## EPIC-04: Monitoring Service

**US-04: Automatisch verversen**

Als gebruiker wil ik actuele metingen zonder handwerk (FR-03/05).

Acceptatie: Geen overlappende polls; stale en herstel correct.

Subtaken:
- [ ] Implementeer poller
- [ ] Voeg timeout en backoff toe
- [ ] Test annulering

## EPIC-05: Dashboard

**US-05: Status en tray**

Als gebruiker wil ik resterend tegoed direct zien (FR-01/02/06).

Acceptatie: Dashboard en tray werken ook zonder bronverbinding.

Subtaken:
- [ ] Maak ViewModels
- [ ] Bouw dashboard
- [ ] Implementeer tray

## EPIC-06: Notificaties

**US-06: Drempelmeldingen**

Als gebruiker wil ik tijdig gewaarschuwd worden (FR-04).

Acceptatie: Elke drempel eenmaal per bevestigd venster, ook na herstart.

Subtaken:
- [ ] Implementeer drempels
- [ ] Bewaar alertstatus
- [ ] Test sprongen en resets

## EPIC-07: Historie en rapportage

**US-07: Historie en export**

Als gebruiker wil ik trends kunnen analyseren (FR-07/09/10/11).

Acceptatie: Historie lokaal; export klopt; voorspelling expliciet geschat.

Subtaken:
- [ ] Maak SQLite-migraties
- [ ] Implementeer retentie
- [ ] Bouw grafieken
- [ ] Voeg export toe
- [ ] Onderzoek voorspelling

## EPIC-08: Instellingen

**US-08: Configureer monitor**

Als gebruiker wil ik interval en waarschuwingen aanpassen (FR-03/04/08).

Acceptatie: Instellingen blijven behouden; autostart standaard uit.

Subtaken:
- [ ] Maak instellingenpagina
- [ ] Valideer invoer
- [ ] Implementeer opt-in autostart

## EPIC-09: Testautomatisering

**US-09: Regressietests**

Als tester wil ik reproduceerbare controles.

Acceptatie: TestPlan uitgevoerd en resultaten vastgelegd.

Subtaken:
- [ ] Maak fake provider
- [ ] Test grenswaarden en tijdzones
- [ ] Test SQLite en UI handmatig

## EPIC-10: Installatie en distributie

**US-10: Windows installer**

Als gebruiker wil ik veilig kunnen installeren en upgraden.

Acceptatie: Installatie, upgrade en uninstall getest; historiebeleid expliciet.

Subtaken:
- [ ] Maak Inno Setup-script
- [ ] Test schone installatie
- [ ] Test upgrade en uninstall

## EPIC-11: Uitbreidingen

**US-11: Taak- en accountanalyse**

Als gebruiker wil ik verbruik per taak begrijpen (FR-12/13).

Acceptatie: Alleen bewezen toerekening; beperkingen zichtbaar.

Subtaken:
- [ ] Onderzoek sessiemetadata
- [ ] Onderzoek meerdere apparaten
- [ ] Onderzoek ChatGPT-limieten

