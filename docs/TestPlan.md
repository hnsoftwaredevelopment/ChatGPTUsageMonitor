# Testplan

Gebruik fake providers en een fake klok voor deterministische tests. Live tests alleen met toestemming en zonder extra modelturns door de monitor. Leg per test versie, datum, resultaat en bewijs vast.

| ID | Scenario | Verwacht |
|---|---|---|
| T01 | 0, 70, 85, 95, 100% gebruikt | Resterend 100, 30, 15, 5, 0%; juiste drempels |
| T02 | 69 -> 96% | Hoogste nieuwe waarschuwing; lagere overschreden drempels geregistreerd |
| T03 | Herhaalde poll en app-herstart | Geen dubbele waarschuwing |
| T04 | Bevestigde reset | Nieuwe notificatiecyclus; historie blijft |
| T05 | Percentage daalt zonder bevestigde reset | Geen ongefundeerde nieuwe cyclus |
| T06 | Null, negatief, >100, onbekend venster | Onbekend/ongeldig expliciet; geen fictieve nul |
| T07 | Timeout, offline, auth failure | Laatste meting stale; backoff; geen secrets in foutmelding |
| T08 | Poll duurt langer dan interval | Geen overlap; afsluiten annuleert |
| T09 | Zomer-/wintertijd en UTC | Countdown correct; opslag UTC |
| T10 | Meerdere limit IDs | Gescheiden vensters en notificaties |
| T11 | SQLite herstart, retentie, migratie | Data consistent; alleen verlopen records verwijderd |
| T12 | Tray sluiten/openen/exit | Gedrag volgens instelling; exit stopt polling |
| T13 | Export over meerdere resets | Meetwaarden correct; percentages niet opgeteld |
| T14 | Voorspelling bij vlakke trend of weinig data | Geen misleidende voorspelling |
| T15 | Installatie, upgrade, uninstall | Correcte werking; historie niet stilzwijgend verwijderd |
| T16 | Dashboardvergelijking | PoC-toleranties gehaald of afwijking gedocumenteerd |
| T17 | Idle polling | Geen modelturns; CPU en geheugen gemeten |
| T18 | Geen eerste meting | UI toont onbekend, geen waarschuwing |

Release 1.0: alle toepasselijke Must-requirements geslaagd; geen open kritieke defecten. Latere functies worden per release toegevoegd aan regressieset. Dit is een plan, geen uitgevoerd testverslag.
