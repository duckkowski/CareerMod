# CareerMod Addon Maker (`v1.4.0`)

In-game visual editor for creating `.json` addons for **CareerMod** — price parts from `.pack` files and build custom Science Tech Trees without writing JSON by hand.

---

## Installation

1. Download [`CareerMod_addon_maker.dll`](CareerMod_addon_maker.dll).
2. Create a folder named `CareerMod_addon_maker` inside your SFS `Mods` directory.
3. Place the file at:
   ```
   Spaceflight Simulator Game/Mods/CareerMod_addon_maker/CareerMod_addon_maker.dll
   ```
4. Make sure the `.pack` you want to create an addon for is installed in:
   ```
   Spaceflight Simulator Game/Mods/Custom_Assets/Parts/<YourPack>.pack
   ```
5. Start the game — click **Addon Maker (F8)** in the top-right corner or press **`F8`** anytime.

---

## Step-by-Step Tutorial

### 1. Browse Your `.pack` Parts
- On the left side you'll see the **Explorer** tree:
  ```
  ▼ YourPack.pack
    ▼ Category
      • Part 1
      • Part 2
  ```
- Keep **Modded / .pack Parts Only** checked to hide vanilla SFS parts.
- Click **`+All`** next to a `.pack` (or a single category) to include all of its parts in your addon, or select parts one by one.

### 2. Fill in Addon Metadata (Top Bar)
- **Pack**: name of your pack.
- **Ver**: addon version (e.g. `1.0.0`).
- **Author**: your name (shown in CareerMod's **CareerMod Addons** menu).
- **Desc**: short description of the addon.

### 3. Configure Part Prices (`1. Part Editor` tab)
- Click any part in the left tree to inspect its real in-game ID, description, mass, and fuel capacity.
- Check **Include this part in Addon**, then set:
  - **Base Cost ($)** (or click **Auto-Price** for a mass-based starting estimate).
  - **Tier (0–5)**, **Scale with size**, and **Is Fuel Tank** (if it's a fuel tank, CareerMod prices the empty tank by dry mass + fuel per ton).
  - **Tech Node ID** (assign which tech node unlocks this part).

### 4. Build Your Tech Tree (`2. Tech Tree Builder` tab)
1. Enter a **Tree Name** and click **Create Tree** — you start with one clean **Root** block (cannot be deleted, fully editable).
2. **Move blocks**: click and drag any unlocked block on the canvas.
3. **Lock positions**: click **`FREE` / `LOCK`** on a block's top-right corner (or in the right inspector) so you don't accidentally drag it.
4. **Add connected blocks**:
   - Select **one block** (or multiple blocks using **`Ctrl`/`Shift` + Click** or toggling **`Multi-Select: ON`**).
   - Click **`+ Add Connected Node`** — a new block spawns automatically connected from all selected blocks.
5. Edit each block's **Title**, **Description**, **Science Cost**, **Parent Connections**, and **Unlocked Parts** in the right inspector.

### 5. Export & Activate in CareerMod
1. Click **`Export _extension.json`** in the top bar.
   - The file is saved to:
     ```
     Spaceflight Simulator Game/Mods/CareerMod_addon_maker/Exports/<Pack>_extension.json
     ```
   - *(You can also click **`Export _raw.json`** if you just want a full metadata dump of the `.pack` parts.)*
   - Previously exported `*_extension.json` files appear at the bottom of the left Explorer under **Saved .json Addons**, where you can expand their Parts / Tech Nodes or click **Load** to keep editing.
2. **To activate the addon in CareerMod**:
   - Copy your exported `.json` into:
     ```
     Spaceflight Simulator Game/Mods/CareerMod/addons/
     ```
   - **Important**: Rename the `.json` so its name matches the `.pack` file in `Mods/Custom_Assets/Parts/` **exactly**:
     ```
     Mods/Custom_Assets/Parts/PicoSpace Utility Pack 1.6.1.pack
     Mods/CareerMod/addons/PicoSpace Utility Pack 1.6.1.json
     ```
3. Launch the game and open **CareerMod Addons** in the main menu to verify it's listed as `[ACTIVE]`.
