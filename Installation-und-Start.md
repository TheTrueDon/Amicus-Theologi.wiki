# Installation und Start

Amicus arbeitet lokal auf dem Computer und zeigt seine Benutzeroberfläche im Browser an. Die Daten verlassen den Rechner beim normalen Lesen und Suchen nicht. Für den Download und die Installation zusätzlicher Quellen ist eine Internetverbindung erforderlich.

## Windows

**Installationsassistent:** Lade den Windows-Installer aus dem GitHub-Release herunter und führe ihn aus. Er richtet das Programm samt Startmenü-Eintrag ein; im Installer ist Python enthalten. Ein Windows-Installer wird als eigene Release-Datei bereitgestellt und ist nicht dasselbe wie das automatisch herunterladbare Quellcode-ZIP.

**Quellcode-Version:** ZIP entpacken und `start_windows.bat` starten. Dafür wird Python 3.10 oder neuer benötigt. Beim ersten Start können erforderliche Bibliotheken aus dem Internet installiert werden.

## Ubuntu

**Empfohlen:** Das 64-Bit-DEB für Ubuntu 24.04 oder eine neuere kompatible Ausgabe herunterladen, im Dateimanager öffnen und über das Ubuntu App Center installieren. Danach **Amicus Theologi** über das Anwendungsmenü starten. Python muss dafür nicht separat installiert werden.

Das veröffentlichte Paket wird für Ubuntu 24.04/amd64 gebaut. Ubuntu 22.04 und ARM64 benötigen einen passenden eigenen Build.

**Quellcode-Version:** Quellcode entpacken und im Terminal `bash start_linux.sh` ausführen. Optional erzeugt `bash install_linux_desktop.sh` eine Desktopverknüpfung.

## Programm starten und beenden

Bei den installierten Windows- und Ubuntu-Paketen öffnet sich ein kleines Steuerfenster. Über **Im Browser öffnen** gelangst du zur Oberfläche. Zum Beenden die Anwendung über das Steuerfenster schließen; den Browser-Tab allein zu schließen beendet den lokalen Prozess nicht zwingend.

## Beim ersten Start

- **Alle verfügbaren Quellen installieren** lädt lokale Pakete und installierbare Onlinequellen aus den Katalogen.
- Alternativ kannst du zunächst nur die kleinen Offline-Beispiele nutzen.
- Die Mini-Beispiele umfassen ausgewählte Stellen und sind nicht als vollständige oder zitierfähige Bibelausgabe gedacht.
- Bereits installierte Texte können offline gelesen und durchsucht werden.

> **Achtung bei Deinstallation:** Eine vollständige Deinstallation oder ein Werksreset entfernt lokale Texte, Lexika, Projekte und Notizen. Erstelle vorher eine vollständige Sicherung und speichere sie außerhalb des Amicus-Datenordners.

Weiter: [[Erste Schritte und Oberfläche]] · [[Sicherung, Updates und Fehlerbehebung]]