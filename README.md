# nicolascloud Security Suite

Hier werden geprüfte portable Versionen der nicolascloud Security Suite für Windows x64 mit den zugehörigen Prüfsummen veröffentlicht. Der Quellcode wird separat verwaltet.

[Zu den veröffentlichten Versionen](https://github.com/xNicolas99/security-suite-releases/releases)

Falls die Liste leer ist, steht noch kein öffentlicher Download bereit. Die Suite wird manuell aktualisiert.

## Manuelles Update unter Windows

1. Lade aus derselben Version die Dateien `nicolascloud-security-suite.exe` und `nicolascloud-security-suite.exe.sha256` in einen separaten Ordner herunter.
2. Öffne dort PowerShell und prüfe die EXE mit den folgenden Befehlen. Bei einer Abweichung die Datei nicht starten.
3. Beende die bisherige Suite vollständig. Sichere den bisherigen Programmordner und ersetze darin nur die EXE. Behalte deine Daten und Einstellungen.
4. Starte die neue EXE und kontrolliere die angezeigte Versionsnummer.

```powershell
$expected = ((Get-Content -Raw -LiteralPath .\nicolascloud-security-suite.exe.sha256).Trim() -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath .\nicolascloud-security-suite.exe -Algorithm SHA256).Hash
if ($expected -notmatch '^[0-9a-f]{64}$' -or $actual -ne $expected) {
    throw 'Die Prüfsumme stimmt nicht überein.'
}
'Die SHA-256-Prüfsumme stimmt überein.'
```
