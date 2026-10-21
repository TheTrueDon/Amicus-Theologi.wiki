# Suchen und Wortanalysen

Amicus bietet eine Volltextsuche nach vorhandenen Textformen und eine getrennte morphologische Suche auf Basis installierter Wortannotationen. Die beiden Suchen beantworten unterschiedliche Fragen.

## Volltextsuche

Links den Suchausdruck eingeben und Enter oder die Lupe drücken. Ohne Filter werden alle importierten Verse durchsucht; optional kannst du eine Ausgabe oder ein Bibelbuch auswählen. Treffer nennen Bibelstelle, Ausgabe und Textausschnitt. Ein Klick öffnet den Vers.

Die Volltextsuche arbeitet mit ganzen Wörtern, nicht mit beliebigen Teilzeichenfolgen. Sie durchsucht die tatsächlich installierten Texte und berücksichtigt keine Lemmata oder Grammatik.

| Eingabe | Bedeutung | Beispiel |
|---|---|---|
| Gott | Wort suchen | Gott |
| +Gott Wort | Alle Wörter müssen im selben Vers stehen | +Gott Wort |
| ?Gnade Liebe | Mindestens eines der Wörter | ?Gnade Liebe |
| =im Anfang | Exakte Wortfolge | =im Anfang |
| anfang* | Wortanfang; Stern nur am Ende | anfang* |
| λόγος | Gespeicherte griechische Wortform | λόγος |

Du kannst statt Befehlszeichen auch den Suchmodus im Auswahlfeld setzen: **Alle Wörter**, **Genaue Wortfolge** oder **Eines der Wörter**. Die Präfixe =, + und ? überschreiben die Modusauswahl. Die Suche akzeptiert bis zu 16 Wörter.

## Morphologische Suche

Öffne den **Abfrageeditor** und klappe **Morphologie und Wortabstand** auf. Die Suche nutzt ausschließlich vorhandene Wortannotationen. Eine Wortbedingung kann folgende Felder verwenden:

| Kriterium | Bedeutung | Beispiel |
|---|---|---|
| Lemma | Lexikalische Grundform | εἰμί |
| Wortform | Exakt annotierte Textform | ἦν |
| Morphologie | Teilzeichenfolge eines Codes | V-IAI |
| Strong | Exakte Strong-Kennung | G1510 |

Beispiele:

- Alle annotierten Vorkommen von εἰμί: Lemma-Feld ausfüllen und **Morphologisch suchen** wählen.
- Bestimmte annotierte Formen suchen: Morphologie-Feld mit einem Code-Teil wie V-IAI füllen. Für Codes wie V-AAI muss das Schema des jeweiligen Moduls geprüft werden; Amicus übersetzt Begriffe wie „Aorist“ nicht automatisch in alle Codesysteme.

Mit **+ Wortbedingung** kannst du bis zu fünf Bedingungen verknüpfen. **UND** fordert alle Bedingungen in demselben annotierten Vers, **ODER** mindestens eine. Für UND kannst du Reihenfolge und maximalen Abstand setzen: Abstand 0 bedeutet direkt benachbarte Tokens. Jede Bedingung kann zusätzlich auf den Versanfang oder einen inklusiven Tokenpositionsbereich beschränkt werden. Positionen beginnen in jedem Vers bei 1.

Abfragen lassen sich mit ihrem Textmodul, Buchfilter, Bedingungen, Verknüpfung, Reihenfolge und Abstand speichern und später erneut laden.

## Wortanalyse öffnen

Rufe eine Stelle mit annotiertem griechischem oder hebräischem Text auf. Bewege den Mauszeiger über ein markiertes Wort für die Vorschau oder klicke es für die vollständige Analyse. Je nach Datensatz erscheinen Wortform, Lemma, Wortart, grammatische Merkmale, Originalcode, Strong-Nummer, Lexikoneinträge und eine Lemma-Konkordanz.

**Beispiel Joh 1,1:** Die Form ἦν ist im Beispiel dem Lemma εἰμί zugeordnet; eine mögliche Anzeige lautet Verb, Imperfekt, Aktiv, Indikativ, 3. Person Singular. Die Strong-Nummer ist G1510. Für λόγος kann der Datensatz etwa Substantiv, Nominativ, Singular, Maskulinum und Strong G3056 liefern. Maßgeblich sind immer die Daten des installierten Moduls.

Bei hebräischen Daten können Lemmata über Lexikoneinträge aus numerischen Kennungen aufgelöst werden. Zusammengesetzte Morphologiecodes können mehrere Bestandteile eines geschriebenen Wortes beschreiben. Hebräische Schrift wird von rechts nach links dargestellt.

## Wenn keine Treffer oder Analysen erscheinen

- Prüfe, ob das passende Modul installiert und im Filter ausgewählt ist.
- Suche nach der Textform, wie sie tatsächlich im Modul steht.
- Lemma- und Morphologiesuche funktionieren nur für annotierte Texte.
- Leere Lexikonfelder können bedeuten, dass kein passender Lexikoneintrag installiert ist.
- Codes bleiben sichtbar, wenn sie nicht sicher in verständliche Grammatik übersetzt werden können.

Weiter: [[Texte, Lexika und Module]] · [[Quellenstudium]]