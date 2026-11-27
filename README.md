# Drive & Decide PVT

A browser-based, top-down driving and vigilance prototype for an HCI assignment.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser, or open the folder in VS Code and use Live Server.
3. Use Arrow keys or WASD to drive. Press SPACE when an unexpected event appears, then choose a scenario response.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `drive-and-decide-pvt`).
2. Upload `index.html` and `README.md` to the repository's root folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for GitHub Pages to publish. The public URL will look like `https://YOUR-USERNAME.github.io/drive-and-decide-pvt/`.

No build command, framework, backend, or external library is required. The same `index.html` runs locally and on GitHub Pages.

## Controls and gameplay

- Arrow keys / WASD: drive freely.
- SPACE or the on-screen button: acknowledge a new event as quickly as possible.
- After acknowledgement: choose a response to the scenario.
- Collect three packages in any order, then reach the destination.
- Session duration: 3 minutes.

## Data

At the end of a session, use **Download data (.csv)** to export trial-level data. Reaction time is event onset to first acknowledgement. Scenario decision time and correctness are recorded separately.

**Coursework reminder:** the seven PVT-style measures currently displayed are provisional. Confirm the exact seven metrics required by your lecture before submitting. This is a PVT-inspired multitasking prototype, not a validated standard PVT implementation.
