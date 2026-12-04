# GalaxyLab benchmark

## Protocol

1. Start each candidate on the same baseline commit containing legacy/original.html.
2. Provide the original HTML and the exact historical prompt below. Do not provide later assistant solutions or advice to the candidate.
3. Save the first complete result independently before any follow-up feedback. Record model identifier, reasoning effort, date, wall-clock time, token usage where available, and number of human interventions.
4. Run each result on the same machine, browser version, viewport, GPU and power settings. Record particle count and random seed if supported; historical code uses Math.random(), so repeated runs are necessary.
5. Record first-pass failures as well as successes. Compare first pass separately from any iterative repair phase.

## Evaluation

| Criterion | Evidence |
| --- | --- |
| Correctness | All modeled massive components interact gravitationally; check acceleration units, self-force, reciprocal interactions and coordinate frames. |
| Integration | Fixed-step stability and energy/momentum drift under controlled isolated-system tests; report approximations. |
| Initialization | Isolated disk stability; stars inherit the host's translational velocity and appropriate internal orbital velocities. |
| Encounter | Tidal tails, bridges, mass transfer and possible remnant emerge without scripted forces. Distinguish flyby, bound orbit and actual merger. |
| Performance | FPS, frame time, simulation throughput and particle count; report median and 95th-percentile frame times where possible. |
| Usability | Camera controls, speed slider, pause, runnable single file, console errors. |
| Autonomy | Time, token usage, tool calls if available, number of human interventions and repair attempts. |

Historical versions are not validated scientific models. A collision animation is not proof of correct N-body physics.

## Original English prompt (historical, unchanged)

```text
You are an expert in real-time WebGL particle simulations, Three.js, and basic galactic dynamics (N-body gravity, galaxy collisions).

I will paste a single self-contained HTML file that already renders a nice-looking collision of two spiral galaxies using Three.js. Right now the “physics” is mostly fake: galaxy centers attract each other and the stars are pulled around with some spring forces. I want you to rewrite the physics so that it behaves like a real N-body style gravity simulation, while staying performant enough to run in the browser in real time.

### Important constraints

- Keep the overall structure of the file: same HTML, CSS, and UI layout (canvas + speed slider).
- Keep the same Three.js importmap URLs and ES module style.
- Do NOT introduce any build tools, bundlers, or extra external libraries. Everything must still be a single HTML file that I can open in a browser.
- Keep all existing visual styling: point sizes, colors, textures, sprites, glow, background stars, blast effect, OrbitControls, etc. You can tweak parameters, but the overall visual “look” of the galaxies should stay similar.
- Don’t remove the speed slider; it must still scale the simulation time step and the camera auto-rotate speed.
- The final code must run without runtime errors in a modern Chromium-based browser.

### Physics goal

Turn the galaxy interaction into a **physically plausible N-body gravity simulation**:

- Each visible “star” in the spiral arms should be treated as a point mass with:
  - position vector,
  - velocity vector,
  - mass (possibly randomized or based on radius).
- The two galaxy centers should effectively represent the dense bulges / supermassive black holes and also participate in gravity.
- Gravity should follow Newtonian form in some arbitrary code units:

  - Force magnitude ∝ G * m1 * m2 / r²
  - Acceleration = Force / mass

- Use a softening term ε to avoid infinite accelerations at very small distances:

  - Use r² + ε² in the denominator.
  - Make ε configurable as a constant so I can tweak it.

- Use a stable time integrator such as **leapfrog** or **velocity Verlet**, not a naive explicit Euler, so the orbits don’t explode numerically when speed is > 1x.

### Existing data structures you can reuse

In the file you will see that each galaxy already has:

- A BufferGeometry for the spiral arms, with a `position` attribute.
- Extra arrays attached via `group.userData`, including:
  - `armPos` – position array for the spiral stars (Float32Array, xyz per star).
  - `armVel` – velocity array per star.
  - `armMass` – mass per star.
- There are also two “body” objects representing the galaxy centers, with:
  - `mass`,
  - `pos` (THREE.Vector3),
  - `vel` (THREE.Vector3).

Right now the code applies some custom forces to `armPos`/`armVel` and uses galaxy centers with simple mutual gravity.

You can and should reuse these arrays and objects, but replace the current “ad hoc” forces with a more physically meaningful N-body style update.

### N-body approximation and performance

We CANNOT afford a naive all-pairs O(N²) computation for every star on every frame: there are tens of thousands of arm particles, so N² would be far too slow in JavaScript.

Instead, implement an **approximate N-body scheme** that still gives believable results:

- Work in the XZ plane as the main orbital plane (Y is vertical thickness).
- Build a **2D uniform grid** in the XZ plane that covers the region where the galaxies live.
  - Each cell accumulates:
    - total mass,
    - center of mass position (X, Z),
    - maybe approximate average Y if you like.
- Use a hybrid scheme per particle:
  1. For **nearby mass**:
     - For the particle’s own cell and the immediately adjacent neighbor cells, compute **pairwise** forces against individual stars (from both galaxies) that fall into those cells.
  2. For **far mass**:
     - For all other cells farther away, treat the whole cell as a single mass located at its center of mass and compute one force contribution from that cell.
- Also include force contributions from each galaxy center “body”.
- Use separate softening radii for:
  - star–star interactions,
  - star–galaxy-center interactions,
  - galaxy-center–galaxy-center interactions.

Make grid resolution and softening constants easy to tweak as top-level constants.

If you prefer, you can implement a basic Barnes–Hut-style quadtree approximation instead of a uniform grid, but only if you are confident you can implement it correctly and clearly in this single file.

### Integration and structure

Refactor the physics into clean functions:

- Create a function like `stepPhysics(dt)` that:
  - Builds or updates the spatial structure (grid or tree).
  - Computes gravitational accelerations on:
    - each arm particle in both galaxies,
    - both galaxy centers.
  - Integrates velocities and positions using a leapfrog or velocity Verlet scheme.
  - Writes updated positions back into:
    - `armPos` arrays,
    - galaxy center `pos` vectors,
    - and also writes the new values into the BufferGeometry `position` attributes (`needsUpdate = true`).
- Call `stepPhysics(dt)` from inside the animation loop, after computing `dt` and applying the `speedFactor` slider.
- Keep the existing “internal spin” / rotation of the galaxy sprite layers if possible, but make sure it doesn’t contradict the N-body motion: those rotations should be purely visual, not actual physics.
- Keep the existing camera update and `renderer.render(scene, camera)` structure.

### Galaxy collision behavior

The simulation should naturally show:

- Two rotating disks of stars with roughly circular orbits around each galaxy center before the encounter.
- When the galaxies approach, tidal forces distort the disks and start to pull out tidal tails and bridges.
- After the close pass / merger, many stars are flung into long arcs, while a dense core remains.

To achieve this:

- Initialize star velocities to be roughly circular orbits around their own galaxy center before the simulation starts (classic v ≈ sqrt(GM/r) profile, with some scatter).
- Make the initial relative velocity of the galaxies such that they will eventually pass through each other and merge, not just fly apart.
- Reuse and adapt the existing initial positions and velocities as needed.
- You can keep or slightly adjust the existing “blast” / flare effect at closest approach, but it should be purely a visual overlay, not a physics hack.

### Numerical stability and tuning

- Use physically reasonable scales so that:
  - For speed factor = 1.0, the motion is slow enough to see, but still progresses.
  - For speed factor > 1.0, the system remains stable (no exploding velocities or stars shooting to infinity instantly).
- Include damping only if necessary and only very gently, to avoid unphysical sudden loss of energy.
- Keep a soft “spring” term that tries to keep the disk thin (in Y) if needed, but don’t let it dominate the gravitational dynamics.

### Code quality requirements

- Keep the code modular and readable, with explanatory comments above each major step:
  - building grid / tree,
  - computing forces,
  - integration,
  - updating Three.js buffers.
- Do NOT leave TODOs or unimplemented stubs. The output must be a complete, working file.
- Do NOT leave unused variables or dead code from the previous fake-physics implementation; remove what is no longer needed.
- At the end, output the **full updated HTML file**, not a diff, and not only fragments.

### Summary

In short: convert the existing artistic two-galaxy collision into a real-time approximate N-body simulation in JavaScript + Three.js, with:
- stars and galaxy centers as gravitational masses,
- approximate but believable gravity using a grid or Barnes–Hut-style approximation,
- stable leapfrog / velocity Verlet integration,
- preserved visuals and UI,
- and all of this contained in a single, runnable HTML file.

Now I will paste the current HTML file. Please read it fully and then output the modified version according to the instructions above.
```
