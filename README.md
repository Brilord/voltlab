# VoltLab 3.0 — Liquid Charging Simulator

Interactive 3D battery charging laboratory using Three.js and vanilla JavaScript. The water level visualizes charge percentage, with waves, bubbles and a filling stream.

## Run locally

Clone the repository and run `python -m http.server 8000` from its root. Open `http://localhost:8000`. No build is needed; Three.js is loaded from jsDelivr, so an internet connection is needed for the 3D view.

## Features

- Linked DC voltage, current and power controls, with selectable held parameter.
- Charger presets from 5 W to 350 kW; custom sources up to 1 MW.
- Phone, laptop, e-bike, EV and custom battery profiles.
- Simplified CC/CV charging, efficiency, thermal estimate, energy and history graph.
- Animated liquid level, orbit controls, color and wave intensity settings.

## Deployment

Existing live demo: https://softbench-physics-lab-brilords-projects.vercel.app

This repository is a reconstructed, modular version of the live application. It can be imported into Vercel as a static site (framework preset Other, no build command). Git-triggered deployment is not yet configured.

## Limitations

Educational model only, not a hardware safety or engineering validation tool. Liquid motion is symbolic, not computational fluid dynamics.
