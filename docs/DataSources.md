# Gegevensbronnen

## A. Codex App Server (eerste kandidaat)
Officiële documentatie: https://developers.openai.com/codex/app-server/ en https://github.com/openai/codex
Onderzoek of de geïnstalleerde versie account/rateLimits/read en account/rateLimits/updated ondersteunt. Dit zijn kandidaat-methoden, geen lokaal geverifieerde contracten. Controleer gegenereerde schema's, initialisatie, transport, accountstatus, meerdere limit IDs, usedPercent, windowDurationMins en resetsAt. Gebruik uitsluitend ondersteunde authenticatie. Controleer of gegevens actueel zijn zonder modelturn.

## B. Lokale Codex-sessiemetadata
Onderzoek alleen noodzakelijke metadata en eventuele rate-limit events. Bestandslocaties en formaten kunnen veranderen. Lees geen gespreksinhoud voor monitoring en kopieer geen logs. Lokale tokenstatistieken zijn geen exacte accountquota en missen activiteit op andere apparaten. Gebruik eventueel als aanvullende historie, niet als vervanging voor actuele accountmetingen.

## C. Officieel dashboard
https://chatgpt.com/codex/settings/usage
Gebruik voor handmatige referentiemetingen. Geen browserautomatisering, cookies of ongedocumenteerde endpoints in de PoC. Controleer of dashboard en provider dezelfde limietcategorie en meetperiode tonen.

## D. ChatGPT buiten Codex
Nog geen bevestigde ondersteunde bron voor alle abonnementsquota. OpenAI API usage/billing betreft een andere dienst en is geen alternatief voor deze metingen.

## Besluitcriteria
Ondersteunde bron, actualiteit, correcte vensteridentificatie, geen modelverbruik, veilige authenticatie, foutafhandeling en onderhoudbaarheid. Documenteer per bron versie, datum, bewijs, beperkingen en besluit. Geen bron is in dit pakket live getest.
