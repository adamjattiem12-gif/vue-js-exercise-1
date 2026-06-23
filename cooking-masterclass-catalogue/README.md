# 🍳 Cooking Masterclass Catalogue

A responsive, interactive Vue.js 3 single-page application showcasing a curated catalogue of cooking workshops hosted by expert chefs.

## Screenshot

> Browse, filter, and save courses to your personal wishlist — all in a sleek dark-mode interface.

## Features

- 📋 **12 curated cooking masterclasses** — varied chefs, prices, skill levels, and availability
- 🔍 **Live search** — filter by course title or chef name in real time
- 🎚️ **Level filter** — filter by Beginner, Intermediate, or Advanced
- ✅ **Availability filter** — show available or sold-out classes
- ❤️ **Wishlist** — save courses with heart animation, view them in a slide-out drawer
- 🚫 **Sold Out** state — visual overlay, disabled save button
- 📊 **Wishlist counter** in the header, updates with a pop animation
- 📱 **Fully responsive** — mobile and desktop layout

## Tech Stack

- **Vue 3** with Composition API (`<script setup>`)
- **Pinia** for wishlist state management
- **Vite** for development and build tooling
- **Vanilla CSS** — custom design system, dark mode, micro-animations

## Project Setup

```sh
npm install
```

### Run Development Server

```sh
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```sh
npm run build
```

## Project Structure

```
src/
├── assets/
│   ├── base.css          # CSS reset
│   └── main.css          # Design system, tokens, animations
├── components/
│   ├── CourseCard.vue    # Individual course card
│   └── CourseCatalog.vue # Catalogue with filtering logic
├── stores/
│   └── index.js          # Pinia wishlist store
├── views/
│   └── HomeView.vue
├── App.vue               # Root – header, wishlist drawer, layout
└── main.js               # App entry point
```
