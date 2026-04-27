# 🌌 Galaxy Generator

An interactive 3D galaxy generator built with **Three.js**. Create stunning, customizable spiral galaxies rendered in real-time with hundreds of thousands of particles — right in your browser.

![Galaxy Generator Preview](public/image.png)

## ✨ Features

- **Procedural Galaxy Generation** — Spiral galaxy with configurable branch count, spin, and radius
- **700,000 Particles** — Dense, immersive particle systems with additive blending
- **Real-time Controls** — Tweak every parameter on the fly using the built-in GUI panel
- **Color Gradients** — Smooth color interpolation from a warm inner core to cool outer arms
- **Orbit Controls** — Rotate, zoom, and pan to explore the galaxy from any angle
- **Fullscreen Mode** — Double-click to toggle fullscreen
- **Responsive** — Adapts to any screen size and pixel ratio

## 🎛️ Customizable Parameters

| Parameter            | Range        | Description                       |
| -------------------- | ------------ | --------------------------------- |
| **Count**            | 10 – 100,000 | Number of star particles          |
| **Size**             | 0.001 – 0.1  | Size of each particle             |
| **Radius**           | 0.01 – 20    | Radius of the galaxy              |
| **Branches**         | 3 – 20       | Number of spiral arms             |
| **Spin**             | -5 – 5       | Twist amount of the spiral arms   |
| **Randomness**       | 0 – 2        | Spread of particles from the arms |
| **Randomness Power** | 1 – 10       | Falloff curve for particle spread |
| **Inside Color**     | Color picker | Core color of the galaxy          |
| **Outside Color**    | Color picker | Outer color of the galaxy         |

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+)

### Installation

```bash
# Clone the repository
git clone https://github.com/devansh-chouhan/threejs-galaxy-generator.git

# Navigate to the project
cd threejs-galaxy-generator

# Install dependencies
npm install

# Start the dev server
npm run dev
```

The app will be available at `http://localhost:5173`.

## 🛠️ Tech Stack

- [Three.js](https://threejs.org/) — 3D rendering engine
- [lil-gui](https://lil-gui.georgealways.com/) — Lightweight GUI controls
- [Vite](https://vitejs.dev/) — Fast build tool and dev server

## 📂 Project Structure

```
threejs-galaxy-generator/
├── public/             # Static assets
├── src/
│   ├── script.js       # Main galaxy generation logic
│   └── style.css       # Global styles
├── index.html          # Entry point
├── package.json
└── README.md
```
