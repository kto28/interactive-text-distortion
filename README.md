# Interactive Text Distortion

A real‑time mouse‑driven particle‑based text distortion effect built with p5.js.

## Demo
Open `index.html` in a browser. Move your mouse near the text to see particles repel and spring back. Click to reset.

## Features
- **Particle‑based text** – each character is made of hundreds of particles
- **Mouse‑force field** – particles repel when mouse is near
- **Spring physics** – particles return to original positions
- **Connecting lines** – dynamic lines between nearby particles
- **Trail effect** – subtle motion blur
- **Click to reset** – instant restoration

## How It Works
1. Text is rasterized into a pixel grid
2. Bright pixels become particles with original (x,y) anchors
3. Each frame:
   - Mouse position creates a repulsive force field
   - Particles experience spring force back to anchors
   - Damping simulates fluid motion
   - Lines are drawn between particles within a threshold distance

## Tech Stack
- [p5.js](https://p5js.org/) – creative coding library
- HTML5 Canvas
- Plain JavaScript (no build step)

## Run Locally
```bash
git clone https://github.com/kto28/interactive-text-distortion.git
cd interactive-text-distortion
# Open index.html in any browser
```

## Extend
- Change the text in `textStr`
- Adjust `forceRadius`, `springStrength`, `damping`
- Replace mouse with webcam hand‑tracking (MediaPipe)
- Add touch support for mobile
- Use Three.js for 3D particles

## License
MIT