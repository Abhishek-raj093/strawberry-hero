# 🍓 Strawberries Hero 🍓

A responsive fruit-themed hero page built with React, Vite, and Tailwind CSS. The page features a bold strawberry illustration, animated content, a desktop navigation bar, and a toggleable social sidebar.

![Strawberries hero page preview](public/Hero.png)

## ✨ Features

- Responsive hero layout for desktop and mobile screens
- AOS scroll and entrance animations
- Toggleable hamburger sidebar with social icons
- Tailwind CSS utility styling
- Strawberry artwork and gradient-based visual design
- React icon components

## 🛠️ Tech Stack

- [React](https://react.dev/)
- [Vite](https://vite.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [AOS](https://michalsnik.github.io/aos/)
- [React Icons](https://react-icons.github.io/react-icons/)

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 📦 Installation

```bash
npm install
```

### 💻 Development Server

```bash
npm run dev
```

Open the local address printed by Vite in your browser.

### 🏗️ Production Build

```bash
npm run build
```

The optimized build is written to `dist/`.

### 👀 Preview the Production Build

```bash
npm run preview
```

### 🔍 Lint

```bash
npm run lint
```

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

## 🎨 Customization

- Update hero copy and the call-to-action in `src/component/Hero.jsx`.
- Change navigation items in `src/component/Navbar.jsx`.
- Replace the strawberry artwork at `src/assets/strawberry.png`.
- Adjust global Tailwind utilities and text/image shadows in `src/index.css`.
- Configure AOS options in `src/App.jsx`.
