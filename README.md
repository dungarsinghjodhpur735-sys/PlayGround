# Neon Harbor

**Neon Harbor** is an original, browser-playable 3D open-city action-adventure prototype. It uses procedural Three.js geometry and original primitive-built characters/vehicles—no borrowed game maps, characters, logos, music, or paid assets.

## Run

Serve this folder over HTTP (ES modules do not load from `file://`):

```bash
python3 -m http.server 3002
```

Then open [http://localhost:3002](http://localhost:3002). The game loads Three.js from jsDelivr, so an internet connection is required. There is no Android APK/export pipeline in this browser prototype.

## Play

- **W A S D** or **arrow keys** — move / drive
- **Shift** — sprint on foot
- **Space** — jump
- **E** — enter or exit the coupe; pick up / deliver a contract
- **Mouse drag** — orbit camera
- **Esc** or the pause icon — pause
- On touchscreens, use the virtual stick and action buttons.

Accept **A Quick Favor** on the HUD, go to the green waterfront marker and press **E**, then deliver the package at the orange Lantern Market marker. Completion awards $450. Progress is saved locally on the device.

## Implemented prototype systems

- A procedurally generated, traversable multi-district city with roads, sidewalks, buildings, port, trees, streetlights, traffic and pedestrians.
- Third-person on-foot movement, sprint stamina, jump, a controllable coupe with arcade driving, enter/exit, speed readout and chase camera.
- A complete short pickup-and-delivery contract, cash/health HUD, tracking minimap, interaction prompts and local save/continue.
- Main menu, pause/save flow, graphics presets, day/night lighting cycle, and mobile touch controls.

This is a playable vertical slice, not the full AAA scope in the request. It does **not** yet include mission chains, advanced traffic/police AI, combat, interiors, vehicle damage, audio, character customization, weather, or Android packaging. The small prototype intentionally avoids presenting those unimplemented systems as finished.
