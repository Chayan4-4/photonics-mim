# COMSOL-mim-sensor-spectrum-analyzer

A lightweight, client-side web app for analyzing transmittance spectra exported from COMSOL Multiphysics (v6+). Built for plasmonic MIM sensor simulations—everything runs locally in your browser with no backend required.

## Features

- **1D & 2D Sweep Analysis:** Supports single-parameter sweeps (with optional alternate-axis re-plotting and FoM sensitivity locking) and 2D nested sweeps (index × structural).
- **Auto Format & Unit Detection:** Reads append-as-row and append-as-column exports (`.txt`, `.csv`, `.dat`, `.data`), auto-convertion, supports drag-and-drop, and includes a built-in reference dataset.
- **Spline-Interpolated Metrics:** Computes λ<sub>res</sub>, dip strength (%), FWHM, Sensitivity (linear fit or point-by-point local slope), FoM, Q-factor, and Detection Accuracy.
- **Interactive & Exportable:** Clickable legend chips to toggle curves, CSV table export, multi-page PDF chart export, and `localStorage` settings persistence.

## Files

- `mim_sensor_analyzer.html` — Main single-file web app (HTML, CSS, JS)
- `site.webmanifest` — Web app manifest
- 7 favicon / app icon files (`favicon.ico`, `favicon.svg`, `favicon-96x96.png`, `apple-touch-icon.png`, etc.)
- `README.md` — Documentation

## Dependencies (CDN)

- Plotly.js (v2.27.0)
- html2canvas (v1.4.1) & jsPDF (v2.5.1)
