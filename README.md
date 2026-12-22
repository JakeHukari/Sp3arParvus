# <p align="center">Sp3arParvus</p>

<p align="center">
  <strong>Advanced Developer & Debugging Suite for Lua Games</strong><br>
  <em>Performance-optimized, client-sided tools for environment analysis, bug hunting, and interaction testing.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/JakeHukari/Sp3arParvus?style=for-the-badge&color=fc95af" alt="Stars">
  <img src="https://img.shields.io/github/forks/JakeHukari/Sp3arParvus?style=for-the-badge&color=fc95af" alt="Forks">
  <img src="https://img.shields.io/github/license/JakeHukari/Sp3arParvus?style=for-the-badge&color=fc95af" alt="License">
  <img src="https://img.shields.io/badge/version-4.3.0-fc95af?style=for-the-badge" alt="Version 4.3.0">
  <a href="https://discord.gg/KJuxMnBFqB"><img src="https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white&color=fc95af" alt="Discord"></a>
</p>

## Overview

Sp3arParvus is a **free, open-source**, comprehensive Lua debugging suite designed for Roblox developers and QA testers. It empowers creators to inspect game environments, test interaction limits, monitor performance, and validate network boundaries in real-time. With a minimal performance footprint and an MIT license, Sp3arParvus provides an intuitive UI to manage game states safely without interrupting development. Whether you need ESP-style player visualization, humanoid/NPC editing, collision debugging, or a free-cam for map traversal- its all included in one loadstring.

### UI Demo

<p align="center">
  <img src=".github\Sp3arParvusUI.png" width="800" alt="Sp3arParvus UI Mockup">
  <br>
</p>

## How to Use

Copy the loader script below:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/JakeHukari/Sp3arParvus/refs/heads/main/Sp3arParvus.lua", true))()
```

Execute the script in your testing environment workspace. 

> [!TIP]
> **Safe Mode:** Sp3arParvus includes a built-in `SAFE_MODE` flag at the top of the script. By default, `SAFE_MODE = false`. Set this to `true` to safely disable high-risk input simulation features (like automated clicks or instant position changes) to prevent triggering Roblox's automated anti-cheat systems during routine development testing.

## Features

### Interaction & Input Testing
*   **Advanced Target Tracking (Aim-Lock)**: Sophisticated viewport tracking to automatically focus the camera on nearby targets, simulating player focus. Includes independent attraction strength settings for player humanoids vs. non-player humanoids (NPCs, animals, mobs), customizable target groups (Head, Torso, Limbs), humanoid-area or part-center lock modes, nearby World Humanoid tracking, player-over-world humanoid prioritization, a dynamic Workspace Target Browser for tracking any non-player items or folders, and Field of View (FOV) limits.
*   **Target Prioritization**: Prioritize specific players or entire teams. Prioritized targets will be locked onto preferentially over other players.
*   **Blacklist & Visibility Rules**: Configure rules to bypass blacklist priorities if a target is occluded or far away, and optionally target blacklisted players through terrain.
*   **Input Simulation**: Automated click simulation for testing UI interactions, hitboxes, and event triggers without manual repetition.
*   **Mouse Mode Switcher**: Instantly switch mouse/cursor mode between **Center-Locked** (mouse movement turns camera and character to aim weapons and interact with the physical game world) and **Free-Move / Unlocked** mode (mouse cursor is unlocked and visible to click on-screen GUI elements, menus, dialogs, and HUD buttons) by pressing **Right-Alt + Left-Alt** at the same time.
*   **Target Indicators**: Dynamic Indicators on target parts that turn **Red** when focused by the camera tracking system.
*   **Position-Force**: Instantly move your humanoid in any direction using direction inputs.

### Visuals & Analytics
*   **Gh0st Mode**: Removes obstructive UI elements to provide a cleaner debugging experience.
*   **Center-Dot (Crosshair Overlay)**: A tiny white GUI dot that follows your mouse position (in free-mouse mode) or viewport center (when mouse is center-locked) to show the exact aim/cursor point in environments where standard cursors or crosshairs are hidden. Enabled by default; toggled in Visuals settings.
*   **Player Visualization**: Full humanoidHitbox rendering, playerTags with user info, worldDistance tracking, and playerTeam identification.
    *   **Distance-based Sorting**: Color-coded proximity: **Pink** (Closest), **Red** (≤750 studs), **Yellow** (≤1875 studs), and **Green** (>1875 studs).
    *   **Health HUD**: Numerical health display and real-time health bars on player nametags.
    *   **Equipped Item Viewer**: View the currently equipped items being held by nearby players.
    *   **Customizable Outlines & Lock-On Indicator**: Color pickers for player humanoid hitbox outlines and active camera tracking target lock-on indication.
*   **World Humanoid & Workspace Target Visualization**: Dedicated toggles to render 3D outlines and two-line name + stud-distance nametags on nearby World Humanoids and any items/folders selected in the Workspace Target Browser, complete with a configurable humanoid detection distance slider, an indicator/label opacity slider, and custom HSV/Hex group color pickers.
*   **Closest Player Tracker**: Real-time HUD displaying the nearest player's name and worldDistance.
*   **Local Health HUD**: Compact display of your current character health and max health.
*   **worldLighting Modifiers**: Toggle `Fullbright` (maximum brightness, no shadows/fog) or `FullDark` (minimum brightness) to test visibility in extreme lighting conditions.
*   **World Lighting Editor**: Live editor for all Lighting and atmospheric properties including Bloom, Color Correction, Sun Rays, and Depth of Field.
*   **[Any-Item-ESP](https://github.com/JakeHukari/Any-Item-ESP)**: Create visual markers for any item, folder, or instance group in your workspace to track spawns and replication.

### Developer Utilities
*   **PlayerPage**: Comprehensive player management including prioritizing, whitelisting, blacklisting, and team controls. Includes detailed property viewing, live data explorer property locking, and spectating for testing moderation and replication, along with join/leave notifications for tracked players.
*   **Item Panel**: Full-featured Backpack & Inventory Manager / Item Data Tester supporting Force CoreGui Backpack override, direct equip/unequip, global Force-Unequip & cursor unlock (`Ctrl + M`), multi-target browsing (`LocalPlayer`, other players respecting `DNR`, `StarterPack`, `ReplicatedStorage`, `Workspace`, and custom inventory folders), live inspection & editing of Tool/Handle properties, Attributes, `ValueBase` descendants, opt-in `ModuleScript` config scanning, per-item revert/lock controls, and client-side tool cloning & path copying.
*   **World Humanoid Editor**: Edit properties (WalkSpeed, JumpPower, Health, etc.) of any non-local Humanoid or NPC to test AI behavior and limits. Includes a Preset Manager for batch NPC editing with configurable target modes and update rates.
*   **Br3ak3r (Collision Debugger)**: Isolate map geometry, remove physical obstacles, and disable collisions to analyze map structure and walk through walls.
*   **H1ghL1ghter**: Highlight specific parts and instantly retrieve their full workspace paths.
*   **D3v Tool**: Real-time HUD displaying World Time, Local Player Coordinates (LPC), and Mouse Coordinates (LMC).
*   **Waypoint System**: Create and manage custom 3D map markers visible from anywhere in the scene.
*   **Free-cam**: Cinematic, detached camera exploration for map scouting and recording.
*   **Performance Monitor**: Real-time FPS, ping, memory usage, and custom object counts (Broken/Highlighted instances).
*   **Humanoid Editor**: Directly override your LocalPlayer's humanoid properties (WalkSpeed, JumpPower, MaxSlopeAngle) to test movement edge cases.
*   **Anti-AFK**: Built-in mechanism to prevent idle disconnections during long observation sessions.
*   **Scroll-unlocker**: Dynamically unlocks camera zoom limits, useful for surveying large maps.
*   **Config System**: Save and load named profiles (Universal or Per-Game by PlaceId) with AutoLoad, Save Modifier filtering, and profile management.
*   **Utilities**: Built-in toggles for Q-Teleport, Rejoin Server, Unload Script, and Force Reload.

## Shortcut Keys

### UI & Configuration
*   **Open / Close Menu**: `CapsLock`
*   **Gh0st Mode**: `Ctrl + G`
*   **Rejoin Server**: `Ctrl + R`
*   **Complete Reload**: `Ctrl + Shift + R`
*   **Unload Sp3arParvus**: `Ctrl + U`

### Interaction & Testing
*   **Mouse Mode Switcher**: `Right-Alt + Left-Alt` (Switch between Center-Locked and Free-Move Unlocked mouse)
*   **Toggle Player Camera Tracking**: `Ctrl + ~`
*   **Aim-Lock Tracking Lock-on**: Hold `Right Mouse Button` (When "Always Active" is OFF)
*   **Toggle World Humanoid Tracking (Lock)**: `Ctrl + H`
*   **Toggle Headshot Only**: `Ctrl + Shift + H`
*   **Mouse Teleport**: `Ctrl + Q` to teleport to mouse position
*   **Teleport to Last Waypoint**: `Ctrl + Y`
*   **Position-Force**: `Ctrl` + `Up↑`, `Down↓`, `Left←`, `Right→` (Arrow keys)
*   **Position-Force (Forward/Back)**: `Ctrl + Shift` + `Up↑`, `Down↓`

### Visuals & Analytics
*   **[Any-Item-ESP](https://github.com/JakeHukari/Any-Item-ESP)**: `Ctrl + E`
*   **Fullbright**: `Ctrl + F`
*   **FullDark**: `Ctrl + N`
*   **Information Display**: `Ctrl + .` (Period)
*   **Free-cam Toggle**: `Ctrl + P`

### Waypoints & Mouse Bindings
*   **Create Waypoint**: `Ctrl + Middle Mouse Button`
*   **Delete Waypoint**: `Ctrl + Middle Mouse Button` (On existing waypoint)
*   **Teleport to Last-Created Waypoint**: `Ctrl + Y`
*   **Delete all existing waypoints**: `Ctrl + Shift + Middle Mouse Button`
*   **Br3ak3r (Break Object)**: `Ctrl + Left Click`
*   **H1ghL1ghter (Highlight Object)**: `Ctrl + Shift + Left Click`
*   **Undo Br3ak3r / Break via Scroll**: `Ctrl + Shift + Scroll Up / Down`
*   **Scroll Unlocker Range Expand**: Hold `Ctrl` while scrolling

### Developer Utilities
*   **PlayerPage**: `Ctrl + K`
*   **Item Panel**: `Ctrl + J`
*   **Force Unequip & Unlock Cursor**: `Ctrl + M` (Unequips stuck tools and unlocks a center-locked mouse/camera)
*   **Br3ak3r**: `Ctrl + B` to **Toggle** tool, `Ctrl + Z` to **Undo** last break, `Ctrl + X` to **Clear All** breaks
*   **H1ghL1ghter**: `Ctrl + Shift + Z` to **Undo** last highlight, `Ctrl + Shift + X` to **Clear All** highlights

### Free-cam Controls
*   **Free-cam Toggle**: `Ctrl + P`
*   **Camera Movement**: `W`, `A`, `S`, `D`, `Q` (Down), `E` (Up)
*   **Humanoid Movement**: `U`, `H`, `J`, `K`, `Space` (Jump)
*   **Camera Speed Clutch**: `Left Shift`
*   **Fov Control**: `Mouse Wheel`
*   **Humanoid Crash (Ragdoll)**: `I`
*   **Reset Humanoid**: `Y`
*   **Camera Speed**: `↑/↓ (Arrow keys)`
*   **Teleport Humanoid to Camera Position**: `T`

## Community & Contributing

Any contributions are welcome! If you have ideas for new features, found any bugs, or want to discuss development, join our community:
- [Official Discord Server](https://discord.gg/KJuxMnBFqB) - For help, suggestions, and development-related discussion.
- [Contributing Guidelines](.github\CONTRIBUTING.md)
- [Bug Report Template](.github/ISSUE_TEMPLATE/bug_report.md)
- [Feature Request Template](.github/ISSUE_TEMPLATE/feature_request.md)
- [Licensed under MIT](LICENSE)

## Disclaimer

**For educational and development purposes only.** Sp3arParvus is strictly intended for game developers, QA testers, and researchers to understand Lua environment interactions, test anti-cheat measures, and debug their own games. Misuse of this tool on games where you lack explicit permission may violate Terms of Service.

## Related Projects

- **[Any-Item-ESP](https://github.com/JakeHukari/Any-Item-ESP)** — Standalone ESP module integrated into Sp3arParvus for visual tracking of any workspace instance.
- **[Parvus](https://github.com/AlexR32/Parvus)** — The aim logic behind Sp3arParvus was inspired by the Parvus project by [@AlexR32](https://github.com/AlexR32).

---

<p align="center">
  Made by <a href="https://github.com/JakeHukari">Me</a><br>
  Special thanks to <a href="https://github.com/AlexR32">@AlexR32</a> (creator of Parvus)
</p>
