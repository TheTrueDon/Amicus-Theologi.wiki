# Eigene Daten importieren und Glossar

Importiere nur Daten, die du selbst erstellt hast oder deren Lizenz die Nutzung und Weiterverarbeitung erlaubt. Verwende UTF-8-kodierte CSV/TSV-Dateien. Prüfe nach dem Import, ob Referenzen, Tokenreihenfolge und Zeichen korrekt dargestellt werden.

## Bibeltexte als TSV

Pflichtspalten:

| Spalte | Inhalt | Beispiel |
|---|---|---|
| book | Buchkürzel | Joh |
| chapter | Kapitelnummer | 1 |
| verse | Versnummer | 1 |
| text | Versinhalt | Im Anfang war das Wort … |

Beispielzeile: Joh · 1 · 1 · Im Anfang war das Wort …

## Wortannotation als TSV

| Spalte | Inhalt |
|---|---|
| book, chapter, verse | Referenz zum Vers |
| position | Tokenposition ab 1 in jedem Vers |
| surface | Wortform, wie sie im Text vorkommt |
| lemma | Lexikalische Grundform |
| morph | Morphologiecode oder Merkmalsangabe |
| strong | optionale Strong-Kennung |

Text und Wortannotation müssen zur gleichen Ausgabe, Referenzzählung und Wortfolge passen. Ein Import erstellt keine Annotationen automatisch.

## Lexikon als TSV

Pflichtfelder sind lemma und definition. Optional kannst du strong, gloss und reference ergänzen. Strong-Kennungen können für biblische Lemmata hilfreich sein, sind aber für lateinische Quellen nicht nötig.

| lemma | strong | gloss | definition |
|---|---|---|---|
| λόγος | G3056 | Wort | Wort, Rede, Aussage |

## Textkritische Varianten

Felder: book, chapter, verse, reading, witness, source und license. Trage nur tatsächlich belegte Lesarten ein und dokumentiere den Textzeugen, die Herkunft und die Rechte nachvollziehbar.

## Außerbiblische Quellen importieren

Im Quellenstudium den **Importassistenten** öffnen. Für ein Textmodul Titel, Autor, Sprache, Edition, Lizenz und bibliographische Herkunft angeben. Unterstützte Textformate:

- **CSV/TSV:** Spalten ref und text.
- **JSON:** Liste sections mit Referenz und Text.
- **TEI-P5:** Der Textkörper wird eingelesen. Bei komplexen Apparaten können Informationen bei der Umwandlung verloren gehen; Referenzen und Abschnittsgrenzen nach dem Import prüfen.

Wortannotationen verwenden ref, position, surface, lemma und morph; strong ist optional. Positionen beginnen bei 1 und müssen exakt zur Reihenfolge und Schreibweise des importierten Textes passen. Für Lexika sind lemma und definition Pflicht; gloss, strong und reference sind optional.

## Fachbegriffe

| Begriff | Erklärung |
|---|---|
| Lemma | Lexikalische Grundform eines Wortes, etwa εἰμί zu ἦν. |
| Morphologie | Grammatische Merkmale wie Kasus, Tempus, Genus oder Person. |
| Strong-Nummer | Indexkennung, die in bestimmten Bibellexika verwendet wird. |
| Token | Einzelnes annotiertes Wort im Vers oder Quellenabschnitt. |
| Konkordanz | Verzeichnis der Belegstellen eines Wortes oder Lemmas. |
| Textzeuge | Handschrift oder andere Quelle, die eine Lesart belegt. |
| Synopse | Parallelansicht verwandter Evangelientexte. |
| OSIS / SWORD | Standards beziehungsweise Modulsystem für digital strukturierte Bibeltexte. |
| SQLite | Lokale Datenbank für installierte Daten und Studien. |

Zurück zur [[Home]] · Vollständige Details im [Benutzerhandbuch](https://github.com/TheTrueDon/Amicus-Theologi/blob/main/HANDBUCH_OFFLINE.html).