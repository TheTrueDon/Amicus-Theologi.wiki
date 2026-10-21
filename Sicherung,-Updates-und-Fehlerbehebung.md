# Sicherung, Updates und Fehlerbehebung

## Vollständige Sicherung erstellen

1. **Datensicherung** öffnen.
2. **Vollständige Sicherung herunterladen** wählen.
3. Die erzeugte ZIP-Datei an einen externen Speicherort kopieren.

Die Sicherung enthält die lokale SQLite-Datenbank mit installierten Texten, Wortdaten, Lexika, Notizen, Projekten und Einstellungen. Der im Browser separat gespeicherte Verlauf zuletzt besuchter Bibelstellen ist nicht Teil des ZIP-Backups. Bewahre Sicherungen nicht nur im Amicus-Datenordner auf.

## Wiederherstellen

1. Im Bereich **Datensicherung** die ZIP-Datei auswählen.
2. Die Sicherheitsbestätigungen durchführen.
3. Die Prüfung von Struktur, Prüfsumme und Datenbankintegrität abwarten.
4. Das Programm vollständig beenden und erneut starten, damit der gesicherte Stand aktiviert wird.

Solange eine Rücksicherung nur vorbereitet ist, kann sie im selben Dialog noch abgebrochen werden. Vor dem Ersetzen des bisherigen Datenstands legt Amicus eine zusätzliche Sicherung an.

## Datenbank prüfen

Unter **Datensicherung → Datenbank prüfen** siehst du Bestände zu importierten Versen, Tokens, Lexikoneinträgen und Projekten sowie das Ergebnis der SQLite-Integritätsprüfung.

## Updates

- **Quellcode-Version:** Programm beenden, neue Version in einen eigenen Ordner entpacken und starten.
- **Windows-Installer:** Den neuen Setup-Assistenten ausführen.
- **Ubuntu-Paket:** Das aktuelle DEB über die Anwendungsverwaltung installieren.

Bei normalen Updates bleiben die Benutzerdaten getrennt von den Programmdateien. Unter Windows liegen sie gewöhnlich in %LOCALAPPDATA%\AmicusTheologi\. Sichere die Daten trotzdem vor größeren Änderungen.

## Werksreset und Deinstallation

**Einstellungen → Alle Daten löschen und zurücksetzen** entfernt nach doppelter Bestätigung installierte Texte, Wörterbücher, Wortdaten, Notizen und Einstellungen. Das ist ohne vorherige Sicherung nicht rückgängig zu machen.

Die vollständige Deinstallation unter Windows oder Ubuntu entfernt ebenfalls die lokale Datenbank, Textmodule, Lexika, Notizen und interne Sicherungen. Exportiere deshalb vor Werksreset oder Deinstallation eine vollständige Sicherung auf ein externes Medium.

## Häufige Probleme

| Problem | Was du prüfen kannst |
|---|---|
| Leerer Bibeltext | Ein Textmodul installieren und prüfen, ob Buch und Kapitel darin vorhanden sind. |
| Suche findet nichts | Schreibweise, aktive Textausgabe, Buchfilter und Korpusumfang prüfen. |
| Griechisch/hebräisch nicht anklickbar | Das Modul enthält eventuell keine passende Wortannotation. Ein annotiertes Korpus installieren. |
| Analyse zeigt nur einen Code | Originalcode ist im Datensatz vorhanden, aber sein Codeschema wird möglicherweise nicht vollständig übersetzt. |
| Lexikon ist leer | Lexikonmodul installieren; Lemma- oder Strong-Kennung muss zum Text passen. |
| Quelleninstallation scheitert | Internetverbindung, Speicherplatz und genaue Fehlermeldung prüfen. Onlinequellen können ihr Format ändern. |
| Oberfläche öffnet sich nicht | Bei Installationen den Launcher erneut öffnen. Bei Quellcode-Version den Konsolentext auf fehlende Abhängigkeiten, Portkonflikte oder Firewall-Meldungen prüfen. |
| Notizen fehlen nach Update | Erst **Datenbank prüfen** und den verwendeten Datenordner kontrollieren. Nicht vorschnell zurücksetzen oder erneut importieren. Wenn nötig, eine vollständige Sicherung wiederherstellen. |

Amicus läuft lokal ohne Benutzerkonto. Bibliotheksinhalte müssen jedoch separat installiert werden. Für weitere technische Hinweise siehe das [Benutzerhandbuch](https://github.com/TheTrueDon/Amicus-Theologi/blob/main/HANDBUCH_OFFLINE.html).

Weiter: [[Eigene Daten importieren und Glossar]]