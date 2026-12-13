# VRR Abfahrten

Eine Kachel mit den Live-Abfahrten einer Haltestelle im Verkehrsverbund Rhein-Ruhr (VRR): Bus, Straßenbahn, U-Bahn und
Bahn. Im Inspektor wählst du die Haltestelle und, damit nur Relevantes erscheint, eine Richtung, einen Steig oder eine
Linie.

Die Zeiten kommen vom öffentlichen EFA-Dienst des VRR, mit Echtzeitdaten, wo die Fahrzeuge welche haben. Kein Konto,
kein Schlüssel.

## Einrichten

1. Das Plugin in Tessera zu einem Bildschirm hinzufügen. Der Bildschirm baut einmal neu.
2. Im Layout die Kachel **Nächste Abfahrten** aus der Plugin-Gruppe platzieren.
3. Im Inspektor unter **Haltestelle** den Namen eintippen und aus der Liste wählen.
4. **Richtung**, **Steig** oder **Linie** wählen. Die Listen füllen sich mit dem, was die Haltestelle in nächster Zeit
   hat. Leer lassen zeigt alles.

## Datenschutz

Tessera (die App in Home Assistant, nicht der Bildschirm) fragt `efa.vrr.de` nach Haltestellen zu dem Text, den du
eintippst, und nach den Abfahrten der gewählten Haltestelle. Der VRR sieht die Adresse deines Home Assistant, diesen
Text und diese Haltestelle, sonst nichts.
