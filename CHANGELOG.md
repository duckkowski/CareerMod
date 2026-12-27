# Changelog

## v4.1.2
- Fixed Tech Tree dropdown clicks being captured by the graph canvas underneath — switching to addon trees works immediately.

## v4.1.1
- Fixed **CareerMod Addons** button in the main menu not appearing on initial game launch.

## v4.1.0
- Replaced horizontal tree tabs with a clean dropdown tree selector in the Tech Tree window.
- Added **CareerMod Addons** button and window in the main menu listing all active, valid `.pack + .json` addons (with version, author, description, part/node counts, and matched filenames).
- Added `Version`, `Author`, and `Description` metadata fields to the addon `.json` format.

## v4.0.0
- Added `.pack + .json` addon loader (`Mods/Custom_Assets/Parts/<Name>.pack` paired with `Mods/CareerMod/addons/<Name>.json`).
- Automatically loads custom part prices, build menu locking, starter root unlocks, and separate tech trees for installed addons.

## v3.1.0
- Fixed safe landing detection on Earth return contracts (`Rocket.IsOnSurface` + terrain height fallback) and allowed staged return capsules to complete Earth landing steps.
- Active contract step progress now resets properly on Revert to Build, Revert to Launch, and new launches.

## v3.0.0
- Added 52 missions and contracts: 20 one-time milestones and 32 multi-step contracts (Suborbital, Orbital, Lunar, Mars, Deep Space).
- Added Mission Control window with category filters, active contract slots, and milestones tab.
- Added live contract step tracker and orbital telemetry (Apo/Peri) in the flight HUD.
- Fixed UI window Z-ordering (clicking a window brings it to the front) and blocked game camera/part input while interacting with mod windows.

## v2.0.0
- Added Technology Tree with panable graph UI and unlockable branches (Rocketry, Aero, Probes/Landing/Ion, Facilities).
- Locked unresearched parts in the build menu and blueprints; added live Build Area scaling via VAB upgrades.
- Fixed world list label to show `Mode: Career` and moved launch payment to actual launch confirmation so cancelling warnings does not charge funds.
- Added Debug Console (`F9`).

## v1.0.0
- Added separate Career world mode in Create World menu with per-world `CareerMod.json` saves (`$10,000` starting funds, `0 Science`).
- Added part & fuel pricing (`career_config.json`), launch cost deduction, Earth recovery refunds, KSP-style revert locking, and bankruptcy handling.
