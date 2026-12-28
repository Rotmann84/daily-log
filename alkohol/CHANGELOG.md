# Versionshistorie

## v3.2.2
- Die App berechnet Kalender, Serien, Monatsdiagramm und Statistik nur für die sichtbare Ansicht.
- Beide Tracker verwenden ihre sortierten Datumslisten bis zur nächsten Änderung erneut. Der Kalender nutzt gemeinsame Datumsformatierer.
- Doppelte und ungenutzte CSS-Regeln entfernt.

## v3.2.1
- Das Plus und die Jahresauswahl haben in beiden Statistiken dieselbe Feld- und Schriftgröße.

## v3.2.0
- Das Plus am Zeitraum schaltet das nächste Kalenderjahr einmal pro Jahr für beide Tracker frei. Beim Öffnen und am Jahreswechsel ist das aktuelle Jahr ausgewählt.
- Maximalquote und Jahresbudget verwenden dieselbe Kalenderberechnung für 365 und 366 Tage.

## v3.1.0
- Gründe lassen sich ausschließlich über das Zahnrad der Startseite verwalten. Der Direktzugang bei „Alkohol – Ja“ entfällt.
- Stift und Mülleimer ermöglichen das Umbenennen und Löschen einzelner Gründe. Bisherige Einträge behalten ihre ursprüngliche Bezeichnung.

## v3.0.2
- Gründe für Alkoholkonsum lassen sich nur über die Einstellungen der Startseite verwalten. Im Alkohol-Tracker bleibt die Auswahl vorhandener Gründe verfügbar.

## v3.0.1
- Der Zurück-Pfeil in den Tagesdetails führt zum Kalender des jeweiligen Trackers. Der zweite Zurück-Button entfällt.

## v3.0.0
- Die Startseiten-Einstellungen verlinken v2.2.2 als Rückfalloption. Beide Versionen nutzen denselben lokalen Alkohol-Datenbestand. Der Versionswechsel erfordert keinen Import.
- Gemeinsame Startseite mit Tageserfassung für Alkohol und Softdrinks und direktem Zugang zu beiden Trackern.
- Gründe für Alkohol in den Einstellungen pflegen. Bei Einträgen ab dem 01.01.2027 ist die Auswahl für Ja verpflichtend. Frühere Notizen und entfernte Gründe bleiben in den Einträgen erhalten.
- Softdrinks mit eigenem Kalender, Serien, Monatsansicht, Statistik, Jahresziel, Meilensteinen und CSV-Backup. Beide Tracker speichern ihre Daten getrennt.
- Einstellungen, Tagesbearbeitung, Meilensteine und Bestätigungen erscheinen innerhalb der Seite.
- Der CSV-Import liest mehrzeilige Anlässe und meldet fehlende Pflichtgründe vor dem Import.

## v2.2.2
- Startseite und Einstellungen verwenden dieselbe Kopfzeile für die Position von Titel und Symbol.

## v2.2.1
- Kompakterer Header, Tagesstatus und Serienbereich sowie geringere Abstände rund um Kalender und Monatsdiagramm auf Smartphones. Auf iPhone-15-Pro-Max-Breite stehen die Erfassungsbuttons nebeneinander.

## v2.2
- Das Dashboard zeigt die dokumentierten alkoholfreien Tage der zwölf Monate des aktuellen Jahres als Balken mit Verbindungslinie.
- Einstellungen in Dashboard-Breite mit Zurück-Pfeil, neu angeordneten Statistikfeldern und dezenten Trennlinien.
- Das Jahresziel wird per Schieberegler eingestellt, automatisch pro Jahr gespeichert und mit dem Restbudget angezeigt.
- Beim Jahreswechsel wechselt die Statistik auf das neue Kalenderjahr. Frühere Jahre bleiben im Dropdown verfügbar.

## v2.1 – 23.10.2026 (laut bisherigem Chat)
- Meilenstein-Hinweise bei 5, 10, 21, 30, 50 und 100 aufeinanderfolgenden alkoholfreien Tagen; abschaltbar.
- Maximalquote zum Jahresende, einschließlich Schaltjahren, in der Jahresstatistik.
- Nutzer hat die Version zunächst zur Alltagsnutzung akzeptiert.
- Referenzdatei liegt vor; produktiver GitHub-Stand und vollständige Browsertests nicht verifiziert.

## v2.0 – Datum nicht sicher belegt
- Redesign analog Fitness-Tracker 4.5: Datum im Header, kein doppeltes Datum, 21-Tage-Kalender, aktuelle/längste Serie, keine negative Serie.
- Statistik, CSV-Import/-Export und Datenverwaltung in Einstellungen; aktuelles Jahr als Standard.
- Footer Alkohol-Tracker v2.0. Nutzer ausdrücklich zufrieden mit reduziertem Design.

## v1.x – ursprüngliche App
- Vorläufer mit anderer Historienansicht und Statistikdarstellung. Originalcode und vollständige Versionshistorie liegen hier nicht verifiziert vor.
