# BATTLEZONE FPS

An original, browser-playable first-person survival shooter prototype. It is a learning project and a foundation for a later native Unity/C# PC and Android build.

## Run locally

1. Install [Visual Studio Code](https://code.visualstudio.com/) if you do not already have an editor.
2. Clone this repository and open its folder in VS Code.
3. Install the free **Live Server** extension in VS Code.
4. Right-click `index.html` and choose **Open with Live Server**.
5. Open the local address shown by VS Code in a modern browser with WebGL support.

Alternative: if Python is installed, run `python -m http.server 5173` in the project folder and open `http://localhost:5173`.

This is a static, single-file prototype: no `npm install` or build step is required. Internet access is required to load Three.js from the CDN.

## Controls

- PC: WASD move, mouse look, Shift sprint, C crouch, left-click fire (hold for VX-9 automatic fire), right-click aim, R reload, E collect, G throw grenade, 1/2/3 switch weapons.
- Touch: left joystick to move, drag the right side to look, FIRE, AIM, R, SWAP and contextual PICKUP buttons.
- Match: eliminate all hostile bots before the five-minute clock expires and stay inside the contracting safe area.

## Dependencies and licenses

- [Three.js 0.160.0](https://threejs.org/) is loaded as an ES module from [jsDelivr](https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js). Three.js is distributed under the [MIT License](https://github.com/mrdoob/three.js/blob/dev/LICENSE). The CDN is an external runtime dependency; no API key or paid service is used.
- The arena geometry, prototype code, HUD and generated Web Audio tones in this repository are original project work. No third-party game characters, maps, music, sound recordings or proprietary assets are included.
- Browser audio is generated at runtime using the Web Audio API; there are no audio-file dependencies.

## Current milestone

Prototype 16 adds a procedural 3D operator inspection model to the pre-deployment loadout screen. The model is generated from original Three.js primitives at runtime and can be rotated by dragging the preview. It displays the selected operator uniform colours, helmet, armour vest, equipment pouches and backpack. The model preview shares the existing WebGL renderer through a viewport/scissor region, avoiding a second WebGL context. No external model files, paid services or additional dependencies are used. The previous Prototype 15 loadout effects and browser-local save remain in place.

Prototype 15 adds a pre-deployment operator loadout that is saved in the browser's local storage on the current device:

- **Operator skin:** Forest, Dust or Slate. The choice changes the visible first-person sleeve material; these are simple original procedural colours, not imported skins.
- **Helmet:** Standard or Ballistic. The Ballistic helmet reduces incoming damage by 10%.
- **Armour vest:** Light starts with 90 maximum armour and gives an 8% movement boost; Standard starts with 100 maximum armour and normal movement; Reinforced starts with 125 maximum armour but reduces movement speed by 6%.
- **Backpack:** Compact carries up to 2 medical kits and 2 armour plates; Field carries 3 of each; Ranger carries 4 of each.

The selected loadout is applied at deployment. Armour pickups and the field-kit HUD use the selected backpack and vest capacities. These choices reset neither the user's saved preferences nor the previous field-loot and consumable systems. The browser-only save is local to that browser/device; it is not a cross-device account.

## Known limitations

- Loadout preferences are stored locally in the browser, not on a server or player account.
- Helmet protection currently reduces all incoming damage by 10%; separate head-hit detection and helmet durability are not implemented.
- The full 3D operator is currently a pre-match inspection model; the live FPS camera still uses first-person arms and does not switch to a third-person body view.
- Backpack capacity applies equally to medical kits and armour plates; item weight, different inventory grids and attachment compatibility are not implemented.
- Ammo pickups still replenish the currently equipped weapon's reserve immediately; ammo type selection and per-weapon loot matching are not implemented.
- Loot drops remain random and are not governed by rarity or a loot table editor.
- Supply crates are procedural geometry; weapon handling is still an arcade-style hitscan approximation and bots use lightweight tactical state adjustments.
- Procedural grass, soil and rocks are visual dressing only and do not affect collision.
- This is not online multiplayer. A future multiplayer version needs a dedicated authoritative server or separate networking backend for movement, hit validation, matchmaking and anti-cheat.
- Browser performance and touch controls vary by device. Test on target Android phones and desktop browsers before treating a milestone as stable.
