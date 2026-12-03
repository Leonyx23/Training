# Split-Logbuch

Ein Trainings-Logbuch für Muskelaufbau als einzelne HTML-Datei. Im Aufbau orientiert es sich an Workout-Trackern wie Hevy.

## Funktionen

- **5 Splits zur Auswahl:** Ganzkörper (3 Tage), Upper/Lower (4 Tage), Upper/Lower + PPL (5 Tage), Push/Pull/Beine (6 Tage) und Push/Pull/Beine (3 Tage). Jeder Split hat einen Wochenplan mit Ruhetagen.
- **Eigene Trainingstage:** Die Tage pro Split frei wählen. Wird ein Muskel an zwei Tagen hintereinander trainiert, warnt das Logbuch.
- **Workout tracken:** Sätze mit kg und Wiederholungen eintragen, die Werte vom letzten Mal sehen und Sätze abhaken.
- **Training abbrechen:** jederzeit über ✕, wahlweise mit oder ohne die schon abgehakten Sätze.
- **Pausentimer:** startet beim Abhaken automatisch mit der Pausenzeit der Übung.
- **Progression:** Wer in allen Sätzen das obere Ende der Wiederholungen schafft, bekommt mehr Gewicht vorgeschlagen.
- **Workout zusammenstellen:** in drei Schritten wie bei [workout.cool](https://workout.cool): Ausrüstung wählen, Muskeln auf der Körperkarte antippen, Übungen anpassen (neu würfeln, tauschen, sortieren, entfernen, Video suchen). Danach direkt starten oder als eigenes Workout speichern.
- **Übungsbibliothek:** 101 Übungen mit Ausführung, Hinweisen und Alternativen, auch für zu Hause (Kurzhanteln, Kettlebell, Band, Körpergewicht) und für den Bauch.
- **Übungsbilder:** Zu jeder Übung zeigt eine selbst gezeichnete Figur die Bewegung von der Start- bis zur Endposition, mit Gerät. Die arbeitenden Muskeln sind farbig: hellblau der Hauptmuskel, dunkelblau die Hilfsmuskeln. Eine Muskelkarte von vorne und hinten zeigt dasselbe noch einmal, die Namen stehen daneben. Wer in den Systemeinstellungen weniger Bewegung eingestellt hat, sieht Start und Ende als zwei Standbilder.
- **Übungen tauschen:** Fehlt ein Gerät, lässt sich jede Übung durch eine Alternative ersetzen, nur für heute oder dauerhaft.
- **Verlauf und Fortschritt:** Workouts nach Woche, Volumen pro Woche, Gewichtsverlauf pro Übung, Rekorde mit geschätztem 1RM und eine Deload-Erinnerung nach 6 Wochen.

## Benutzen

`index.html` im Browser öffnen. Es wird nichts installiert und kein Server gebraucht.

Als Website läuft es über GitHub Pages: https://leonyx23.github.io/Training/

**Als App aufs Handy:** Die Seite im Browser öffnen und „Zum Home-Bildschirm“ wählen. Auf dem iPhone geht das in Safari über das Teilen-Symbol, auf Android in Chrome über das Menü. Danach startet das Logbuch mit eigenem Icon im Vollbild wie eine App.

## Wo die Daten liegen

- **Als Claude-Artefakt** werden die Daten im eigenen Claude-Konto gespeichert.
- **Im normalen Browser oder über GitHub Pages** liegen sie im lokalen Speicher dieses Browsers auf diesem Gerät. Wer den Browserverlauf oder die Website-Daten löscht, löscht damit auch die Workouts.
- **Auf dem iPhone** hat die App vom Home-Bildschirm einen eigenen Speicher, getrennt von Safari. Am besten immer nur über das Icon öffnen.

## Hinweis

Der Ablauf von „Workout zusammenstellen“ orientiert sich an [workout.cool](https://github.com/Snouzy/workout-cool) (MIT-Lizenz). Code und Übungsdaten wurden nicht übernommen. Die Auswahl läuft komplett auf der eigenen Übungsbibliothek.


Die Übungsauswahl und die Tier-Bewertungen (S+, S, A, B) beruhen auf Jeff Nippards YouTube-Serie „The Best and Worst Exercises“. Die Pläne selbst sind eine eigene Zusammenstellung. Das Projekt steht in keiner Verbindung zu Jeff Nippard oder Hevy.
