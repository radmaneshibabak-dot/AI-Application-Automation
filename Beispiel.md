# Fallbeispiel · Datenqualität im Einkauf

[Projektübersicht](README.md) · [Matching-Regeln](02-Matching.md)

Alle Angaben sind erfunden. Die Werte für die Erfüllung sind vorgegebene Beispielwerte. Dieser Fall lässt sich ohne Kontozugriff oder Versand nachvollziehen.

## Ausgangslage

Die fiktive Anzeige DEMO-01 verlangt Erfahrung mit Datenprüfungen, Berichten und Tabellenkalkulation. Ein bestimmter Fortbildungsnachweis ist Pflicht. Das Beispielprofil enthält einen vergleichbaren Abschluss. Die Anzeige lässt offen, ob er anerkannt wird.

## Berechnung

Je Kategorie gilt **Punkte = Gewicht × Erfüllung / 100**.

| Kategorie | Gewicht | Erfüllung | Punkte |
| --- | ---: | ---: | ---: |
| Fachkenntnisse | 30 | 90 % | 27 |
| Berufserfahrung | 25 | 100 % | 25 |
| Software | 15 | 80 % | 12 |
| Gehalt | 10 | 100 % | 10 |
| Arbeitsbedingungen und Homeoffice | 10 | 90 % | 9 |
| Pendelaufwand | 5 | 80 % | 4 |
| Entwicklungsmöglichkeiten | 5 | 100 % | 5 |
| **Summe** | **100** | | **92** |

**Entscheidung** · Manuelle Prüfung. Die Anerkennung des Abschlusses ist offen. Wird die Gleichwertigkeit bestätigt, kann die Vorbereitung mit hoher Priorität beginnen. Wird sie ausdrücklich ausgeschlossen, entfällt die Bewerbung. Beide Entscheidungen sind unabhängig von der Versandfreigabe.

**Variante ohne Gehaltsangabe** · Es bleiben 82 Punkte bei 90 bewertbaren Gewichtspunkten. Der vorläufige Wert beträgt 82 / 90 × 100 = 91,11 Punkte bei 90 % Abdeckung. Die ungeklärte Pflichtanforderung bleibt entscheidend.

## Weitere Prüffälle

Die Zeilen sind voneinander unabhängige Szenarien. Sie beschreiben erwartetes Verhalten, keine ausgeführten Integrationstests.

| Ausgangslage | Erwartetes Verhalten |
| --- | --- |
| Zwei Jobbörsen verweisen auf dieselbe Referenz beim Arbeitgeber. | Agent 1 führt beide Treffer zusammen. |
| Der Zugriff auf die bisherige Korrespondenz fehlt. | Agent 1 kennzeichnet die Historie als ungeklärt. |
| Derselbe Nachweis liegt unter zwei Dateinamen vor. | Agent 3 übernimmt ihn nach Prüfung einmal ins Paket. |
| Nach der Einzelfreigabe wurde das Anschreiben ersetzt. | Agent 4 prüft die Bindung der Freigabe erneut und hält die neue Fassung bis zur gültigen Autorisierung zurück. |
| Das Portal reagiert nach dem Absenden nicht mehr. | Die Steuerung stoppt weitere Sendungen. Zuerst wird geklärt, ob die Bewerbung eingegangen ist. |
