# ABYSS — Architecture

ABYSS is a browser-based interactive ocean descent, designed for modest integrated GPUs. It is an educational simulation, not a geographically accurate reconstruction.

## Stack
Vite, TypeScript and Three.js with a React interface. No paid services or backend for the initial release.

## Modules
- `src/core`: renderer, lifecycle and input
- `src/world`: seeded terrain, particles, lighting and fog
- `src/simulation`: depth, pressure and environmental approximations
- `src/creatures`: species representations and discovery
- `src/data`: curated records with provenance and licenses
- `src/interface`: accessible HUD and controls

## Milestone 1
Render a navigable water column with depth-dependent lighting, a depth gauge and approximate hydrostatic pressure. Provide keyboard controls, pause, and a reduced-quality mode. Test depth boundaries and pressure calculations.

## Scientific integrity
Use NOAA Ocean Exploration (https://oceanexplorer.noaa.gov/) for depth zones, OBIS (https://obis.org/) for biodiversity records, and GEBCO (https://www.gebco.net/) for potential bathymetry. Record source, retrieval date and license for each imported dataset. Label procedural terrain and environmental estimates as simulated. Pressure approximation: absolute pressure = 101325 + 1025 * 9.81 * depth_m (Pa), assuming constant seawater density.

## Performance
Cap pixel ratio, reuse geometry, avoid expensive volumetric effects initially, and measure frame time on the target laptop before adding detail.

## Release gates
Build passes, simulation unit tests pass, keyboard navigation works, no unlicensed assets, and a browser smoke test on target hardware. Deploy a static build to GitHub Pages after verification.
