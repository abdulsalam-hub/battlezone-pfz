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
- Touch: left joystick to move, drag the right side to look, FIRE, AIM, R and SWAP buttons.
- Match: eliminate all hostile bots before the five-minute clock expires and stay inside the contracting safe area.

## Dependencies and licenses

- [Three.js 0.160.0](https://threejs.org/) is loaded as an ES module from [jsDelivr](https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js). Three.js is distributed under the [MIT License](https://github.com/mrdoob/three.js/blob/dev/LICENSE). The CDN is an external runtime dependency; no API key or paid service is used.
- The arena geometry, prototype code, HUD and generated Web Audio tones in this repository are original project work. No third-party game characters, maps, music, sound recordings or proprietary assets are included.
- Browser audio is generated at runtime using the Web Audio API; there are no audio-file dependencies.

## Current milestone

Prototype 12 focuses on combat polish and a richer battlefield while keeping the original browser prototype lightweight and dependency-free beyond Three.js. The weapon roster now includes the VX-9 assault rifle, P9 sidearm and SR-7 marksman rifle, each with its own magazine/reserve ammunition, damage, fire interval, spread, recoil and reload timing. Holding fire operates the VX-9 automatic mode; the sidearm and marksman rifle are tap-fired. Aiming and crouching tighten shot spread, while sprinting increases it. Hit markers, impact flashes, muzzle flash, a damage vignette and bot flinch improve combat feedback.

Bots use class-based accuracy, react to hits with temporary suppression, and are prompted to reconsider cover after taking fire. Generated field-kit palettes, helmets and armour details make Scout, Rifleman and Brute silhouettes easier to distinguish. The arena now includes generated soil patches, grass tufts and rock clusters to break up the flat ground. All added terrain geometry and character variations are procedural; no third-party character or weapon art was downloaded.

## Known limitations

- Weapon handling is still an arcade-style hitscan approximation. There is no ballistic bullet drop, penetration simulation, weapon attachment system or physical magazine animation.
- Bot suppression and accuracy are lightweight state adjustments, not a full tactical perception or animation system. Navigation and cover selection still use the existing geometry-based planner.
- Procedural grass, soil and rocks are visual dressing only and do not affect player or bot collision. The main buildings remain the primary ballistic cover.
- This is not online multiplayer. A future multiplayer version needs a dedicated authoritative server or a separate networking backend for movement, hit validation, matchmaking and anti-cheat.
- Browser performance and touch controls vary by device. Test on target Android phones and desktop browsers before treating a milestone as stable.
