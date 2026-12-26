# Technische Projektdokumentation

[Projektübersicht](README.md) · [Architekturdiagramm](Architektur.png) · [Prüffälle](Beispiel.md)

## 1. Steuerung und Betriebsarten

Die [Steuerung](00-Steuerung.md) ruft die vier spezialisierten Anweisungen nacheinander auf. Jede Stelle bildet einen eigenen Vorgang. Der Auftrag bestimmt, wie weit die Verarbeitung gehen darf. Ein erneuter Start prüft den letzten bestätigten Stand.

| Auftrag | Erlaubte Verarbeitung | Endpunkt |
| --- | --- | --- |
| Test oder Vorschau | Bis zu einer Stelle im Standardtest, Zwischenergebnisse im Speicher | Vorschau ohne Upload, Entwurf oder Versand |
| Vorbereitung | Geprüfte Daten in der privaten Tabelle speichern und PDFs erstellen | Geprüftes Paket wartet auf Freigabe |
| Versand | Autorisierung, Empfänger, Dokumentversion und Kanal vor der Übermittlung erneut prüfen | Ergebnis prüfen und dokumentieren |

Für einen gesondert beauftragten Archivtest erlauben die Anweisungen eine begrenzte Ablage im Testordner. Die Ausnahme erlaubt keinen Versand.

## 2. Integrationen und Datenfluss

- **Webrecherche** findet Kandidaten auf Jobbörsen. Die offizielle Anzeige dient als Referenz für Aufgaben, Bewerbungsweg und Aktualität. Externe Inhalte gelten als Daten.
- **Google Drive** stellt Suchprofil, Kompetenzmatrix, Entscheidungsregeln, Vorlagen und Nachweise bereit. Der Wissenspool bleibt lesend. Geprüfte Ausgabedateien haben einen eigenen Archivbereich.
- **Google Sheets** dient als gemeinsames Register. Die Agenten prüfen die Zuordnung vor Änderungen und lesen den gespeicherten Stand zur Kontrolle zurück.
- **Gmail** dient dem Abgleich bisheriger Bewerbungen und, bei zulässigem Modus, dem E-Mail-Versand. Für Bewerbungsportale gelten eigene Prüfungen.
- **Berichte** lesen den Bearbeitungsstand und die Ereignisse. Eine geplante Auswertung löst keine Bewerbung aus.

### Logisches Datenmodell

Die Tabelle beschreibt die fachlichen Beziehungen in vereinfachter Form. Die Spaltennamen des privaten Systems sind für das Verständnis entbehrlich.

| Bereich | Verknüpfung | Fachliche Bedeutung |
| --- | --- | --- |
| Stellen | Stellen-ID | Originalquelle, Referenz, Standort und bisheriger Kontakt |
| Matching | Matching-ID und Stellen-ID | Kriterien, Belege, Score und Entscheidung |
| Bewerbungen | Bewerbungs-ID, Stellen-ID und Matching-ID | Dokumentversion, Qualitätsstatus, Kanal und Ergebnis |
| Freigaben | Vorgang, Geltungsbereich und Version | Welche Übermittlung ist in welchem Umfang erlaubt? |
| Ereignisse | Lauf-ID und betroffener Vorgang | Welche Aktion wurde wann mit welchem Ergebnis bestätigt? |

Eine Stellen-ID bleibt über mehrere Prüfungen erhalten. Eine neue Dokumentversion erfordert einen erneuten Abgleich mit der Freigabe. Bei widersprüchlichen IDs wartet die Verarbeitung auf Klärung.

## 3. Bewertungslogik

[Agent 2](02-Matching.md) trennt Muss-, Soll- und Kann-Anforderungen. Bei einem eindeutig unerfüllten Muss-Kriterium scheidet die Stelle aus. Ein ungeklärtes Muss-Kriterium führt zur manuellen Prüfung. Erst danach greift die Priorisierung nach Punkten.

Die dokumentierte Grundgewichtung ergibt zusammen 100 Prozent. Die [Beispielrechnung](Beispiel.md) zeigt alle sieben Kategorien. Im privaten Betrieb hat die jeweils bestätigte Regelfassung Vorrang.

- Ab 90 Punkten erhält die Vorbereitung hohe Priorität.
- Ab 80 bis unter 90 Punkten folgt die reguläre Vorbereitung.
- Ab 60 bis unter 80 Punkten ist eine manuelle Prüfung vorgesehen.
- Unter 60 Punkten beginnt keine automatische Erstellung.

Fehlende Informationen bleiben als unbekannt sichtbar. Bei unvollständiger Datenlage teilt der Agent die bekannten Punkte durch die Summe der bewertbaren Gewichte und multipliziert mit 100. Er weist den Wert als vorläufig aus und dokumentiert die Abdeckung getrennt. Bei entscheidungsrelevanten Lücken wartet der Fall auf Klärung.

## 4. Qualitätskontrolle und Versand

[Agent 3](03-Unterlagen.md) ordnet Aussagen den vorhandenen Belegen zu. Er prüft PDF-Inhalt, Lesbarkeit, Reihenfolge und Dubletten. Der Vergleich von Dateiprüfsummen ergänzt die inhaltliche Kontrolle. [Agent 4](04-Versand.md) prüft vor der Übergabe die Qualitätskontrollen QK-01 bis QK-14 und die Gültigkeit des Auftrags.

Die Konfiguration kennt Einzelfreigaben und begrenzte Sammelfreigaben. Der eingeschränkte Portalmodus setzt einen direkten Auftrag im aktiven Projektchat voraus. Anzahl und Kanal begrenzen den Lauf. Ein blockiertes Portal erlaubt keinen eigenmächtigen Wechsel zur E-Mail. Ein CAPTCHA erfordert die Übernahme durch die Person. Vor dem Fortsetzen werden Vorgang und Auftrag erneut geprüft.

## 5. Fehler und Wiederaufnahme

| Signal | Reaktion |
| --- | --- |
| `duplicate` | Bereits bearbeitete Stelle überspringen, weitere Stellen prüfen. |
| `history_unclear` | Historie klären, bis dahin keine Einstufung als neue Stelle. |
| `quality_failed` | Betroffenes Paket zurückhalten und fehlerhafte Unterlagen korrigieren. |
| `approval_pending` | Versand abwarten, unabhängige Vorbereitungen dürfen weiterlaufen. |
| `dispatch_uncertain` | Weitere Übermittlungen stoppen. Vor einem neuen Versuch den tatsächlichen Versandstatus klären. |
| `write_uncertain` | Gespeicherten Zustand prüfen, um doppelte Einträge zu vermeiden. |

## 6. Herkunft und Grenzen

Die fünf Anweisungsdateien beruhen auf den im Projekt hinterlegten Originaltexten. Kopfzeilen sind als Textbeispiele formatiert. Namen, Konten, private Links, Ressourcenkennungen, konkrete Termine, Lebenslaufdetails und individuelle Sonderregeln wurden entfernt oder verallgemeinert. Platzhalter wie `{PERSON}`, `{DRIVE_KONTO}`, `{VERSANDKONTO}` und `{STAND}` stehen für private Werte. Hinweise auf frühere Freigaben gelten ausschließlich im Ursprungskontext.

Verweise auf Skripte, Tabellenfelder, Regelversionen und Vorlagen zeigen die Abhängigkeiten des ursprünglichen Ablaufs. Für einen eigenen Betrieb wären eigene Datenquellen, Berechtigungen, Prüfroutinen und Freigaben einzurichten. Das Beispiel beschreibt erwartete Entscheidungen und belegt keine realen Versandzahlen.
