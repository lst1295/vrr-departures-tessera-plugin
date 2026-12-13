# VRR departures

A tile with the live departures of a stop in the Verkehrsverbund Rhein-Ruhr (VRR): buses, trams, metro and trains. In
the inspector you choose the stop and, to see only what matters to you, a platform (Steig) and/or one or more lines.

The times come from the VRR's public EFA service, with live data where the vehicles have it. No account and no key.

On a single cell the tile shows the next departure as big as the cell allows, with its line and destination above it,
and the two after it below. On a tile of two columns or more it is a list, one row per departure, as many as fit.

## Set up

1. Add the plugin to a screen in Tessera (Plugins, or the Plugins tab of the screen). The screen builds once.
2. In Layout, place the **Next departures** tile from the library's Plugins group.
3. In the inspector, type the name of your stop under **Stop** and pick it from the list.
4. Pick a **Platform** (Steig) to keep only departures from that platform. Choose "All platforms" to see everything.
5. Pick one or more **Lines** to keep only those lines. Choose "All lines" to see everything. Multiple lines can be selected.

## Good to know

- The platform and line lists only offer what the stop has in its next 16 departures. A platform/line that runs rarely may be missing until one is due.
- The tile counts down to the second for the next departure, in minutes for the ones after it. **A departure 25 minutes or more away shows as a clock time** (e.g. "14:32"); one that is due says "now".
- Tessera asks EFA every 2 minutes per stop (reduced from 1 minute to save power), for every screen and tile together.
- When EFA does not answer, the tile keeps the last times it had and says they may be old.
- Works on every board, the CYD included.

## Privacy

Tessera (the app in Home Assistant, not the screen) asks `efa.vrr.de` for stops by the text you type and for the
departures of the stop you chose. The VRR sees the address of your Home Assistant, that text and that stop, nothing
else. No key, account or personal data is sent.

## How it works

- `tessera-plugin.yaml`: the tile, its options, and the fetches the app carries out.
- `components/vrr_departures/`: the ESPHome component that draws the tile and counts down.
- `translations/`: the words on the screen (`screen`) and in the app (`app`), English and German.