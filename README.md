# DSE Thesis-Portal (Mockup)

Klickbares Mockup eines Betreuungsportals für Bachelor- und Masterarbeiten am Fachgebiet Digital Service Engineering der TU Berlin.

## Ziel

Die Betreuung von Abschlussarbeiten läuft heute über viele einzelne E-Mails zu Terminen, Unterlagen und immer gleichen Fragen. Das Portal strukturiert den Ablauf nach der Annahme einer Arbeit:

- Studierende sehen ihren nächsten Schritt, ihren Fahrplan durch alle Phasen bis zur Abgabe und eine Checkliste pro Phase.
- Betreuende geben Zeitfenster frei, Studierende buchen Termine selbst nach festen Regeln (z. B. ein Termin alle 14 Tage).
- Unterlagen werden bis zu einer Frist vor dem Termin hochgeladen.
- Eine FAQ wächst mit den Fragen, die sich häufen.

## Aufbau

- `index.html`: das komplette Mockup in einer Datei (HTML, CSS, JavaScript, Logos eingebettet). Läuft ohne Server und ohne Build, einfach im Browser öffnen oder auf einen Webserver legen.
- `assets/`: die Logos als einzelne Dateien.

## Stand

- Reines Frontend mit Beispieldaten und festem Demo-Datum (14.12.2026). Nichts wird gespeichert, ein Neuladen setzt alles zurück.
- Über die graue Demo-Leiste oben lässt sich zwischen der Ansicht für Studierende und für Betreuende wechseln.
- Phasen, Checklisten und FAQ sind Platzhalter und sollen durch die Inhalte aus dem Dokument zur Abschlussarbeit ersetzt werden.
- E-Mail-Benachrichtigungen sind für eine spätere Ausbaustufe vorgesehen.

## Design

Corporate Design der TU Berlin: Hausschrift Muli (im Web „Mulish“), TU-Rot #c40d1e, Dunkelgrau #434343, 2°-Schräge als Gestaltungselement, TU-Logo oben rechts als Absender, DSE-Logo als Sublogo.
