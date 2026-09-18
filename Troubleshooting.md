# Troubleshooting

## Der UAC-Prompt erscheint nicht / keine Adminrechte

- Das Skript prüft beim Start seine Rechte und ruft sich selbst per `Start-Process
  -Verb RunAs` neu auf. Ist diese Eskalation blockiert (Gruppenrichtlinie),
  starte PowerShell manuell **als Administrator** und führe das Skript dort aus.

## „Verzeichnis konnte nicht entfernt werden“

Häufigste Ursachen:

- Dateien werden von Systemprozessen geladen (z. B. `WmiPrvSE` mit
  `vmStatsProvider.dll`). Das Skript beendet solche Prozesse, Windows startet
  sie bei Bedarf automatisch neu.
- Verbleibende gesperrte Dateien werden über `PendingFileRenameOperations`
  für den **nächsten Neustart** vorgemerkt. → System neu starten und prüfen,
  ob die Pfade danach verschwunden sind.

## Ghost-Geräte erscheinen weiterhin im Geräte-Manager

- Öffne den Geräte-Manager und aktiviere **„Ansicht → Ausgeblendete Geräte“**.
- Wurden die Enum-Keys bereits entfernt, verschwinden die Einträge spätestens
  nach einem **Neustart** definitiv.
- Prüfe im Log, ob die Geräte-Einträge („Gerät“) tatsächlich gelöscht wurden.

## `pnputil`-Meldungen unter Server 2016/2019

`pnputil /remove-device` existiert erst ab Build 19041. Unter älteren Systemen
springt das Skript automatisch auf den **Registry-Weg mit Besitzübernahme** um.
Das Log enthält die Zeile:
„Geraete-Entfernung: … nicht verfuegbar – Registry-Weg mit Besitzuebernahme“.

## Bereinigung meldet Fehler, aber Komponenten sind schon weg

Manche Einträge liefern bereits identische Treffer aus mehreren Quellen
(Uninstall-Eintrag + Registry, Treiber-Paket + INF-Datei). Klickst du beide
Spalten an, kann der zweite Löschversuch ins Leere laufen – unkritisch. Das
Log zeigt bei „FEHLER“ den genauen Grund.

## Kein Log auf dem Desktop

- Das Log wird unter `%USERPROFILE%\Desktop` geschrieben. Wenn der Pfad
  umgeleitet (OneDrive) oder nicht beschreibbar ist, prüfe `$LogDir` und
  `$LogFile` am Skriptanfang und passe sie notfalls an.

## Sonstiges – Informationen sammeln

Für Support/Vorschläge beilegen:

1. Das generierte Log (`VMware_Cleanup_yyyyMMdd_HHmmss.log`)
2. `$PSVersionTable` (PowerShell-Version)
3. OS-Version und Build (`winver` / `Get-CimInstance Win32_OperatingSystem`)