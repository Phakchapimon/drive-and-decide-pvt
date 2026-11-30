# Drive & Decide PVT: 3-Minute Driving Vigilance Game

Drive & Decide PVT is a browser-based game that combines the standard 3-minute Psychomotor Vigilance Task (PVT) with a driving and package-collection task.

During the game, participants need to drive a car around a road map and collect packages while also paying attention to the green light signal. Whenever the green light appears, they need to press the Spacebar as quickly as possible.

---

## How the Game Works
The game lasts for 3 minutes (180 seconds). Participants need to do two tasks at the same time:

1. Green Light Vigilance (PVT Task)
A green circle appears at the top-center of the screen at a random interval. Participants need to press the Spacebar as quickly as possible when the green circle appears. The game records their reaction time in milliseconds. Slow responses (greater than or equal to 500 ms), missed signals (2,500 ms timeout), and false starts are also recorded.

2. Driving and Package Collection
Participants control a car and drive around a road map. The minimap is shown at the top-left corner of the screen. There are always three yellow packages on the map. When a participant collects a package, a new one appears somewhere else on the map. The total number of collected packages is recorded at the end.
---


## Controls

| Key / Input | Action |
| :--- | :--- |
| `↑` `↓` `←` `→` or `W` `A` `S` `D` | Drive along the road network (releasing keys automatically decelerates the vehicle to a stop) |
| `Spacebar` | **PVT Response Only** — press immediately when the green circle lights up |
| `Enter` (on Start Screen) | Start the 3-minute session |

---
## Game Settings and PVT Measurements

- **Game Duration:** 3 minutes (180,000 ms)
- **Green Light Interval:** Randomly between 2 and 6 seconds
- **Response Timeout:** 2,500 ms
- **False Start:** Pressing the Spacebar before the green light appears or responding in less than 100 ms.
- **Lapse:** A response with RT greater than or equal to 500 ms is classified as a slow lapse. If the participant does not respond within 2,500 ms after the green stimulus appears, it is recorded as a missed stimulus and counted as a lapse.

After the game finishes, the results screen automatically calculates seven PVT measurements:
1. **Mean Reciprocal RT (`1/RT`):** Mean of `1000 / RT` (in `1/s`) across all actual responded stimuli (`RT ≥ 100 ms`).
2. **Mean Reciprocal RT Excl. Lapses (`1/RT500`):** Mean of `1000 / RT` (in `1/s`) for non-lapse responses (`100 ms ≤ RT < 500 ms`).
3. **Reciprocal RT Variability (`1/RT Variability`):** 90th percentile minus 10th percentile of `1000 / RT` (in `1/s`) across actual responses.
4. **False RT (%):** `(False Starts ÷ Total Stimuli Presented) × 100`.
5. **Lapses:** Total count and percentage of slow responses (`RT ≥ 500 ms`) plus missed timeouts (`≥ 2,500 ms`) relative to total stimuli presented.
6. **Fastest 10%:** Mean of `1000 / RT` (in `1/s`) for the fastest 10% of actual responses.
7. **Slowest 10%:** Mean of `1000 / RT` (in `1/s`) for the slowest 10% of actual responses.

---
## Data Exports (.CSV)

At the end of the 3-minute session, three CSV files can be downloaded directly from the Results Summary screen:

1. **`pvt_raw_data_<ID>_<DATE>.csv`** — Chronological trial-by-trial log of every PVT stimulus onset, response timestamp, reaction time (`ms`), reciprocal RT (`1/s`), lapse/timeout flags, false start events, and trial status (`valid`, `lapse`, `missed`, `incomplete_end`, `false_start_no_stimulus`, `false_start_lt_100ms`).
2. **`package_collection_data_<ID>_<DATE>.csv`** — Timestamped log of every package pickup, inter-pickup interval (`ms`), and world coordinates `(x, y)`.
3. **`full_results_summary_<ID>_<DATE>.csv`** — Single-row participant summary containing total/interrupted stimuli counts, mean/fastest/slowest RT (`ms`), all seven PVT metrics, total packages collected, and mean pickup interval (`s`).

---

## Running & Deployment

No build tools, dependencies, or backend servers are required:

- **Local:** Open `index.html` directly in any modern desktop browser (Chrome, Edge, Safari, Firefox).
- **GitHub Pages:** Commit `index.html` and `README.md` to the root of your repository and enable **Settings → Pages → Deploy from branch (`main` / `/(root)`)**.
