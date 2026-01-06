# 🌌 Gesture-Controlled Black Hole Simulation

An immersive **real-time 3D black hole visualization** controlled using **hand gestures via webcam**.  
This project combines **Three.js**, **custom GLSL shaders**, and **MediaPipe AI hand tracking** to create a physics-inspired interactive experience directly in the browser.

---

## ✨ Key Features

- Realistic black hole visualization:
  - Event horizon
  - Accretion disk
  - Gravitational lensing
- GPU-accelerated hand gesture control
- Smooth camera orbit & zoom transitions
- Procedural deep-space star field (150k+ stars)
- Advanced post-processing:
  - Bloom
  - Custom lens distortion shader

---

## 🖐️ Gesture Controls

| Gesture | Action |
|-------|--------|
| Hand left/right | Rotate camera |
| Hand up/down | Zoom in / out |
| Pinch fingers | Expand or compress accretion disk |
| No hand detected | Mouse controls enabled |

The system smoothly switches between **gesture control and mouse control** for usability.

---

## 🧠 Technology Stack

- **Three.js** — Real-time 3D rendering
- **WebGL / GLSL** — Custom shaders for lensing & disk flow
- **MediaPipe Tasks Vision** — AI-powered hand tracking (GPU)
- **Post-processing pipeline** — Bloom & ShaderPass

---

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/SamyakKothare/gesture-controlled-black-hole.git

2. Open index.html in a modern browser

3. Allow camera access when prompted

⚠️ Recommended: Chrome / Edge with hardware acceleration enabled