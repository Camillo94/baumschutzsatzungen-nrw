# Baumschutzsatzungen in NRW: Gebühren, Stammumfang und Bearbeitungszeiten (102 Städte)

Was kostet die Genehmigung, einen Baum zu fällen? Ab welchem Stammumfang ist ein Baum geschützt? Wie lange dauert der Antrag? Diese Tabelle vergleicht 92 Städte und Gemeinden in Nordrhein-Westfalen mit Baumschutzsatzung und zehn ohne.

Die Tabelle mit Erklärungen steht auf [www.baumratgeber.de/baumschutz/nrw/](https://www.baumratgeber.de/baumschutz/nrw/). Dort liegt immer der neueste Stand. Städte aus anderen Bundesländern enthält der [Baumschutz-Atlas Deutschland](https://www.baumratgeber.de/baumschutz/deutschland/).

## Einige Ergebnisse (Stand Dezember 2026)

- In Köln kostet die Genehmigung für einen Baum 233,20 Euro. Das ist die höchste veröffentlichte Gebühr.
- In 18 Städten ist die Genehmigung kostenlos. Bei 38 haben wir keinen veröffentlichten Betrag gefunden.
- 56 der 92 Städte schützen Bäume ab 80 Zentimetern Stammumfang. Die Spanne reicht von 60 bis 150 Zentimetern.
- In sieben Städten gilt der Antrag als genehmigt, wenn die Stadt nicht rechtzeitig entscheidet.

## Datei

`baumschutz-nrw.csv`: 102 Zeilen und eine Kopfzeile, UTF-8 mit BOM, Trennzeichen Semikolon, Dezimalzeichen Komma, Datum als JJJJ-MM-TT.

| Spalte | Bedeutung |
| --- | --- |
| Stadt | Name der Stadt oder Gemeinde |
| Baumschutzsatzung | ja oder nein. Bei „nein“ bleiben die Regelspalten leer |
| Seite | Erklärung der Regeln auf baumratgeber.de |
| Gebühr für einen Baum (Euro) | Gebühr bei Genehmigung, nur bei festem Betrag |
| Gebühr ist Untergrenze | ja, wenn die Stadt einen Mindestbetrag oder eine Spanne nennt |
| Art der Gebühr | fester Betrag, nach Zeitaufwand, kostenlos, kein Betrag veröffentlicht oder Anzeige statt Antrag |
| Gebühr laut Satzung oder Stadt | Einzelheiten, zum Beispiel Staffeln oder die Gebühr bei Ablehnung |
| Geschützt ab Stammumfang (cm) | allgemeine Schwelle für einstämmige Bäume. Für einzelne Arten können andere Werte gelten |
| Bearbeitungszeit laut Stadt | Angabe der Stadt oder der Satzung, sonst „keine Angabe“ |
| Genehmigt bei Fristablauf | ja, wenn die Genehmigung nach Ablauf der Frist als erteilt gilt |
| Ausnahme Abstand zum Gebäude (m) | Bäume näher am Gebäude sind ausgenommen |
| Ausnahme Grundstück unter (m²) | kleinere Grundstücke sind ausgenommen |
| Obstbäume ausgenommen | ja oder nein. Walnuss und Esskastanie sind oft trotzdem geschützt |
| Nadelbäume ausgenommen | ja oder nein. Einzelne Arten wie die Eibe können trotzdem geschützt sein |
| Satzung (amtliche Fassung) | Link zur Quelle der Stadt |
| Regeln geprüft am | Tag der letzten Prüfung |
| Bundesland | immer Nordrhein-Westfalen |
| Kreis | Kreis der Stadt, leer bei kreisfreien Städten und wo er noch nicht erfasst ist |
| Rechtsform | Satzung oder Verordnung |
| Zahl der Ersatzbäume | von uns eingeordnet: steigt mit dem Stammumfang, ein Ersatzbaum je Baum oder Einzelfall |

## Beispielzeilen

| Stadt | Gebühr (Euro) | Geschützt ab (cm) | Bearbeitungszeit laut Stadt | Geprüft am |
| --- | --- | --- | --- | --- |
| Köln | 233,20 | 80 | in der Regel bis zu acht Wochen | 2026-11-11 |
| Düsseldorf | 76 | 80 | meist ein bis zwei Wochen, höchstens vier | 2026-10-23 |
| Bochum | 100 | 80 | ca. acht Wochen | 2026-11-26 |
| Mülheim an der Ruhr | 92 | 60 | als Ziel der Behörde etwa sechs Wochen | 2026-11-06 |

## Herkunft

Die Werte stammen aus den amtlichen Satzungen, den Seiten der Städte und schriftlichen Auskünften der Ämter. Verantwortlich ist Cornelius Rohe, Baumratgeber, Düsseldorf. Jede Stadt wird etwa alle drei Monate erneut geprüft.

Die Tabelle ist keine Rechtsberatung. Verbindlich sind die Satzung und die Auskunft der jeweiligen Stadt.

## Nutzung und Quellenangabe

Die Daten stehen unter der Lizenz [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Sie dürfen sie mit Quellenangabe „baumratgeber.de“ und Link auf [www.baumratgeber.de/baumschutz/nrw/](https://www.baumratgeber.de/baumschutz/nrw/) frei verwenden, auch gewerblich.

Zitiervorschlag:

> Rohe, Cornelius (2026): Baumschutzsatzungen in NRW: Gebühren, Stammumfang und Bearbeitungszeiten. Baumratgeber, Düsseldorf. Stand 27.12.2026. https://www.baumratgeber.de/baumschutz/nrw/

## Fehler melden

Ist ein Wert veraltet oder falsch? Schreiben Sie bitte an kontakt@baumratgeber.de, am besten mit Link zur Quelle der Stadt.
