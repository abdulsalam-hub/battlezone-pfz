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

Prototype 13 adds a field-loot loop to the single-player arena. Supply crates have distinct colour-coded silhouettes for ammunition, armour, medical kits and frag grenades. Walk within pickup range to see a contextual E prompt and collect with E on PC or PICKUP on touch devices. Enemy eliminations can drop a randomized supply crate; the minimap marks nearby field supplies. Dropped crates are cleared between rounds, while the original fixed starting supplies are restored. Ammo, armour, health and grenade capacity are capped to prevent unlimited stockpiling.

## Known limitations

- Loot drops are random and are not yet governed by rarity, inventory slots, weight or equipment compatibility.
- Supply crates are simple procedural geometry and are visual/interaction objects, not a full inventory interface.
- Weapon handling remains an arcade-style hitscan approximation; bots use lightweight tactical state adjustments.
- Procedural grass, soil and rocks are visual dressing only and do not affect collision.
- This is not online multiplayer. A future multiplayer version needs a dedicated authoritative server or separate networking backend for movement, hit validation, matchmaking and anti-cheat.
- Browser performance and touch controls vary by device. Test on target Android phones and desktop browsers before treating a milestone as stable.
