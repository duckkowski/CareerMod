# CareerMod (SFS)

Custom KSP-style Career Mode mod for **Spaceflight Simulator (PC / Steam)**.

Adds a separate **Career** world mode next to Sandbox with its own economy, Science tech tree, 52 missions/contracts, and `.pack` addon support — completely independent from SFS's built-in career.

---

## Features

- **Separate Career World Mode** — pick **Career** when creating a new world; saves per-world in `CareerMod.json` (starts with `$10,000` and `0 Science`).
- **Parts & Fuel Economy** — every part has a cost and fuel is priced per ton (lowering fuel sliders in the editor makes your rocket cheaper). Recovering a rocket on Earth refunds part of its surviving value based on distance and Recovery upgrades.
- **Science Tech Tree** — unlock parts, larger VAB build grid (`12x22` up to `26x70`), more active contract slots, higher recovery %, and orbital flight telemetry. Supports multiple trees via a dropdown selector when addons are installed.
- **52 Missions & Contracts** — 20 automatic one-time milestones + 32 repeatable/multi-step contracts (Suborbital, Orbital, Lunar, Mars, Deep Space) with a live checklist in flight.
- **KSP-Style Revert & Bankruptcy** — reverting to build refunds 100% of launch cost unless you went too far (`>100 km`, switched vessels, or left flight). First bankruptcy unlocks a one-time `$10,000` emergency grant; second bankruptcy is Game Over.
- **Addon Support (`.pack` + `.json`)** — load custom part packs with their own prices and tech trees, and inspect active addons from the **CareerMod Addons** button in the main menu.

---

## Installation

1. Download [`CareerMod.dll`](CareerMod.dll).
2. Open your Spaceflight Simulator `Mods` folder and create a folder named `CareerMod`.
3. Place `CareerMod.dll` inside:
   ```
   Spaceflight Simulator Game/Mods/CareerMod/CareerMod.dll
   ```
4. Launch the game and create a new world with **Career** selected.

---

## Installing Addons (`.pack` + `.json`)

For a custom part pack to work in CareerMod, **both files must have the exact same filename** (without extension):

1. Put the part pack `.pack` in:
   ```
   Spaceflight Simulator Game/Mods/Custom_Assets/Parts/<PackName>.pack
   ```
2. Put the matching CareerMod `.json` in:
   ```
   Spaceflight Simulator Game/Mods/CareerMod/addons/<PackName>.json
   ```
3. Launch the game and click **CareerMod Addons** in the main menu to confirm it shows up as `[ACTIVE]`.

Example ready-to-use addon config: [`addons/PicoSpace Utility Pack 1.6.1.json`](addons/PicoSpace%20Utility%20Pack%201.6.1.json)

---

## Creating Your Own Addons

Want to add support for another `.pack`? Use the companion in-game editor:

- **[CareerMod Addon Maker (`addon-maker/`)](addon-maker/README.md)** — download, installation, and step-by-step tutorial.

---

## Current Version

- **CareerMod**: `v4.1.2` — see [`CHANGELOG.md`](CHANGELOG.md)
- **CareerMod Addon Maker**: `v1.4.0` — see [`addon-maker/README.md`](addon-maker/README.md)
