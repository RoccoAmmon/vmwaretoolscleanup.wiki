# FAQ

## Warum sind manche Einträge grün markiert und deaktiviert?

Das sind erkannte **Hyper-V-Komponenten** (`vmms`, `vmbus`, `storvsp`, `vmic*`,
`Hyper-V`, …). Sie werden über `$HyperVProtected` geschützt, damit die
Virtualisierungsplattform nicht beschädigt wird. Sie sind absichtlich nicht
auswählbar.

## Muss ich VMware Tools vorher deinstallieren?

Ja, idealerweise. Dieser Cleanup entfernt ausschließlich **Restbestände**, die
nach einer Deinstallation übrig bleiben. Die eigentliche Deinstallation sollte
über *„Programme und Features“* oder den VMware-Installer erfolgen.

## Wie löscht das Tool geschützte Dateien/Registry/Enum-Keys?

Über **Besitzübernahme** (Take-Ownership): Zuerst wird `SeTakeOwnershipPrivilege`
aktiviert, dann werden Besitz und Zugriffsrechte per `takeown`/`icacls` (Dateien)
bzw. über die Registry-API auf Administratoren umgestellt. Erst danach wird gelöscht.

## Läuft das Tool unter Windows Client oder nur auf Servern?

Das Skript läuft unter Windows Client und Server. In den Kopfzeilen sind die
Server-Versionen 2016/2019/2022 explizit getestet, die Offline-Abdeckung gilt
jedoch für alle modernen Builds.

## Warum ist nach der Bereinigung ein Neustart nötig?

Bestimmte Dateien (z. B. von `WmiPrvSE` geladene DLLs) und Ghost-Geräte im
Geräte-Manager werden erst beim nächsten Boot endgültig entfernt. Das Skript
merkt gesperrte Dateien über `PendingFileRenameOperations` für den Neustart vor.

## Wie sicher ist die Bereinigung?

Die Bereinigung ist **irreversibel**. Es gibt bewusst **keinen** „Rückgängig“-
Mechanismus. Sichere daher im Zweifel vorher einen Wiederherstellungspunkt,
Snapshot oder ein VM-Backup.

## Wo finde ich das Log?

Auf dem Desktop des ausführenden Benutzers:

```
VMware_Cleanup_yyyyMMdd_HHmmss.log
```

## Was bedeutet „Status: Nicht vorhanden“ bei Geräten?

Damit sind **Ghost-Geräte** gemeint: Geräte, deren Hardware nicht mehr
eingecheckt/angeschlossen ist, deren Geräte-Eintrag (Enum-Key) aber noch in der
Registry existiert. Genau solche Funde sind typisch nach einer VMware-zu-Hyper-V-Migration.