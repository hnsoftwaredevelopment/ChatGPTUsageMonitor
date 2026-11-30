# Requirements

| ID | Prioriteit | Requirement / acceptatiecriterium |
|---|---|---|
| FR-01 | Must | Toon de gemeten resterende percentages voor beschikbare 5-uurs- en weekvensters, met bron en meettijd. |
| FR-02 | Must | Toon resetdatum en countdown indien geleverd; onbekend blijft onbekend. |
| FR-03 | Must | Ververs standaard iedere 60 seconden, configureerbaar na PoC; geen overlappende requests. |
| FR-04 | Must | Waarschuw bij overschrijding van 70, 85 en 95% verbruik; per drempel en venster eenmaal, opnieuw na bevestigde reset. |
| FR-05 | Must | Toon laatste succesvolle meting bij verbindingsverlies, expliciet als verouderd. |
| FR-06 | Must | System tray met openen, verversen en afsluiten; sluiten naar tray configureerbaar. |
| FR-07 | Must | Bewaar meetwaarden lokaal in SQLite; standaard bewaartermijn 90 dagen, configureerbaar. |
| FR-08 | Should | Optioneel automatisch starten met Windows, standaard uit. |
| FR-09 | Should | Grafieken per venster, dag, week en maand; geen optelling van percentages over resets. |
| FR-10 | Should | CSV/Excel-export van geselecteerde periode zonder gevoelige data. |
| FR-11 | Could | Voorspel limietbereik op basis van recente meetpunten binnen hetzelfde venster; toon onzekerheid. |
| FR-12 | Research | Verbruik per taak, model, project en sessie; alleen exacte toerekening indien bron dit ondersteunt. |
| FR-13 | Research | Overige ChatGPT-limieten en meerdere computers; geen dubbeltelling van accountmetingen. |

## Niet-functioneel
- Geen modelaanroepen voor reguliere polling; controleer dit in PoC.
- Geen opslag van secrets of gespreksinhoud; lokale data onder LocalApplicationData.
- UI blijft responsief bij timeouts; één actieve poll, exponentiële backoff bij fouten (maximaal 15 minuten).
- Stale-indicatie na twee gemiste intervallen; bij start zonder meting: onbekend.
- Ondersteun verschillende limietvensters en accounttypen zonder vaste quota in code.
- Testbare services, nullable enabled, UTC-opslag, Nederlandse UI.
- Voorgestelde prestatiegrens: idle CPU gemiddeld < 1% gedurende 10 minuten op de testlaptop; meet geheugen en rapporteer baseline.
