# VRR departures

A tile with the live departures of a stop in the Verkehrsverbund Rhein-Ruhr (VRR): buses, trams, metro and trains. In
the inspector you choose the stop and, to see only what matters to you, a direction, a platform (Steig) or a line.

The times come from the VRR's public EFA service, with live data where the vehicles have it. No account and no key.

On a single cell the tile shows the next departure as big as the cell allows, with its line and destination above it,
and the two after it below. On a tile of two columns or more it is a list, one row per departure, as many as fit.

## Set up

1. Add the plugin to a screen in Tessera (Plugins, or the Plugins tab of the screen). The screen builds once.
2. In Layout, place the **Next departures** tile from the library's Plugins group.
3. In the inspector, type the name of your stop under **Stop** and pick it from the list.
4. Pick a **Direction**, a **Platform** or a **Line** to keep only those departures. The lists fill with what the stop
   has in the next while; leave them empty to see everything.

## Good to know

- A direction is the destination as EFA writes it (the name on the front of the bus). Two ways of saying the same
  place count as two directions; pick the platform instead if that bothers you.
- The lists only offer what the stop has in its next 16 departures. A direction that runs rarely may be missing until
  one is due.
- The counts down to the second for the next departure, in minutes for the ones after it. A departure an hour or more
  away shows as a time of day; one that is due says "now".
- Tessera asks EFA once a minute per stop, for every screen and tile together.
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
