# Changelog

## 0.2.0
- **Removed direction filter** — it was redundant when a line is selected (line implies direction)
- **Platform (Steig) filter**: now a single-choice dropdown with "All platforms" as first option (deselectable)
- **Line filter**: now multi-select (multichoice) — pick multiple lines; "All lines" as first option
- **Time display**: 25+ minutes now shows clock time (e.g. "14:32") instead of minutes (was 60 min)
- **Update intervals increased**: departures fetch every 2 min (was 1 min), platform/line lists every 2 h (was 1 h) — reduces display heat
- **Improved 2x2 tile layout**: better font sizes and space utilization for small tiles
- All filters now have an "All" option to deselect/reset

## 0.1.0
- First version: the next departures of a stop in the VRR area, live from EFA, filtered by direction, platform or line.
- The stop is found by typing its name; the direction, platform and line lists fill from what the stop has.
- On a single cell the next departure counts down as big as the cell allows; on a wider tile it is a list.
- A departure that runs a minute or more late says by how much; cancelled ones are left out.