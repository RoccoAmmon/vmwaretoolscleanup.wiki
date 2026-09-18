# Funktionsweise

Das Tool entfernt VMware-Tools-Reste in einer festgelegten Reihenfolge und
verwendet für jede Komponentenart eine **mehrstufige Löschkaskade**.

## Übersicht der Komponenten

| Typ | Was gesucht wird |
|---|---|
| Dienst | `VMTools`, `VGAuthService`, `vmvss`, `VMwareCAF*`, `vmusbarbitrator`, `vm3dservice`, `GISvc`, … |
| Registry | `HKLM:\SOFTWARE\VMware, Inc.`, Installer-`Products`, Uninstall-Einträge |
| Datei | `C:\Program Files\VMware`, `Common Files\VMware`, `ProgramData\VMware` |
| Programm | Uninstall-Einträge mit „VMware“ im DisplayName inkl. MSI-Resten (`Products`, `Features`, `UserData`) |
| Treiber | `pnputil /enum-drivers` (sprachunabhängig DE/EN) mit Anbieter „VMware“ + INF-Fallback in `C:\Windows\INF` |
| Gerät | `Get-PnpDevice` + Rekursiver Enum-Registry-Scan (fängt alle Ghost-Geräte) |

## Geräte-Entfernung (Kaskade)

Pro Gerät werden nacheinander folgende Wege versucht, bis einer greift:

1. **`pnputil /remove-device`** – nur ab Windows-Build 19041 (Server 2022);
   Server 2016/2019 kennen den Schalter nicht.
2. **`Disable-PnpDevice`** – deaktiviert noch vorhandene Geräte, damit der
   Enum-Key freigegeben wird.
3. **Enum-Registry-Key löschen** – für Ghost-Geräte und Server 2016/2019.
   Die Keys unter `HKLM\SYSTEM\CurrentControlSet\Enum` gehören
   SYSTEM/TrustedInstaller; deshalb wird per `SeTakeOwnershipPrivilege`
   rekursiv der Besitz übernommen und anschließend der Baum gelöscht.
4. **`reg delete /f`** – letzter Fallback.

## Datei-Entfernung (Kaskade)

1. **`Remove-Item`** – normaler Löschversuch.
2. **`takeown` + `icacls`** – Besitzübernahme per SID (sprachunabhängig,
   S-1-5-32-544 = Administratoren, S-1-5-18 = SYSTEM), danach erneut löschen.
3. **Prozesse beenden** – Prozesse, die DLLs aus dem Zielpfad geladen haben
   (z. B. `WmiPrvSE` mit `vmStatsProvider.dll`). Erfordert `SeDebugPrivilege`.
4. **Datei für Datei** – tiefste Pfade zuerst, jeweils mit Besitzübernahme.
5. **`PendingFileRenameOperations`** – verbleibende gesperrte Dateien werden
   zum Löschen beim nächsten Neustart vorgemerkt.

## Treiber-Entfernung

- **Treiberspeicher:** `pnputil /delete-driver <oem*.inf> /uninstall /force`
- **Direkte INF-Dateien** (z. B. aus `C:\Windows\INF`):
  Besitz per `takeown`, Vollzugriff per `icacls`, dann `del /f` bzw. `Remove-Item`.

## Schutzmechanismen

Hyper-V / Microsoft-Virtualisierungskomponenten (`vmms`, `vmcompute`,
`vmbus`, `storvsp`, `vmic*`, …) werden über `$HyperVProtected` erkannt, in der
GUI **grün markiert** und können **nicht ausgewählt** werden. Dieser Schutz
verhindert versehentliche Schäden an der Virtualisierungsplattform.

## Privilegien

Vor der Bereinigung aktiviert das Skript folgende Token-Privilegien:

- `SeTakeOwnershipPrivilege` – Besitzübernahme geschützter Registry-Keys
- `SeRestorePrivilege` / `SeBackupPrivilege` – Zugriff auf geschützte Pfade
- `SeDebugPrivilege` – Prozess-Modul-Analyse für Systemprozesse (WmiPrvSE)