# GalaxyLab

An experiment in real-time browser-based galaxy collision simulation and a comparison of coding model generations.

## Historical baseline

- [Original Milky Way Field](legacy/original.html): recovered from the original chat. The file deliberately retains its artistic physics, spring forces, sampled masses and scripted collision effect.
- Two historical assistant rewrites also exist in the original conversation; they are not yet archived in this repository.

## Run locally

Clone the private repository and run a static HTTP server from the repository root:

```sh
python -m http.server 8000
```

Open http://localhost:8000/ in a modern browser. The historical simulation uses Three.js r159 loaded from unpkg, so an internet connection is required. No build is necessary for the baseline.

## Experiment

Start each model from the same commit, in its own branch. Use the original prompt in [BENCHMARK.md](BENCHMARK.md) and preserve the historical baseline. The objective is a physically plausible, interactive gravitational simulation, not merely a scripted animation.

GitHub Pages is not enabled. Keep the repository private unless the owner explicitly decides otherwise.
