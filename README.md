# Drive & Decide PVT — 3-Minute Driving Vigilance Game

A browser-based dual-task Psychomotor Vigilance Task (PVT) and continuous tracking simulation built in vanilla HTML5 Canvas and JavaScript. Participants navigate a 2D road grid to collect delivery packages over a **180-second (3-minute)** session while responding immediately to a top-center green vigilance signal.

---

## Experimental Paradigm & Tasks

1. **Primary Vigilance Task (PVT Beacon):**
   - A circular vigilance indicator at the top-center of the screen illuminates **green** at random Inter-Stimulus Intervals (ISI) between **2,000 ms and 6,000 ms** after session start or after the previous trial ends.
   - Participants must press `Spacebar` as quickly as possible upon signal onset.
   - **Live Feedback:** During gameplay, valid responses display reaction time in milliseconds (`XXX ms`), slow responses (`> 500 ms`) flag a lapse, unresponded signals (`≥ 2,500 ms`) time out as missed lapses, and premature presses (`No stimulus` or `RT < 100 ms`) register as false starts.

2. **Continuous Tracking Task (Package Delivery):**
   - Participants drive along a 4×4 road grid using the **top-left minimap** to locate and collect yellow packages (`PKG`).
   - Three active packages remain on the map at all times; collecting one immediately spawns a replacement elsewhere on the road network.

---

## Controls

| Key / Input | Action |
| :--- | :--- |
| `↑` `↓` `←` `→` or `W` `A` `S` `D` | Drive along the road network (releasing keys automatically decelerates the vehicle to a stop) |
| `Spacebar` | **PVT Response Only** — press immediately when the green circle lights up |
| `Enter` (on Start Screen) | Start the 3-minute session |

---

## PVT Timing Thresholds & Computed Metrics

- **Session Duration:** `180,000 ms` (03:00)
- **Inter-Stimulus Interval (ISI):** `2,000 ms` minimum + `0–4,000 ms` random jitter (`2,000–6,000 ms`)
- **Response Timeout Window:** `2,500 ms`
- **False Start Threshold:** Press before stimulus onset or `RT < 100 ms`
- **Lapse Threshold:** `RT > 500 ms` (slow lapse) or unresponded timeout (`≥ 2,500 ms`, missed lapse)

### Seven Standard PVT Outcome Metrics (Results Screen & Summary CSV)

1. **Mean Reciprocal RT (`1/RT`):** Mean of `1000 / RT` (in `1/s`) across all actual responded stimuli (`RT ≥ 100 ms`).
2. **Mean Reciprocal RT Excl. Lapses (`1/RT500`):** Mean of `1000 / RT` (in `1/s`) for non-lapse responses (`100 ms ≤ RT ≤ 500 ms`).
3. **Reciprocal RT Variability (`1/RT Variability`):** 90th percentile minus 10th percentile of `1000 / RT` (in `1/s`) across actual responses.
4. **False RT (%):** `(False Starts ÷ Total Stimuli Presented) × 100`.
5. **Lapses:** Total count and percentage of slow responses (`RT > 500 ms`) plus missed timeouts (`≥ 2,500 ms`) relative to total stimuli presented.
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
