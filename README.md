# Drive & Decide PVT

An interactive, top-down 2D driving vigilance task built with vanilla HTML5 Canvas, CSS, and JavaScript for Human-Computer Interaction (HCI) research.

## Overview
Participants navigate a city grid for a continuous **3-minute (180,000 ms)** experimental session, collecting three packages in any order before reaching the final destination while responding to real-time traffic events. Even after completing the delivery objective, participants continue driving until the full 3-minute vigilance window concludes.

## Controls
- **Accelerate:** `W` or `Up Arrow`
- **Brake / Reverse:** `S`, `Down Arrow`, or `Spacebar`
- **Steer Left / Right:** `A` / `D` or `Left Arrow` / `Right Arrow`

## Interactive Road Events & Reaction Time Measurement
All events occur dynamically in the road environment without interrupting gameplay:
1. **Red Traffic Light:** Intersection signal switches to red; requires braking to a near-stop before the stop line.
2. **Pedestrian Crossing:** Pedestrian enters a crosswalk ahead; requires braking/yielding.
3. **Road Hazard:** Construction cone/barrier appears in the lane; requires lateral steering avoidance.
4. **Emergency Ambulance:** Approaching ambulance with sirens; requires pulling aside/yielding lane space.
5. **Roadblock:** Street segment becomes blocked; requires rerouting onto an alternate street.

### Data Collection & Metrics
- **Reaction Time (RT):** Measured via `performance.now()` in milliseconds from exact event onset (`onset_ms`) to the first qualifying control input (`first_response_ms`).
- **Response Classification:** Logs `appropriate`, `inappropriate`, `premature` (false start), and `missed` (lapse) events.
- **Custom PVT Metrics:** Easily editable via the `CUSTOM_PVT_METRICS` configuration object in `index.html` to match specific lecture slide definitions.
- **CSV Export:** One-click download of event-level trial logs (`drive_decide_pvt_data.csv`) at the end of each session.

## Running Locally
1. Open the project folder in **VS Code**.
2. Right-click `index.html` and select **Open with Live Server**.
