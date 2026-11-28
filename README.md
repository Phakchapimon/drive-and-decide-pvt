# Drive & Decide PVT

A 3-minute (180-second) top-down 2D driving vigilance game built with vanilla HTML, CSS, and JavaScript for Human-Computer Interaction (HCI) research.

## Overview
Participants navigate a city grid for a continuous **3-minute (180,000 ms)** session, collecting as many packages as possible while responding to unexpected road situations and a primary Psychomotor Vigilance Test (PVT) visual probe.

## Controls
- **Drive Straight Up:** `Up Arrow`
- **Drive Straight Down:** `Down Arrow`
- **Drive Straight Left:** `Left Arrow`
- **Drive Straight Right:** `Right Arrow`
- **Stop Car & Respond to Green Circle:** `Spacebar`

## Gameplay & Dual-Task Mechanics
1. **Endless Package Collection:** Three yellow packages appear at randomized road locations on the top-left minimap. Driving over a package collects it and immediately spawns a new package elsewhere on the map.
2. **Unexpected Driving Events:** Five road scenarios appear dynamically at random intervals with a brief situation notice (without revealing key hints):
   - **Red Traffic Light:** Stop before the intersection.
   - **Pedestrian Crossing:** Stop or wait until clear.
   - **Road Hazard:** Move around the obstacle cones.
   - **Ambulance Approaching:** Move aside to let it pass.
   - **Roadblock:** Take another road around the barrier.
3. **Primary PVT Vigilance Stimulus:** A green circle illuminates at the top-center of the screen after randomized, unpredictable intervals (2.0s–6.0s) with no countdown warning. Participants press `Spacebar` as quickly as possible upon onset.

## PVT Metrics & Data Export
At the end of the 180-second session, the results screen separates **Driving Gameplay Results** from **Primary PVT Results** and computes the seven standard PVT metrics from the green-circle trials:
1. **1/RT:** Mean reciprocal reaction time in `1/s` (all valid trials, `RT >= 100 ms`)
2. **1/RT500:** Mean reciprocal RT excluding lapses (`RT <= 500 ms`) in `1/s`
3. **1/RT Variability:** Range between the 10th and 90th percentile of reciprocal RTs (`1/s`)
4. **False RT:** False responses (`Spacebar` press without stimulus or `RT < 100 ms`) divided by valid stimuli (`%`)
5. **Lapses:** Count and proportion of trials with `RT > 500 ms` (including missed timeouts)
6. **Fastest 10%:** Mean reciprocal of the fastest 10% of valid RTs in `1/s`
7. **Slowest 10%:** Mean reciprocal of the slowest 10% of valid RTs in `1/s`

Click **Download Raw PVT Data (.CSV)** on the results screen to export trial-by-trial timestamps (`onset`, `response`, `reaction_time_ms`, `reciprocal_rt_1_per_s`, and `trial_status`).

## Running Locally & GitHub Pages
- **VS Code Live Server:** Open the project folder in VS Code, right-click `index.html`, and select **Open with Live Server**.
- **GitHub Pages:** Upload `index.html` and `README.md` to the root of a public GitHub repository, then enable Pages under **Settings -> Pages -> Deploy from a branch (`main` / `/root`)**.
