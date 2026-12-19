# MIMIC YOU

![Version](https://img.shields.io/badge/version-1.0.0-ffffff?style=flat-square&labelColor=0a0a0a)
![License](https://img.shields.io/badge/license-MIT-zinc?style=flat-square&labelColor=0a0a0a)
![Tech](https://img.shields.io/badge/built%20with-HTML%20%7C%20Tailwind%20%7C%20Web%20Speech%20API-000000?style=flat-square&labelColor=0a0a0a)

A minimalist, pitch-black, client-side text-to-speech workspace and script editor powered by the Web Speech API. Type or drop in `.txt` / `.md` scripts, tune voice synthesis parameters in real time, monitor speech playback on a 28-bar canvas visualizer, and export your output directly from the browser.

## Features

- **Script Input & Drag-and-Drop**: Type or paste scripts directly into the workspace, upload `.txt` or `.md` files, or drag and drop them onto the editor with visual highlight feedback.
- **Voice & Audio Controls**: Automatically loads system voices from `window.speechSynthesis` and provides live controls for **Speed/Rate** (`0.5x` – `2.0x`), **Pitch** (`0.5` – `1.5`), and **Volume** (`0%` – `100%`).
- **Playback Visualizer**: Includes **Play**, **Pause/Resume**, and **Stop** controls paired with a responsive 28-bar animated waveform rendered on HTML5 Canvas.
- **Live Text & Audio Metrics**: Real-time calculation of word count, character count, and estimated speaking duration (based on `150 × rate` WPM).
- **Script Export**: One-click download for timestamped output files (`mimic_you_export_<timestamp>.<ext>`).
- **Zero Backend Required**: Runs 100% client-side in the browser—no servers, API keys, or external audio processing pipelines.

## Project Structure

```text

├── index.html
└── static/
    ├── css/
    │   └── style.css
    └── js/
        ├── main.js
        └── speech-ops.js
```
## Run Locally

Clone the repository and serve it with any local HTTP server (or simply open index.html in a modern browser):

```bash
git clone [https://github.com/Vimal9RAM-NAP/MIMIC-YOU.git](https://github.com/Vimal9RAM-NAP/MIMIC-YOU.git)
cd MIMIC-YOU
```
## Technical Stack

- **Markup & Styling:** HTML5, Tailwind CSS (CDN), custom CSS (Space Grotesk & JetBrains Mono via Google Fonts)

- **Scripting**: Vanilla JavaScript (ES6+)

- **APIs:** Web Speech API (SpeechSynthesis, SpeechSynthesisUtterance), FileReader API, HTML5 Canvas API

## License

This project is open source and available under the `MIT License`
