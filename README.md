# Liquid Glass Nuxt 4 Demo

This repository contains a Nuxt 4 single page experience that showcases the custom `LiquidGlass` WebGL renderer located in [`packages/liquid-glass`](packages/liquid-glass). The demo renders a glassmorphic hero section and floating controls using Three.js, html2canvas and a shared paint cache.

![Liquid glass hero](public/liquid-glass.jpg)

## Getting started

> **Prerequisites:** Node.js 18.20+ or 20.11+ is recommended to run Nuxt 4 and the bundler toolchain.

Install the dependencies:

```bash
npm install
```

Start the Nuxt development server with hot module replacement:

```bash
npm run dev
```

The application will be available at `http://localhost:3000` by default.

### Production build

To generate an optimized production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

Generate a static version of the site:

```bash
npm run generate
```

## Project structure

- `app.vue` – global app shell and metadata registration.
- `pages/index.vue` – the Nuxt page that wires up the liquid glass hero demo on the client.
- `assets/css/main.css` – Tailwind layer directives and custom design tokens used across the page.
- `nuxt.config.ts` – Nuxt 4 configuration, Tailwind module setup, fonts and alias for the shared renderer package.
- `packages/liquid-glass` – source for the WebGL liquid glass renderer that powers the demo.

## Tailwind CSS

Tailwind CSS is integrated via `@nuxtjs/tailwindcss`. Utility classes can be used inside Vue components, while custom effects and animations live in `assets/css/main.css`.

## License

Licensed under the [MIT License](LICENSE).
