# Centre setup and radius controls (proj/TS5912)

Subtask of Task 2: Build centre setup and the resource map. Team NextGen, Dream a Dream, Community Asset and Youth Mapping.

## Files in this pull request
| File | Purpose |
| --- | --- |
| `index.html` | The feature: centre setup panel, radius controls and map boundary (single self-contained file, no install needed) |
| `README.md` | This guide |

## How to run
Open `index.html` in any browser (phone or laptop). No build step or internet connection is needed.
Live demo (GitHub Pages): https://bushiii17.github.io/asip/

## What to check
| Requirement | Where to see it |
| --- | --- |
| Location input | Tap or drag on the map, tap a quick location chip, or type latitude and longitude. The centre name is editable. |
| Radius range 8 to 10 km | Slider and the 8 / 9 / 10 km buttons. Values stay between 8 and 10 km in 0.5 km steps. |
| Map boundary | Dashed circle around a "Centre" pin with a labelled radius line, a 5 km grid and a scale bar. Coordinates and area update live. |
| Phone controls | Single-column layout, 44 px touch targets, number keypad for coordinates, drag with one finger. |
| Simulated map | Labelled "SIMULATED SCHEMATIC MAP, not real geography". No live map service is used, so no real-world coverage is claimed. |

## Notes
- The test centre is not yet confirmed by Dream a Dream, so the default centre and quick locations are approximate placeholders.
- The chosen setup is saved in the browser (localStorage) and shown as JSON, so the resource map can read the same values.
