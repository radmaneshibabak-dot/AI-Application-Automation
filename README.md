# KI-gestütztes Bewerbungsmanagement

**Vier spezialisierte KI-Agenten in ChatGPT begleiten eine Bewerbung von der Stellenrecherche bis zum geprüften Versand.** Eine zentrale Steuerung legt für jeden Lauf fest, welche Schritte erlaubt sind. Google Sheets hält fest, welche Stelle geprüft wurde, welche Unterlagen vorliegen und ob eine Übermittlung bestätigt ist.

Das Projekt entstand für den persönlichen Bewerbungsprozess. Im Mittelpunkt stehen drei praktische Fragen. Wurde die Stelle schon bearbeitet? Welche Anforderungen lassen sich belegen? Darf genau diese Fassung der Unterlagen an den vorgesehenen Empfänger gehen?

[Technische Dokumentation](Technik.md) · [Rechenbeispiel und Prüffälle](Beispiel.md) · [Ablaufsteuerung](00-Steuerung.md)

## Architektur

![ChatGPT steuert vier Agenten. Google Drive liefert Nachweise, Google Sheets hält den Status fest. Bei offenen Fragen pausiert der Vorgang. Nur eine gültige Freigabe erlaubt den Versand.](Architektur.png)

Durchgezogene Pfeile zeigen den Ablauf und seine Entscheidungen. Gestrichelte Pfeile zeigen ausgewählte Datenzugriffe im Echtbetrieb. Das Diagramm lässt sich über die [Graphviz-Quelldatei](Architektur.dot) bearbeiten.

## Vom Stellenangebot zur Bewerbung

| Anonymisierte Originalanweisung | Aufgabe | Ergebnis |
| --- | --- | --- |
| [01 · Stellensuche](01-Stellensuche.md) | Originalanzeige mit Suchprofil, Register und bisheriger Korrespondenz abgleichen | Geprüfte Stelle mit Referenz und Historie |
| [02 · Kompetenzmatching](02-Matching.md) | Muss-Kriterien prüfen und sieben Kategorien gewichten | Bewertung mit Begründung und offenen Fragen |
| [03 · Unterlagen](03-Unterlagen.md) | Belege auswählen, doppelte Nachweise entfernen und PDFs prüfen | Versioniertes Bewerbungspaket mit Prüfprotokoll |
| [04 · Freigabe und Versand](04-Versand.md) | Auftrag, Empfänger, Kanal und Paketversion abgleichen | Bestätigter Versand oder dokumentierter Grund für die Pause |

## Eine Entscheidung im Detail

Eine fiktive Stelle erreicht **92 von 100 Punkten**. Der Arbeitgeber verlangt einen bestimmten Nachweis. Ob eine vorliegende Alternative anerkannt wird, ist offen. Agent 2 gibt die Stelle zur manuellen Prüfung zurück. Die Unterlagenerstellung wartet, bis die Frage geklärt ist. [Berechnung ansehen](Beispiel.md)

## Umfang dieser Veröffentlichung

Dieses Repository dokumentiert eine private ChatGPT-Konfiguration. Es enthält die anonymisierten Anweisungstexte, eine technische Beschreibung und synthetische Beispiele. Die Agenten sind Rollen innerhalb eines gesteuerten Ablaufs. Die Dateien allein starten keine Dienste und erteilen keine Versandfreigabe.

Private Profile, Originalunterlagen, Konten, ausführbare Hilfsskripte, angebundene Tabellen und Zeitpläne sind nicht Bestandteil der Veröffentlichung.
