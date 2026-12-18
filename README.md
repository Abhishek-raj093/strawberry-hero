# 🍓 Strawberries Hero 🍓

A responsive, fruit-themed landing page hero built with React, Vite, and Tailwind CSS. The project showcases a bold red and dark-red visual theme, an oversized strawberry illustration, and a clean, promotional layout inspired by modern beverage and fresh-fruit websites.

The interface combines a desktop navigation menu, animated hero content, a prominent call-to-action button, and a hamburger-controlled social sidebar. AOS is used to add smooth entrance animations, while React Icons provides the menu and social branding elements.

![Strawberries hero page preview](public/Hero.png)

## 🧾 Project Summary

- **Purpose:** Demonstrate a polished, responsive fruit marketing hero page.
- **Primary layout:** A full-screen hero card with text, strawberry artwork, and oversized background lettering.
- **Navigation:** Desktop links for Home, Where to find, and Contact.
- **Interaction:** The hamburger menu opens a vertical sidebar containing Facebook, Instagram, and LinkedIn icons.
- **Animation:** Fade, zoom, and staggered entrance effects enhance the visual presentation.
- **Responsive behavior:** Tailwind breakpoints reorganize the content across mobile, tablet, and desktop sizes.
- **Build workflow:** Vite provides fast development and optimized production builds.

## ✨ Features

- Responsive hero layout that adapts from compact mobile screens to widescreen desktop displays
- Multi-column desktop composition with separate content, artwork, and decorative background areas
- A prominent “Strawberries” brand heading with an oversized uppercase backdrop
- Numbered introductory content with a headline, supporting description, and “Shop Now” call-to-action button
- AOS-powered fade, rise, zoom, and staggered entrance animations with configurable delays
- Desktop navigation menu containing Home, Where to find, and Contact links
- Hamburger menu interaction that toggles a vertical social sidebar
- Social sidebar with Facebook, Instagram, and LinkedIn icons
- Tailwind CSS gradients, spacing, typography, shadows, and responsive breakpoints
- Custom image-drop and text-shadow utilities for a dimensional visual effect
- Locally bundled strawberry artwork for fast rendering without a separate image service
- React icon components for lightweight, scalable interface graphics
- Centered, rounded hero presentation on medium and larger screens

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
