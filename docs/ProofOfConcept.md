# PoC: eerste opdracht voor Codex

Doel: vaststellen of de 5-uurs- en weeklimiet en resets van het ingelogde Codex-account betrouwbaar uitgelezen kunnen worden zonder modelaanroepen door de monitor.

## Uitvoering
1. Inventariseer OS, dotnet SDK en Codex CLI-versie. Controleer officiële App Server-documentatie en lokaal beschikbare protocolschema's. Noteer versie en gebruikte documentatie.
2. Maak een minimale C# console-app met ondersteund transport en initialisatie. Gebruik bestaande authenticatie; stop als dit niet veilig mogelijk is. Vraag uitsluitend accountlimieten op. Geen modelturn starten.
3. Normaliseer de resultaten naar UsageSnapshot. Print alleen bron, meettijd, vensterduur, limit ID, gebruikt/resterend percentage en reset. Geen raw JSON of accountidentificatie.
4. Vergelijk minimaal drie metingen met het dashboard: baseline, na normale door de gebruiker geïnitieerde Codex-activiteit en een latere meting. Noteer timestamps en eventuele afronding/vertraging. Geen extra modeltaken uitsluitend voor de test zonder toestemming.
5. Test 10 minuten polling met 60 seconden interval, timeout, annulering, herstart en ontbrekende velden. Vergelijk quota vóór en na een idle-periode; een onveranderd percentage is indicatief, geen absoluut bewijs van nul verbruik. Controleer protocolcalls op afwezigheid van modelturns.
6. Observeer indien haalbaar een echte reset; anders markeer dit als open test en test synthetische fixtures. Onderzoek lokale metadata alleen als aanvullende bron.
7. Schrijf docs/PoCResults.md met versie, meettabel, testresultaten, beperkingen en Go/No-go advies. Stop en vraag akkoord.

## Go/No-go
Go voor basisapp: beide gewenste vensters en resets beschikbaar, drie vergelijkingen binnen 1 procentpunt (of gedocumenteerde bronafronding), reset binnen 1 minuut van referentie waar zichtbaar, geen modelturns door polling, veilige authenticatie en robuuste foutafhandeling. Bij niet-geobserveerde echte reset: expliciet voorwaardelijke Go. Bij ontbrekende weeklimiet of onbetrouwbare actualiteit: geen volledige Go; leg een beperkte variant voor.

## Startprompt
Lees AGENTS.md, README.md en docs/ProofOfConcept.md. Voer uitsluitend deze PoC uit. Controleer de beschikbare protocolversie voordat je code schrijft. Gebruik geen betaalde API of modelturn voor de monitor. Documenteer werkelijke resultaten en stop bij het Go/No-go-besluit. Maak nog geen WPF-applicatie.
