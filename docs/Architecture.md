# Architectuur (voorstel)

Solution: ChatGPTUsageMonitor.slnx
- Core: domeinmodellen, providercontracten, drempel- en voorspellingslogica.
- Infrastructure: Codex App Server adapter, SQLite, instellingen.
- App: WPF, ViewModels, tray, notificaties, DI composition root.
- Poc: tijdelijke console-app voor bronvalidatie.
- Tests: xUnit, fake providers, TimeProvider, tijdelijke SQLite-database.

Afhankelijkheden: App -> Core/Infrastructure; Infrastructure -> Core; Core kent geen WPF of SQLite.

## Contract
```csharp
public interface IUsageProvider
{
    Task<UsageSnapshot> ReadAsync(CancellationToken cancellationToken);
}
```
UsageSnapshot: ObservedAtUtc, Source, Status, Windows, ErrorCode (geschoond).
UsageWindow: LimitId, WindowDurationMinutes?, UsedPercent?, ResetAtUtc?, MeasurementKind.
Status: Available, Partial, Unavailable, Stale. MeasurementKind: Measured, Estimated, Unknown.
Valideer percentages en vensteridentiteit. Bewaar ontbrekende waarden als null. Identificeer een reset via betrouwbare broninformatie, niet uitsluitend via een dalend percentage.

## Verwerking
Provider -> validatie -> opslag -> drempelcontrole -> ViewModel. Gebruik een single-flight poller met PeriodicTimer of gelijkwaardig; stop netjes bij afsluiten. Bewaar notificatiestatus per venster/reset/drempel zodat herstart geen dubbele meldingen veroorzaakt. Bij onbekende reset geen nieuwe notificatiecyclus gokken.

## Opslag
Snapshots (Id, ObservedAtUtc, Source, Status); Windows (SnapshotId, LimitId, DurationMinutes, UsedPercent, ResetAtUtc, MeasurementKind); AlertState (LimitId, WindowKey, Threshold, SentAtUtc). Gebruik migraties, transacties en parameterized queries. Geen ruwe protocolpayloads opslaan.

## UI
Dashboard met twee primaire kaarten indien bron deze vensters levert; overige vensters dynamisch. Historie, instellingen, bronstatus en laatste meettijd. Syncfusion alleen na licentiecontrole. Tray via passende Windows-integratie, geen afhankelijkheid van een open hoofdvenster.
