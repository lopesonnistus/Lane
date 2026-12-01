# LANE — Motion-Controlled Bowling

LANE is a browser 3D ten-pin bowling game. The display device runs the Three.js scene and Rapier physics; a phone joins its session over Socket.IO and sends aim/throw controls.


## Run locally

```bash
npm install
npm start
```

Open `http://localhost:3000` on the display device. For phone motion control, the phone must reach the site over HTTPS (Render provides HTTPS) and have browser motion permission enabled. The touch controls are available as a fallback.


## Render

- Build command: `npm install`
- Start command: `npm start`
- Health check path: `/healthz`

Deploy the repository root (the folder containing `package.json` and `server.js`).


## Changelog

### A — crash and roll flow
- Prefixed all Three.js constructors in the display scene.
- Created the sweep bar mesh so the sweep animation has a valid target.
- Corrected fallen-pin removal to call the physics instance method.
- Retained fallen pins between the first and second roll; remove only fallen pins before a subsequent roll, and reset the rack only when the frame/mode requires it.

### B — physics
- Ball release now starts at radius + 1 mm, with zero vertical velocity and rolling angular velocity.
- Ball speed is mapped to 4.5–9 m/s before difficulty scaling.
- Rapier stepping uses a 120 Hz fixed timestep with a bounded accumulator.
- Lane width and pin dimensions use metre-scale values; gutters are lowered with outer rails and a rear pit cushion.
- Pins use a lathe-profile convex hull collider and silhouette mesh; tilt-based down detection replaces quaternion-component thresholds.
- Aim changes release position and launch angle; hook is supported as an optional spin input.

### C — visuals
- Added wood-board texture generated in canvas with subtle boards and lane marks.
- Added reflective pin material, neck stripes, ball finger-hole marks, and aim ghost/line.
- Added RoomEnvironment reflections, capped pixel ratio, 1024 shadow map, smoother camera damping, and a brief slow-motion window after a high-pin first impact.

## Tests / verification

- `node --check` is run against JavaScript files for syntax validation.
- `npm test` runs the existing scoring tests and `tests/physics.test.js`.
- Physics tests check upright pins at rest, centred full-power pinfall across 20 runs, and extreme aims that should enter gutters.

The physics tests require the dependencies installed by `npm install`; this environment could not finish dependency installation, so they are included but not reported as executed here. Scoring tests were run independently and passed.
