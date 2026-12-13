# Remote Docks for Vox Populi

**Build ships from inland cities without settling directly on the coast.**

Remote Docks is an unofficial gameplay add-on for *Sid Meier's Civilization V* with Vox Populi 5.4.8. It introduces a worker-built coastal improvement that gives nearby inland cities access to naval production while preserving the normal behavior of coastal cities.

> **Compatibility:** Vox Populi **5.4.8** · EUI edition · Windows · standard 22-civilization DLL · single-player. Public release **v1.0.0** (development revision R4.1; in-game mod version 1).

## Features

- **Remote Dock improvement:** unlocked at Sailing and built by workers on eligible coastal land tiles in your territory.
- **Shared naval access:** an active dock can serve every eligible inland city you own within five hexes, independently of which city owns or works its tile. Newly founded cities can use existing docks when in range.
- **Naval production:** eligible inland cities can train and purchase non-trade naval units, including work boats where otherwise permitted. Cargo Ships and naval trade routes still require normal coastal access. Existing coastal cities retain Vox Populi's normal naval production behavior.
- **Launch selection:** click a map anchor to choose where ships launch. A bright anchor indicates that the dock is selected by at least one city or as the Great Admiral destination; a grey anchor indicates an unselected or unavailable dock. If a dock serves multiple cities, a small menu lets you select the city without changing its neighbors' launch preferences.
- **City screen:** use the Launch dock button to cycle between available docks; a cyan tile highlight and camera focus identify the selected location.
- **Great Admirals:** when you have no normal coastal city, dock selection also sets a player-wide Admiral spawn preference. With a normal coastal city, standard VP behavior is retained.
- **Combat and defense:** ships can enter and fight from active docks. Docks inherit the Fort defense modifier and pillage behavior; enemy military units can pillage them, including eligible naval units. A damaged dock cannot be used until repaired. Occupied launch points can delay production.
- **AI integration:** the modified gamecore includes dock construction, naval positioning, defense, and pillage logic for AI players. AI decision-making is experimental and is not guaranteed to be optimal.
- **No additional economic yield:** docks do not connect resources, grant improvement yields, or turn an inland city into a normal coastal city. They use no 3D landmark model in this release; the anchor icon marks the tile.

## Requirements

| Component | Supported configuration |
|---|---|
| Civilization V | Windows version 1.0.3.279, all expansions and DLC required by VP |
| Vox Populi | Exactly **5.4.8**, with Community Patch v151 and Vox Populi v17 |
| Enhanced User Interface | The EUI installation bundled with VP 5.4.8 and its `(3a) VP - EUI Compatibility Files` v1 mod |
| Game mode | Single-player, standard DLL (not the 43-civ variant) |

Install VP from its [official releases](https://github.com/LoneGazebo/Community-Patch-DLL/releases) or follow the [CivFanatics installation guide](https://forums.civfanatics.com/threads/community-patch-how-to-install.528034/). Remote Docks is not a standalone replacement for VP.

## Installation

**Players do not need Python, Visual Studio, a compiler, or any development scripts.** Download the precompiled release archive `Remote_Docks_VP_5.4.8_v1.0.0.zip` from this repository's Releases page. Do not download GitHub's automatically generated source ZIP for normal gameplay.

1. Install a clean copy of **VP 5.4.8 with EUI** and confirm it works. Close the game. Remove any existing Remote Docks development mod folder after backing it up outside MODS.
2. Open your Documents folder, then `My Games\Sid Meier's Civilization 5\MODS`. Back up `(1) Community Patch` and `(3a) VP - EUI Compatibility Files` **outside** the MODS folder. Also back up your saves.
3. Extract the release ZIP directly into `MODS`. Allow the existing Community Patch and EUI folders to merge and overwrite matching files. Do **not** delete the original VP folders; the release contains only their changed files. Do not copy only the Remote Docks folder.
4. Delete the contents of `My Games\Sid Meier's Civilization 5\cache` while the game is closed. This lets Civ V rebuild its mod database.
5. Start the game and open **MODS**. Enable `(1) Community Patch`, `(2) Vox Populi`, `(3a) VP - EUI Compatibility Files`, and `Remote Docks for VP`. Click Next and start a new game.

After extraction, the relevant folder structure should look like this (other original VP files remain in place):

```text
MODS/
├── (1) Community Patch/
│   ├── (1) Community Patch (v 151).modinfo
│   ├── CvGameCore_Expansion2.dll          # Remote Docks build
│   └── ...                              # existing Community Patch files
├── (2) Vox Populi/                      # unchanged
├── (3a) VP - EUI Compatibility Files/
│   ├── (3a) VP - EUI Compatibility Files (v 1).modinfo
│   ├── LUA/
│   │   ├── CityView.lua
│   │   ├── CityView.xml
│   │   └── CityView_small.xml
│   └── ...                              # existing EUI compatibility files
└── Remote Docks for VP (v 1)/
    ├── Remote Docks for VP (v 1).modinfo
    ├── RD_Data.sql
    ├── RD4_MapIcons.lua
    ├── RD4_MapIcons.xml
    ├── RD4_AnchorOn.dds
    └── RD4_AnchorOff.dds
```

The standard VP EUI DLC folder (`Assets/DLC/UI_bc1`) is not modified by this release. The ZIP is an overlay for the existing MODS directory, not a second DLL mod. Only one gamecore DLL can be active.

## How to play

1. Research **Sailing**, then select a worker on an eligible coastal land tile and construct a Remote Dock.
2. Open an inland city within five hexes of the dock. Eligible naval units become available when their normal technology and production requirements are met.
3. Click the dock's anchor on the world map to set its launch location. For shared docks, choose the relevant city from the menu. Click outside the menu to dismiss it.
4. Alternatively, use **Launch dock** in the city screen to cycle through available docks and highlight the current location.
5. Keep your launch tile clear if you want to complete a ship. Repair pillaged docks to restore naval access.

## Compatibility and saves

- Start a **new game** when installing Remote Docks for the first time. Existing unmodified VP saves are not supported because the custom DLL adds serialized city and player fields and the mod adds an improvement.
- Public v1.0.0 retains the mod UUID but uses in-game version 1 and MinCompatibleSaveVersion 1. Development saves made with version 2 are not supported. Remove any previous Remote Docks development folder (especially version 2) before installing, and start a new game.
- Other mods that replace the Community Patch DLL are incompatible unless their changes are specifically merged into this DLL. Mods that replace the same CityView files or world-map UI may also conflict.
- Other VP versions, the non-EUI configuration, the 43-civilization variant, multiplayer, and macOS/Linux are not supported by this release. No broad compatibility guarantee is made for third-party mod combinations.
- The development build was tested in Windows single-player with save/load and multi-turn gameplay. The public v1 metadata and fresh-install package still require a clean-install smoke test. R4/R4.1 UI behavior was tested by the maintainer; not every naval combat, AI or edge-case combination has been exhaustively verified.

## Troubleshooting

| Problem | What to check |
|---|---|
| No launch options / no dock anchors | Make sure all four mods are enabled and the ZIP's Community Patch DLL and EUI files were merged into their existing folders. |
| Game closes when clicking Next | Check that VP is exactly 5.4.8 with the standard DLL. Disable other DLL and UI mods and retest. |
| Save says required mods are missing | Load from the MODS menu with the same mod set. Ensure the supplied `.modinfo` files were copied along with the DLL and clear the mod cache. Do not change mod IDs or versions. |
| City cannot use a dock | Verify it is an eligible inland city, the dock is owned by your player, is within five hexes, and is not pillaged. Naval trade units are excluded. |
| A ship does not launch | Check that the selected berth has room for the unit and that the unit's usual requirements are met. |

When reporting a bug, include the VP version, enabled mods, reproduction steps, screenshots, and relevant `Lua.log`, `Database.log`, `GameCore.log` or `modding.log` files from the Civ V Documents directory. A save file can help reproduce gameplay issues. Review logs and saves for personal information before posting them publicly.

## Uninstalling

Close the game. Remove `Remote Docks for VP (v 1)` from MODS and restore the original Community Patch and EUI compatibility folders from your backups, or reinstall the matching official VP release. Clear the cache again. Disabling Remote Docks alone does not restore the original DLL or CityView. Do not load a Remote Docks save using the unmodified VP DLL.

## Source and development

Remote Docks changes the VP 5.4.8 C++ gamecore and exposes dock APIs to Lua. R4 and R4.1 use the same native R3 DLL; the later revisions only change the UI, artwork references and packaging.

The corresponding modified source, original upstream notices, and native MSVC build instructions are provided with the release as `Remote_Docks_VP_5.4.8_v1.0.0_Source.zip`. The maintainer toolkit also includes the cumulative C++ patch, source hashes, UI/SQL payload, and release packaging script. See `BUILD.md` in the source/toolkit for reproduction instructions. The maintainer toolkit includes a local DLL privacy scanner; review its results before publishing binaries. Users installing the precompiled release do not need to build anything.

## Credits and license

- **Vox Populi / Community Patch Project** — Gazebo, the CivFanatics Community Patch Project team, and all upstream contributors. [Upstream repository](https://github.com/LoneGazebo/Community-Patch-DLL).
- **Enhanced User Interface (EUI)** — bc1 and contributors; the adapted CityView files preserve their upstream notices.
- **Civilization V and its SDK** — Firaxis Games / 2K.

Remote Docks is an independent, unofficial modification and is not affiliated with or endorsed by the upstream teams, Firaxis or 2K. VP-derived code is provided under the upstream GNU GPL v3 terms. See `VP_License.rtf` for the original license and Community Patch Project notices. The game and its DLC are not included. This add-on is provided free of charge, as-is, without warranty.
