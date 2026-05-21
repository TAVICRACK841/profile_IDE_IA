# 🦖 3D Interactive Web Portfolio (Jurassic Amber Theme)

Welcome to the **Interactive 3D Web Portfolio** project.

This is a highly immersive and interactive web portfolio built with **Astro** and **React**. It features persistent state management for background music, interactive 3D models (`.glb`), a custom canvas-based particle cursor, and a dark "Jurassic Amber" aesthetic.

> 💼 Developed by **NOVA SOFT**

![Project Demo](/public/assets/demo.gif) *(Nota: Agrega un GIF o captura de tu portafolio aquí)*

---

## ✨ Features

- 🎵 **Persistent Audio Player:**  
  Background music powered by the YouTube IFrame API that plays continuously without interruption across page transitions, achieved using Astro's `ClientRouter` and `transition:persist`.

- 🪄 **Interactive Particle Cursor:**  
  A high-performance HTML5 `<canvas>` cursor that tracks mouse movement and speed to leave a trail of glowing amber sparks.

- 🦖 **Jurassic Amber Aesthetic:**  
  Custom CSS filters (`mix-blend-mode`, `sepia`, `hue-rotate`) that turn standard images into glowing amber silhouettes, perfectly blending into a dark, immersive background.

- 🧊 **3D Model Integration:**  
  Uses `<model-viewer>` to render high-quality `.glb` 3D assets natively in the browser, allowing users to rotate, zoom, and inspect models like gaming setups and hardware.

- 🔐 **Firebase Authentication:**  
  Secure Google Sign-In integration. Users must authenticate to access the main portfolio view.

- ✉️ **Smart Contact Form:**  
  Automatically detects the logged-in user's email via Firebase and pre-fills an email draft in the user's default mail client for quick contact.

---

## 🏢 Developed By

**NOVA SOFT**  
Software Development & Interactive UI Solutions  

This project serves as a demonstration of modern web performance, 3D web integration, and seamless state transitions using **Astro**.

---

## 🛠️ Technologies Used

- **Astro 6.x** — Ultra-fast web framework and routing (`ClientRouter`)
- **React 18** — Component rendering
- **Firebase v10** — Backend Authentication (Google Auth)
- **Google Model-Viewer** — 3D asset rendering engine
- **Vanilla CSS & Canvas API** — Styling, animations, and particle physics

---

## 📂 Project Structure

```text
src/
├── assets/                # Images and heavy 3D GLB models
├── components/            # React components (Models3D.jsx, Projects.jsx)
├── layouts/               # Layout.astro (Manages persistent Audio & Canvas Cursor)
├── pages/                 # Routing pages (index.astro, portfolio.astro)
└── styles/                # global.css (Animations, theme, styling)
```

### 📌 Directory Explanation

**src/layouts/**  
Contains `Layout.astro` which acts as the global wrapper. It handles the `astro:page-load` lifecycle events, persistent UI elements (Cursor, Background, Music Player), and the `<ClientRouter />` for smooth SPA-like transitions.

**src/pages/**  
Contains the route entries. `index.astro` serves as the login portal, while `portfolio.astro` is the main interactive dashboard protected by Firebase auth.

---

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/TAVICRACK841/profile_IDE_IA.git
```

### 2️⃣ Install dependencies

```bash
npm install
```

### 3️⃣ Configure Firebase

Create a `.env` file in the root directory and add your Firebase configuration variables.

### 4️⃣ Run the application

```bash
npm run dev
```

---

## 🏫 Academic Information

**Institution:** Instituto Tecnológico de Mérida  

**Course:** Graficación (Computer Graphics) / Desarrollo Web

**Professor:** Rodrigo Fidel Gaxiola Sosa

**Activity:** Proyecto de Portafolio 3D Interactivo

---

## 👥 Team Members

- Gabriel Gustavo Lizama May  
*(Nota: Añade al resto de tu equipo si este también fue un proyecto colaborativo)*

---

## 🎨 Asset Credits & Attribution

- **3D Models:** Created and exported via Blender using Draco compression.
- **Background Music:** Sourced via YouTube IFrame API.
- **Theme Inspiration:** Jurassic World / Amber aesthetics.

---

## ⚖️ Disclaimer

**NOVA SOFT** developed:
- The **Astro integration and architecture**
- The **Canvas Particle Physics system**
- The **Firebase Authentication logic**
- The **3D `<model-viewer>` implementation**

---

## 📸 Demo Recommendation

For better presentation on GitHub:
1. Record your screen navigating the portfolio, rotating a 3D model, and showing the particle cursor.
2. Convert the recording to a **GIF**.
3. Place the GIF in the `public/assets/` folder and link it at the top of this README.

---

## 📜 License

This project is for **educational and demonstration purposes**.
