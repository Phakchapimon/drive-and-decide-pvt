# Drive & Decide PVT — 3-Minute Driving Vigilance Game

A browser-based dual-task experiment combining continuous 2D road-grid navigation (package collection) with a **Psychomotor Vigilance Task (PVT)** based on Lecture Topic 06 definitions. Built as a single self-contained `index.html` file for easy deployment on GitHub Pages.

---

## Overview & Experimental Design

* **Session Duration:** 180 seconds (03:00)
* **Primary Vigilance Task (PVT):** A circular beacon at the top-center of the screen illuminates **green** at random inter-stimulus intervals (2–6 seconds). Participants must press `Spacebar` as quickly as possible upon onset.
* **Continuous Tracking Task (Driving):** Participants drive a vehicle across a 4×4 road grid using the top-left minimap to collect yellow packages. Three active packages remain on the map at all times—collecting one immediately triggers a subtle chime, an expanding visual ring, and spawns a replacement package at a new location.
* **Control Separation:** Driving inputs (`Arrow Keys` / `WASD` / `B`) and the PVT response key (`Spacebar`) are completely decoupled to prevent motor overlap, and random road obstacles are excluded so reaction times reflect pure sustained-attention vigilance.

---

## Controls

| Key / Input | Action |
| :--- | :--- |
| `↑` `↓` `←` `→` or `W` `A` `S` `D` | Drive vehicle along the road grid (release to decelerate) |
| `B` | Emergency brake |
| `Spacebar` | **PVT Response ONLY** — press immediately when the green circle lights up |
| On-screen D-Pad (bottom-right) | Mouse / touch directional driving fallback |

---

## Recorded Metrics & Results Summary

At the end of the 180-second session, the results screen displays:

1. **Overall Results:** Valid PVT responses ($\text{RT} \ge 100\text{ ms}$), total lapses ($\text{RT} > 500\text{ ms}$ or timeout), total false starts, and total packages collected.
2. **PVT Performance:**
   * **Raw Millisecond Summary:** Average RT (`ms`), Fastest RT (`ms`), and Slowest RT (`ms`) computed strictly from valid PVT responses.
   * **Seven Required PVT Metrics (Lecture Topic 06):**
     1. **Mean Reciprocal RT (`1/RT`)** in $\text{s}^{-1}$
     2. **Mean Reciprocal RT Excluding Lapses (`1/RT500`)** ($\text{RT} \le 500\text{ ms}$) in $\text{s}^{-1}$
     3. **Reciprocal RT Variability (`1/RT Variability`)** — 90th minus 10th percentile of $1/\text{RT}$ in $\text{s}^{-1}$
     4. **False RT (%)** — false responses ($\text{RT} < 100\text{ ms}$ or presses without a stimulus) divided by valid stimuli
     5. **Lapses** — count and percentage of responses with $\text{RT} > 500\text{ ms}$ (including 2,500 ms timeouts)
     6. **Fastest 10%** — mean reciprocal of the fastest 10% of RTs in $\text{s}^{-1}$
     7. **Slowest 10%** — mean reciprocal of the slowest 10% of RTs in $\text{s}^{-1}$
3. **Driving Performance:** Total packages collected, average seconds per package, and session duration.

---

## Data Exports (`.CSV`)

Three separate CSV files can be downloaded directly from the results screen:

1. **`pvt_raw_data_<ID>_<DATE>.csv`**: Trial-by-trial log of every PVT stimulus onset, response timestamp, reaction time (`ms`), reciprocal RT (`1/s`), lapse flag, and false start event.
2. **`driving_data_<ID>_<DATE>.csv`**: Timestamped log of every collected package, inter-pickup interval (`ms`), and map coordinates.
3. **`full_results_summary_<ID>_<DATE>.csv`**: Single-row participant summary containing all overall counts, raw RT stats, all 7 PVT metrics, and driving performance totals.

---

## How to Run

1. Open `index.html` directly in any modern web browser, or host the repository via **GitHub Pages**.
2. Enter a **Participant ID** (e.g., `P01`) and click **Start 3-Minute Session (180s)**.
