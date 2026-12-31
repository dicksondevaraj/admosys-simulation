# ADMOSYS V7 — Indian EV Suspension Simulation

Interactive web simulation for analyzing the **ADMOSYS V7** semi-active suspension and system efficiency for Indian electric vehicles.

## Features

- **3D Interactive Suspension System** powered by [Babylon.js](https://www.babylonjs.com/)
- **Real-Time Control Response Chart** for chassis stability monitoring powered by [Chart.js](https://www.chartjs.org/)
- **Sensor Input Panel** with live adjustment of settings
- **Vehicle Specifications & Performance Comparison**
- **Real-Time Metrics** display

## Project Structure

```text
ADMOSYS V7 India EVs/
├── index.html   # Main application layout and CDN script imports
├── style.css    # Styling and ADMOSYS toggle/HUD controls
└── app.js       # 3D scene, simulation logic, and charting
```

## Running Locally

Because Babylon.js and Chart.js are loaded from CDNs, an internet connection is required when opening the page.

1. Clone this repository:
   ```bash
   git clone https://github.com/dicksondevaraj/admosys-simulation.git
   ```
2. Open `ADMOSYS V7 India EVs/index.html` in a modern web browser, **or** serve the folder locally:
   ```bash
   cd "admosys-simulation/ADMOSYS V7 India EVs"
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## Related Repository

- [ADMOSYS_AI](https://github.com/dicksondevaraj/ADMOSYS_AI) — Edge AI-driven semi-active suspension preload control system for Raspberry Pi and BTS7960 linear actuators.
