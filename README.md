# 🚀 Strawberries Hero

<p align="center">
<img src="public/Hero.png" alt="Strawberries hero page screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />
  <img src="https://img.shields.io/badge/-ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />

</div>

---

## 📖 Overview

> **Strawberries Hero** is a modern, responsive fruit marketing landing page featuring bold typography, a strawberry illustration, animated content, and an interactive social sidebar.

Built with **React 18**, **Vite 5**, and **Tailwind CSS 3**, the application provides a polished hero experience entirely on the client. It uses local artwork and React state without requiring a backend, authentication, or external API.

### 🔍 What You Can Do

| Feature | Details |
| :--- | :--- |
| **Explore the Hero** | View a bold fruit-themed introduction with oversized background lettering |
| **Navigate the Page** | Use Home, Where to find, and Contact links on desktop screens |
| **Open the Social Sidebar** | Toggle the hamburger menu to reveal social icons |
| **View Animated Content** | Experience fade, rise, zoom, and staggered entrance effects |
| **Use It on Any Screen** | Browse a responsive layout optimized for desktop and mobile devices |

### 🧭 How It Works

<table>
  <tr>
    <td width="33%" align="center">
      <h3>🍓 1. Discover</h3>
      <p>Enter the page and view the fruit-focused headline, introduction, and strawberry artwork.</p>
    </td>
    <td width="33%" align="center">
      <h3>✨ 2. Experience</h3>
      <p>Watch the content animate into view and explore the responsive hero layout.</p>
    </td>
    <td width="33%" align="center">
      <h3>🔗 3. Explore</h3>
      <p>Open the hamburger menu to reveal the social links and continue the visual journey.</p>
    </td>
  </tr>
</table>

> ⚡ **Built for a smooth experience** — React manages the sidebar state, Tailwind CSS creates the responsive layout, AOS delivers polished entrance animations, and React Icons provides the interface graphics.

## ✨ Features

- 📱 Responsive hero layout for mobile, tablet, and desktop screens
- 🍓 Large strawberry artwork with custom image-shadow styling
- 🧭 Desktop navigation for Home, Where to find, and Contact
- 🍔 Toggleable hamburger menu with a vertical social sidebar
- 🌐 Facebook, Instagram, and LinkedIn icon links
- ✨ AOS-powered fade, rise, zoom, and staggered entrance animations
- 🎨 Tailwind CSS gradients, spacing, typography, breakpoints, and shadows
- 🔤 Oversized “BERRIES” background lettering
- 🖥️ Rounded hero card presentation on medium and larger screens
- 🖼️ Local image assets without API or backend dependencies
- 🧩 Lightweight React components with reusable interface sections

## 🛠️ Tech Stack

- ⚛️ React 18
- ⚡ Vite 5
- 🎨 Tailwind CSS 3
- ✨ AOS
- 🎯 React Icons
- 🧹 ESLint

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 📦 Installation

```bash
npm install
```

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

### 🏗️ Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### 👀 Preview the Production Build

```bash
npm run preview
```

### 🧹 Run Lint Checks

```bash
npm run lint
```

## 🖥️ Local Preview

After starting the development server, open `http://localhost:5173` in a browser. Vite automatically reloads the page whenever source files change.

To preview the production build:

```bash
npm run build
npm run preview
```

## 🔗 Available Sections

| Section | Description |
| :--- | :--- |
| `Home` | Displays the main fruit-themed hero introduction |
| `Where to find` | Reserved navigation link for location or store information |
| `Contact` | Reserved navigation link for contact information |
| `Social Sidebar` | Toggleable panel for social media icons |

## 🎨 Customization

- Update hero copy and the call-to-action in `src/component/Hero.jsx`.
- Change navigation items in `src/component/Navbar.jsx`.
- Replace the strawberry artwork in `src/assets/strawberry.png`.
- Adjust global image and text shadows in `src/index.css`.
- Configure AOS timing and effects in `src/App.jsx`.
- Change the page title and favicon in `index.html`.

## 🌐 Browser Support

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

## 🗺️ Roadmap

| Status | Planned Enhancement |
| :---: | :--- |
| 🟢 | Add real navigation destinations and page sections |
| 🟢 | Replace placeholder marketing copy with production-ready content |
| 🟡 | Connect the Shop Now button to a product or store page |
| 🟡 | Add accessible labels and keyboard interactions for the menu |
| 🔵 | Introduce additional fruit slides or product categories |

<div align="center">

**🟢 Ready to build • 🟡 In exploration • 🔵 Planned for the future**

</div>

## 📁 Project Structure

```text
strawberry-hero/
├── public/
│   └── Hero.png
├── src/
│   ├── assets/
│   │   └── strawberry.png
│   ├── component/
│   │   ├── Hero.jsx
│   │   └── Navbar.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## 📝 Development Notes

> A lightweight, component-driven landing page built to stay simple, responsive, and easy to extend.

| Area | Implementation |
| :--- | :--- |
| 🍓 **Content** | Hero copy and navigation links live in reusable React components |
| 🎨 **Design System** | Tailwind CSS defines responsive layouts and gradient-based styling |
| ✨ **Animations** | AOS initializes entrance effects from `App.jsx` |
| 📱 **Responsive Layout** | Tailwind breakpoints reorganize content across screen sizes |
| 🧩 **Architecture** | The hero and navigation are separated into dedicated components |
| 🔌 **Integration** | The current page is fully front-end with no backend or external API |

<div align="center">

**Fast ⚡ • Modular 🧩 • Responsive 📱 • Easy to customize 🎨**

</div>
