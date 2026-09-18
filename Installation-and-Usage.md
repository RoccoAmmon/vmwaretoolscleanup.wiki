# Installation & Nutzung

## Voraussetzungen

- Windows PowerShell **5.1 oder höher** (Standard auf allen modernen Windows-Systemen)
- **Administratorrechte** – das Skript fordert diese automatisch per UAC an
- Für die schnellste Geräte-Entfernung (`pnputil /remove-device`): Windows-Build **≥ 19041**
  (Windows Server 2022, Windows 10 2004 und neuer)

> Auf Windows Server 2016/2019 wird automatisch auf den Registry-Weg mit
> Besitzübernahme umgestellt – funktioniert ebenfalls, nur etwas gründlicher.

## Installation

1. Repository klonen:

   ```powershell
   git clone https://github.com/RoccoAmmon/vmwaretoolscleanup.git
   cd vmwaretoolscleanup
   ```

2. Keine Installation nötig – das Skript ist direkt ausführbar.

## Nutzung

```powershell
.\VMware_Cleanup_GUI.ps1
```

### Ablauf

1. **UAC-Prompt:** Das Skript startet sich als Administrator neu.
2. **Automatische Suche:** Alle VMware-Komponenten werden analysiert
   (Dienste, Registry, Dateien, Programme, Treiber, Geräte).
3. **Auswahl:** Die Ergebnisliste erscheint in der GUI.
   - Nicht geschützte Komponenten sind **standardmäßig angehakt**.
   - Hyper-V-Komponenten sind **grün markiert** und können **nicht** ausgewählt werden.
4. **Bereinigung:** Klick auf **„Ausgewählte löschen“**.
5. **Zusammenfassung:** Am Ende erscheint ein Dialog mit gelöschten/fehlerhaften Einträgen.
6. **Neustart:** Erforderlich, damit Windows entfernte Ghost-Geräte endgültig austrägt.

## Logging

Jeder Lauf erzeugt ein Log auf dem Desktop:

```
VMware_Cleanup_yyyyMMdd_HHmmss.log
```

Das Log enthält alle gefundenen Komponenten, jeden Löschversuch und dessen Ergebnis.
Für Support-Anfragen ist dieses Log die wichtigste Informationsquelle.

## Konfiguration

Die Such-Patterns werden über Variablen am Skriptanfang gesteuert:

| Variable | Zweck |
|---|---|
| `$HyperVProtected` | Muster, die niemals gelöscht werden dürfen (Hyper-V-Schutz) |
| `$VMwareServicePatterns` | Zu suchende Dienstnamen |
| `$VMwareRegistryPaths` | Zu durchsuchende Registry-Roots |
| `$VMwareDirectories` | Zu durchsuchende Programm-Ordner |
| `$vmwareDevicePatterns` | Gerätename-Muster für PnP-Suche |

Diese Listen lassen sich an eigene Umgebungen anpassen. **Vorsicht:** Der
Hyper-V-Schutz (`$HyperVProtected`) sollte nur geändert werden, wenn du genau
weißt, was du tust.