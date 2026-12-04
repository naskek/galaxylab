# GalaxyLab agent instructions

- Preserve all historical files under legacy/ exactly as archived. Do not silently fix, reformat or replace them.
- Use the original prompt in BENCHMARK.md for the first independent model attempt.
- Work on a separate branch per model/run, starting from the same baseline commit.
- Do not use another model's solution as input for an independent comparison.
- Keep the first attempt as a runnable single HTML file using the original Three.js import map, unless explicitly instructed to change constraints.
- Record approximations, limitations, runtime checks and actual test results. Never claim a browser test that was not run.
- For subsequent development, prioritize physical correctness: common inertial coordinates, consistent units, initial orbital plus translational velocity, reciprocal gravity, correct softening, stable fixed-step integration, and quantitative tests.
- Do not claim a true merger just because cores overlap. No scripted force, arbitrary collision kick or damping should substitute for gravitational dynamics.
- Do not change repository visibility or deploy a public site without explicit owner approval.
