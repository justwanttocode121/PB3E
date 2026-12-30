# PB3E

Standalone Windows tools for Payback 3 on PC:

- **PB3E.exe** - launcher and mod manager (profiles, load order, asset explorer, radio editor, save backups, logs).
- **PB3E_Port_Builder.zip** - clean-room ARM64-to-Windows port builder (`PB3E_Port_Builder.exe` + `arm64_recomp.exe` + runtime files). Required if you want to build a Windows `.exe` from your own Android `.apk` or `arm64-v8a .so`.
- **PB3E_Mod_Studio.exe** - simple Windows tool for writing, compiling (`.cpp` to `.pb3.dll`), and testing ScriptHook plugins.

Nothing in this repo contains game files, APKs, game assets, or pre-installed mods. You bring your own legally obtained copy of the game and whatever mods you want to use.

---

## How to Download

1. Open the [Releases page](https://github.com/justwanttocode121/PB3E/releases/latest).
2. Under **Assets**, download:
   - **Both `PB3E.exe` AND `PB3E_Port_Builder.zip`** if you want to build/install your `.exe` from an `.apk` or `.so` (they work together).
   - If you already have a Windows game `.exe`, you only need `PB3E.exe` (though grabbing `PB3E_Port_Builder.zip` too enables the built-in builder tab).
   - `PB3E_Mod_Studio.exe` (optional) if you want to make your own `.pb3.dll` plugin mods.
3. Put `PB3E.exe` in a folder (for example `C:\Tools\PB3E\`).
4. **Extract `PB3E_Port_Builder.zip` right into that same folder** so you end up with:
   ```text
   C:\Tools\PB3E\
   ├── PB3E.exe
   ├── PB3E_Mod_Studio.exe   (optional)
   └── arm64pc-recomp\
       ├── PB3E_Port_Builder.exe
       ├── build\arm64_recomp.exe
       ├── builder_ui\pipeline.py
       └── runtime\
   ```
5. **Windows SmartScreen note:** Because these `.exe` files are not code-signed, Windows Defender may show a "Windows protected your PC" popup the first time you run them. Click **More info** and then **Run anyway**.

---

## How to Use PB3E.exe (Launcher & Mod Manager)

### First-Time Setup
1. Double-click `PB3E.exe`.
2. If you already have the PC port installed on your machine, PB3E detects it automatically and the main button says **PLAY**.
3. If no game `.exe` is detected yet, the main button says **INSTALL**:
   - Click **INSTALL** (or **Install / Select .exe** in the left sidebar at any time).
   - **Option A - Locate .exe tab:** Click **Browse...**, pick your existing game `.exe` (or folder containing `pb3_m4.exe`), and click **Install / Use Selected .exe**.
   - **Option B - Build from APK / .so tab:** Make sure you extracted `PB3E_Port_Builder.zip` next to `PB3E.exe` first. Pick your own `.apk` or `arm64-v8a .so` file and click **Build & Install (.exe)**.
4. Once your `.exe` is set, the main button switches to **PLAY**.

### Installing and Managing Mods
1. Click **MODS** in the top navigation bar.
2. Drag and drop a mod `.zip` (or mod folder) into the list, or click **Import Mod**.
3. Toggle mods on/off with the switch on each card, and drag mods up or down to change load order (mods lower in the list overwrite earlier ones if they touch the same file).
4. Use the **Profile** dropdown to keep separate mod setups (for example `Default` vs `Vanilla`).
5. Pick **Modded**, **Vanilla**, or **Safe Mode** in the left sidebar and click **PLAY**:
   - **Modded** stages your enabled mods into a separate folder without touching your vanilla game files. If you have `.pb3.dll` plugins enabled, PB3E builds and caches the ScriptHook host executable automatically on the first launch; future launches are instant.
   - **Vanilla** launches the clean stock game with no mods.
   - **Safe Mode** launches with ScriptHook enabled but without loading plugins, useful if a plugin is causing a crash.

### Other Tabs
- **ASSETS:** Browse vanilla game files and see which mod overrides what.
- **RADIO:** Edit custom radio stations in `port.toml`.
- **SAVES:** Back up and restore your save files before trying new mods.
- **LOGS:** View recent run logs, FPS stats, and clear caches if needed.
- **SETTINGS:** Change paths, staging mode (`hardlink` vs `copy`), or theme.

---

## How to Use PB3E_Port_Builder.exe (Standalone Builder)

You can also run `arm64pc-recomp\PB3E_Port_Builder.exe` directly by itself:

1. Open `PB3E_Port_Builder.exe`.
2. In the **Build** tab, click **Browse...** next to **Input file** and select your `.apk` or `arm64-v8a .so`.
3. Click **Build PC Port (.exe)** — it automatically runs through Phases 1 to 5 (extract, audit, lift AArch64 + NEON to C++20, compile in parallel, link `.exe`).
4. When finished, click **Run Built .exe** or point `PB3E.exe` at the output `.exe`.

*(Note: compiling requires a local `clang++` compiler — LLVM on Windows or the `clang++` bundled with the PC port.)*

---

## How to Use PB3E_Mod_Studio.exe (Making Plugin Mods)

`PB3E_Mod_Studio.exe` lets you create C++20 ScriptHook plugins (`.pb3.dll`) without typing `clang++` commands or writing `mod.json` by hand.

### Step-by-Step: Make Your First Plugin
1. Open `PB3E_Mod_Studio.exe`.
2. In **1. New Mod Wizard**:
   - Type a **Mod Name**, **Author**, **Version**, and pick a **Category**.
   - Pick a **Starter Template**:
     - `Blank Plugin (on_tick)` - runs code every frame.
     - `Hotkey Action (Press F6)` - triggers your code when you press `F6` in-game.
     - `Combat Hook (Damage & Death)` - runs callbacks when NPCs/players take damage or die.
   - Click **Create Mod Project & Open in Editor**.
3. In **2. Code & Build (.pb3.dll)**:
   - Edit the C++ code in the editor (or open the `.cpp` in VS Code / Notepad and reload it).
   - Click **Build .pb3.dll** to test-compile it and check **Compiler Output**.
   - Click **Build & Install to Launcher** to compile and copy the mod into `%LOCALAPPDATA%\payback3-up\mods\<your_mod>\`.
4. Open `PB3E.exe`, go to **MODS**, enable your new mod, and click **PLAY**.
5. In **3. SDK Reference & Logs**:
   - Check the quick reference for `PB3HostAPI` calls, verified offsets, and key codes.
   - Click **Refresh Log** after running the game to read your `api->log(...)` messages from `scripthook.log`.

### Sharing a Mod You Made
Zip up your mod folder (containing `mod.json` and `plugins/<your_mod>.pb3.dll`, plus any `assets/` or `config/` files you added) and send the `.zip` to others. They can drop it straight into `PB3E.exe`.

---

## Credits
- Launcher backdrop photo: Aerial Lower Manhattan skyline by Keeyahtay Lewis, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) via Wikimedia Commons.
