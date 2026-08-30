# 🌍 LIFE CORE — Personal Productivity Universe

<div align="center">

![Life Core Banner](https://img.shields.io/badge/LIFE%20CORE-Personal%20Universe-00d4ff?style=for-the-badge&labelColor=000000)
![WebGL](https://img.shields.io/badge/WebGL-GLSL%20Shaders-7b2fff?style=for-the-badge&labelColor=000000)
![Three.js](https://img.shields.io/badge/Three.js-r128-00ffaa?style=for-the-badge&labelColor=000000)
![License](https://img.shields.io/badge/License-MIT-white?style=for-the-badge&labelColor=000000)

**A cinematic 3D productivity dashboard where your daily habits shape an evolving living planet.**

[🚀 Live Demo](https://your-demo-link.netlify.app) · [📸 Screenshots](#screenshots) · [✨ Features](#features) · [🛠 Tech Stack](#tech-stack)

</div>

---

## 🌌 What Is Life Core?

Life Core is not a productivity app. It's a **living digital universe** that reacts to your habits in real time.

At the center of the experience is a **massive interactive 3D planet** built with WebGL and custom GLSL shaders. Every day you log — productive or not — physically transforms that planet. Log a great week and it blooms with blue-green energy, orbital life particles, and atmospheric shimmer. Fall off track and it darkens, cracks appear, and a red-orange lava effect takes over.

Inspired by the visual language of *Interstellar*, *Blade Runner 2049*, and Awwwards-winning web experiences.

---

## ✨ Features

### 🌍 Living 3D Planet (Life Core)
- Custom **GLSL vertex + fragment shaders** with procedural noise displacement
- Planet surface morphs in real time based on your productivity rate
- Productive days → blue/green glow, life particles orbit the surface
- Unproductive days → red crack/lava effects, dark atmosphere, heavy fog
- Animated atmospheric shell, planetary rings, and deep-space nebula background

### 📊 Productivity Tracker
- Mark each day as **Productive** or **Dark Day**
- Add a journal note, mood, and focus hours
- Entries persist via **localStorage** — no backend needed
- Animated score counter and health bar

### 🔥 Streak System
- Tracks current and all-time best streaks
- Visual streak counter with neon glow effects

### 📈 Analytics Dashboard
- **Cumulative Growth Trajectory** — animated SVG line chart of your score over time
- Trend indicator (Accelerating / Slowing / Steady)
- Last 7-day focus bar chart
- 28-day productivity heatmap
- Total focus hours, productivity rate, daily average

### ⏱ Focus Mode — Pomodoro Engine
- SVG ring progress timer
- Presets: 25 min / 15 min / 5 min break / 90 min deep work
- Session counter

### 🏆 Memory Vault
- Holographic achievement cards with animated conic-gradient effects
- Achievements unlock dynamically based on your real data
- Floating archive of milestones

### 🕰 Evolution Timeline
- Month-by-month growth narrative
- Dotted timeline track with color-coded milestone dots
- Productivity summary per period

### 🤖 AI Motivation Orb
- Floating animated sphere with inner pulse
- Context-aware motivational messages
- Auto-dismissing message bubble

### 🎨 Cinematic UI
- Custom animated cursor with neon glow trail
- Scanline + film grain overlay
- Mouse-reactive parallax camera
- Glassmorphism cards with backdrop blur
- Toast notifications for every action
- Full settings panel with toggles

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| 3D Rendering | Three.js r128 + WebGL |
| Shaders | Custom GLSL (vertex + fragment) |
| Data Visualization | Custom SVG (no chart library) |
| Animations | CSS transitions + SVG stroke animation |
| State / Persistence | Vanilla JS + localStorage |
| Styling | Pure CSS with CSS Variables |
| Fonts | Orbitron · Syne · Space Mono (Google Fonts) |

> **No framework, no build step.** A single `index.html` file — open it and it just works.

---

## 📁 Project Structure

```
life-core/
│
├── index.html          # Entire application — self-contained
│
└── README.md           # You are here
```

Since this is a zero-dependency single-file app, there is no `package.json`, no build pipeline, and no node_modules. Everything — Three.js, shaders, styles, logic — lives in one file.

---

## 🚀 Getting Started

### Option 1 — Just open it

```bash
git clone https://github.com/yourusername/life-core.git
cd life-core
open index.html   # macOS
# or double-click index.html on Windows/Linux
```

That's it. No `npm install`. No server required.

### Option 2 — Local dev server (optional, for hot reload)

```bash
# Using Python
python3 -m http.server 3000

# Using Node
npx serve .

# Using VS Code
# Install "Live Server" extension → right-click index.html → Open with Live Server
```

Then visit `http://localhost:3000`

## 📸 Screenshots

> Add screenshots of your dashboard, analytics, focus mode, and memory vault here.

```
/screenshots
  ├── dashboard.png
  ├── analytics.png
  ├── focus-mode.png
  ├── memory-vault.png
  └── timeline.png
```

---

## 🎨 Design Philosophy

> *"A cinematic digital universe where your habits shape an evolving world."*

Every design decision was intentional:

- **Black background** — forces the glowing planet and neon accents to feel alive
- **Orbitron font** — machine-like, futuristic, authoritative
- **No gradients in the UI** — only in the 3D scene, keeping the interface clean
- **Cursor replacement** — the custom neon cursor breaks the fourth wall and makes the experience feel proprietary
- **No chart libraries** — all SVG data visualization is hand-rolled for full visual control

---

## 🔮 Roadmap

- [ ] Firebase sync for cross-device persistence
- [ ] Weekly/monthly toggle on growth chart
- [ ] Export data as JSON / CSV
- [ ] Custom planet naming
- [ ] Ambient audio layer (lo-fi space sounds)
- [ ] Mobile gesture controls for 3D scene
- [ ] PWA support (offline + install to home screen)
- [ ] Multiple planet profiles

---

## 🤝 Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you'd like to change.

```bash
# Fork the repo, then:
git checkout -b feature/your-feature
git commit -m "Add your feature"
git push origin feature/your-feature
# Open a Pull Request
```

---

## 📄 License

MIT © [Yash kumar singh](https://github.com/eren63blue-stack)

---

<div align="center">

**Built with obsession. Designed to inspire.**

⭐ Star this repo if it made you feel something.

</div>
