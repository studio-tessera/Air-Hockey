# Air Hockey Arcade

A self-contained, full-screen landscape **Air Hockey Arcade Game** built with HTML5 Canvas, JavaScript, Web Audio API, and optional MediaPipe Hands tracking.

## Features
- **Game Modes:** Player vs AI (Easy / Medium / Hard), Player vs Player (multi-touch or WASD vs Arrows/IJKL), Practice Arena (with optional target training), and **Handcam Mode** (MediaPipe Hands 21-landmark skeleton + index fingertip control).
- **Camera Views:** Switch anytime between **2D Top-Down** and **3D Perspective** (press `V` or use the HUD/Homepage toggle).
- **Arena Themes:** Switch anytime between **Cyber Neon** and **Celestial Gold** (press `T` or use the HUD/Homepage toggle).
- **Match Rules:** First to 7 points or 90-second timed match.
- **Physics:** 6 sub-stepped velocity-based collisions with momentum transfer, friction, and goal detection.

## How to Run Locally (Recommended for Handcam Mode)
Browsers allow webcam access on `http://localhost`, not direct `file://` links.

### Option 1: Python
```bash
python -m http.server 8000
```
Open `http://localhost:8000/air_hockey.html`.

### Option 2: VS Code Live Server
Right-click `air_hockey.html` and select **Open with Live Server**.
