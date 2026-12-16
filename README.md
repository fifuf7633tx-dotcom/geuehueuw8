# BATTLE ZONE 3D

Offline 3D battle royale prototype (Godot 4.3, GDScript, Android landscape). No internet, login, API key or server.
All visuals are procedural primitives and all sounds are generated in code, so there are no external or copyrighted assets.

## Status
UNTESTED: this code was written without a Godot editor available. Open it in Godot 4.3 and fix any parse errors first.

Implemented: menu with 3D preview, 4 modes, 50 fighters (up to 49 bots, bots fight each other),
raycast shooting with headshots, 5 guns + knife, loot and auto pickup, medkit/armor/ammo,
safe zone with phases and damage, minimap, HUD, multi-touch controls, local save, settings, GitHub Actions APK build.

Not implemented: vehicles, airdrops, bridges, stairs, weapon attachments, inventory screen,
outfits, music, animations, LOD/occlusion/object pooling, NavigationMesh (bots steer directly and use stuck-jump).

## Run
Open the folder in Godot 4.3 and press Play. Desktop: WASD, Space, Shift, R, F to fire, mouse drag to look (touch emulation).

## Build APK
Push to GitHub. The "Android APK Build" workflow uploads the APK as an artifact.

## Credits
Character model: "Casual Character" by Quaternius (CC0 1.0), https://poly.pizza/m/kZ3DmIoGip
Stored in assets/models/. If the character faces backwards, change MODEL_YAW in scripts/gameplay/character_model.gd (PI or 0).
If the .glb is missing, the game falls back to a built-in box character.
