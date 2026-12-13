# VRR Abfahrten

Eine Kachel mit den Live-Abfahrten einer Haltestelle im Verkehrsverbund Rhein-Ruhr (VRR): Bus, Straßenbahn, U-Bahn und
Bahn. Im Inspektor wählst du die Haltestelle und, damit nur Relevantes erscheint, einen Steig und/oder eine oder
mehrere Linien.

Die Zeiten kommen vom öffentlichen EFA-Dienst des VRR, mit Echtzeitdaten, wo die Fahrzeuge welche haben. Kein Konto,
kein Schlüssel.

## Einrichten

1. Das Plugin in Tessera zu einem Bildschirm hinzufügen. Der Bildschirm baut einmal neu.
2. Im Layout die Kachel **Nächste Abfahrten** aus der Plugin-Gruppe platzieren.
3. Im Inspektor unter **Haltestelle** den Namen eintippen und aus der Liste wählen.
4. **Steig** wählen, um nur Abfahrten von diesem Steig zu sehen. "Alle Steige" zeigt alles.
5. **Linien** wählen (mehrfach möglich), um nur diese Linien zu sehen. "Alle Linien" zeigt alles.

## Gut zu wissen

- Die Steig- und Linien-Listen bieten nur an, was die Haltestelle in ihren nächsten 16 Abfahrten hat. Ein seltener Steig oder eine seltene Linie fehlt ggf., bis eine Abfahrt ansteht.
- Die Kachel zählt die nächste Abfahrt sekundengenau herunter, die weiteren in ganzen Minuten. **Ab 25 Minuten wird die Uhrzeit angezeigt** (z. B. "14:32"); fällige Abfahrten stehen als "jetzt".
- Tessera fragt EFA alle 2 Minuten pro Haltestelle (statt jede Minute, um Strom zu sparen), für alle Bildschirme und Kacheln zusammen.
- Wenn EFA nicht antwortet, behält die Kachel die letzten Zeiten und warnt, dass sie evtl. veraltet sind.
- Funktioniert auf jedem Board, auch dem CYD.

## Datenschutz

Tessera (die App in Home Assistant, nicht der Bildschirm) fragt `efa.vrr.de` nach Haltestellen zu dem Text, den du
eintippst, und nach den Abfahrten der gewählten Haltestelle. Der VRR sieht die Adresse deines Home Assistant, diesen
Text und diese Haltestelle, sonst nichts.