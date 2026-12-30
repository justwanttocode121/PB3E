# PB3E

Two standalone Windows tools for Payback 3 on PC:

- **PB3E.exe** - launcher and mod manager (profiles, load order, asset explorer, radio editor, save backups, logs).
- **PB3E_Mod_Studio.exe** - simple Windows tool for writing, compiling (`.cpp` to `.pb3.dll`), and testing ScriptHook plugins.

Nothing in this repo contains game files, APKs, game assets, or pre-installed mods. You bring your own copy of the game and whatever mods you want to use.

---

## How to Download

1. Open the [Releases page](https://github.com/justwanttocode121/PB3E/releases/latest).
2. Under **Assets**, download:
   - `PB3E.exe` if you just want to launch the game and manage mods.
   - `PB3E_Mod_Studio.exe` if you also want to make your own `.pb3.dll` plugin mods.
3. Put the `.exe` file(s) in any folder you like (for example `C:\Tools\PB3E\`). No installer is needed.
4. **Windows SmartScreen note:** Because these `.exe` files are not code-signed, Windows Defender might show a blue "Windows protected your PC" popup the first time you open them. Click **More info** and then **Run anyway**.

---

## How to Use PB3E.exe (Launcher & Mod Manager)

### First-Time Setup
1. Double-click `PB3E.exe`.
2. If you already have the PC port installed on your machine, PB3E will detect it automatically and the main button will say **PLAY**.
3. If no game `.exe` is detected yet, the main button will say **INSTALL**:
   - Click **INSTALL** (or **Install / Select .exe** in the left sidebar at any time).
   - In the **Locate .exe** tab, click **Browse...**, pick your game `.exe` (or the folder containing `pb3_m4.exe`), and click **Install / Use Selected .exe**.
   - If you want to build a local `.exe` from your own legally obtained Android `.apk` or `arm64-v8a .so`, switch to the **Build from APK / .so** tab, select the file, and click **Build & Install (.exe)**.
4. Once your `.exe` is set, the button switches to **PLAY**.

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

## How to Use PB3E_Mod_Studio.exe (Making Plugin Mods)

`PB3E_Mod_Studio.exe` lets you create C++20 ScriptHook plugins (`.pb3.dll`) without having to type `clang++` commands or write `mod.json` by hand.

### Requirements
- A local `clang++` compiler (either the one bundled with the PC port or LLVM installed on Windows; you can also set the `PB3_CXX` environment variable to point to `clang++.exe`).

### Step-by-Step: Make Your First Plugin
1. Open `PB3E_Mod_Studio.exe`.
2. In **1. New Mod Wizard**:
   - Type a **Mod Name**, **Author**, **Version**, and pick a **Category**.
   - Pick a **Starter Template**:
     - `Blank Plugin (on_tick)` - runs code every frame.
     - `Hotkey Action (Press F6)` - triggers your code when you press `F6` in-game.
     - `Combat Hook (Damage & Death)` - runs callbacks when NPCs/players take damage or die.
   - Click **Create Mod Project & Open in Editor**. This creates the folder, `mod.json`, and your starter `.cpp` file.
3. In **2. Code & Build (.pb3.dll)**:
   - Edit the C++ code in the editor (or open the `.cpp` in VS Code / Notepad and reload it).
   - Click **Build .pb3.dll** to test-compile it and check the **Compiler Output** box at the bottom.
   - Click **Build & Install to Launcher** to compile and automatically copy the mod into `%LOCALAPPDATA%\payback3-up\mods\<your_mod>\`.
4. Open `PB3E.exe`, go to **MODS**, enable your new mod, and click **PLAY**.
5. In **3. SDK Reference & Logs**:
   - Check the quick reference for `PB3HostAPI` calls, verified offsets, and key codes.
   - Click **Refresh Log** after running the game to read your `api->log(...)` messages from the latest `scripthook.log`.

### Sharing a Mod You Made
Zip up your mod folder (containing `mod.json` and `plugins/<your_mod>.pb3.dll`, plus any `assets/` or `config/` files you added) and send the `.zip` to others. They can drop it straight into `PB3E.exe`.

---

## Credits
- Launcher backdrop photo: Aerial Lower Manhattan skyline by Keeyahtay Lewis, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) via Wikimedia Commons.
