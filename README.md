# Drive & Decide PVT

An interactive, top-down 2D driving Psychomotor Vigilance Task (PVT) built with plain HTML5 Canvas, CSS, and JavaScript for Human-Computer Interaction (HCI) research.

## Overview
Participants drive a vehicle across a city grid during a continuous **3-minute (180,000 ms)** experimental session. Using the top-left minimap, participants navigate freely to collect **three packages** in any order and deliver them to the **final destination**. To maintain continuous vigilance measurement, the driving task continues for the full 3 minutes even if all deliveries are completed early.

## Controls
- **Accelerate:** `W` or `Up Arrow`
- **Brake / Reverse:** `S`, `Down Arrow`, or `Spacebar`
- **Steer Left / Right:** `A` / `D` or `Left Arrow` / `Right Arrow`

## Interactive Road Events
Rather than interrupting driving with pop-up quizzes, five dynamic road hazards appear directly in the traffic environment at randomized intervals:
1. **Red Traffic Light:** Intersection signal turns red; requires braking to stop before the intersection.
2. **Pedestrian Crossing:** Pedestrian enters a crosswalk ahead; requires braking/slowing down.
3. **Road Hazard:** Construction cones appear in the lane; requires steering around the obstacle.
4. **Ambulance:** Approaching emergency vehicle; requires steering aside/yielding.
5. **Roadblock:** Street segment becomes blocked; requires steering onto an alternate route.

## Vigilance & Reaction-Time Data Collection
- **Exact Onset-to-Response Timing:** Uses high-resolution `performance.now()` timestamps to measure reaction time (ms) from exact **event onset** to the **first qualifying control input**.
- **Trial Classification:** Automatically logs `appropriate`, `inappropriate`, `premature` (false start < 100 ms), and `missed` (non-response) events.
- **Configurable Seven PVT Metrics:** Edit the `CUSTOM_PVT_METRICS` array in `index.html` to plug in your exact course lecture slide formulas.
- **CSV Export:** Exports complete trial-by-trial session data (`drive_decide_pvt_<ID>_<timestamp>.csv`) at the end of each run.

## How to Run Locally (VS Code)
1. Open the project folder in **Visual Studio Code**.
2. Install the **Live Server** extension if not already installed.
3. Right-click `index.html` and choose **Open with Live Server**.

## Deploying to GitHub Pages
1. Create a public repository on GitHub and upload `index.html` and `README.md` to the root folder (`main` branch).
2. Open **Settings** $\rightarrow$ **Pages** in your repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Access your live experiment URL at `https://<your-username>.github.io/<repository-name>/`.
