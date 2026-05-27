# React + Vite + shadcn/ui Starter

A **ready-to-go** template with [shadcn/ui](https://ui.shadcn.com) fully configured for [Vite](https://vite.dev) + React (JavaScript).

No more struggling with setup — just clone and start building.

---

## What's included

- **React 19** + **Vite 8** — fast dev server and HMR
- **Tailwind CSS v4** — via the official `@tailwindcss/vite` plugin (no config file needed)
- **shadcn/ui** — 23 pre-installed components (Button, Card, Dialog, Input, etc.)
- **`@` path alias** — `@/components/ui/button` instead of `../../components/ui/button`
- **Light / Dark mode** — powered by `next-themes` and CSS variables
- **Geist font** — via `@fontsource-variable/geist`
- **Sonner toasts** — ready to use
- **`cn()` utility** — `clsx` + `tailwind-merge` at `src/lib/utils.js`

---

## How shadcn is configured (the parts that usually trip people up)

| What | File | Why it matters |
|---|---|---|
| Vite alias (`@` → `./src`) | `vite.config.js` | Without this, `@/components/...` imports won't work |
| shadcn settings | `components.json` | Tells `npx shadcn add` where to put files and what utilities you use |
| Tailwind v4 entry | `src/index.css` | `@import "tailwindcss"` replaces the old `tailwind.config.js` + `postcss` setup |
| `cn()` helper | `src/lib/utils.js` | Merges Tailwind classes without conflicts — required by every shadcn component |
| Component examples | `src/App.jsx` | A demo card with Button, Badge, Checkbox, Dialog, Input, and Toast |

### `components.json` key fields

```jsonc
{
  "style": "base-nova",       // component style
  "rsc": false,               // we're using Vite, not Next.js
  "tsx": false,               // JavaScript (not TypeScript)
  "tailwind": {
    "config": "",             // empty — Tailwind v4 uses CSS-based config
    "css": "src/index.css",   // where your Tailwind imports live
    "baseColor": "neutral",
    "cssVariables": true      // uses CSS variables for theming
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui"
  }
}
```

---

## Getting started

```bash
git clone https://github.com/Ashraf1551/react-shadcn-starter.git
cd react-shadcn-starter
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) — you'll see a demo card showing off several shadcn components.

---

## Adding more shadcn components

```bash
npx shadcn add button
npx shadcn add card dialog
```

New components land in `src/components/ui/` and are auto-configured thanks to `components.json`.

---

## Project structure

```
src/
├── components/
│   └── ui/          # shadcn components (23 built-in)
├── lib/
│   └── utils.js     # cn() utility
├── App.jsx          # demo page
├── index.css        # Tailwind v4 + CSS variables + theme
└── main.jsx         # entry point
```

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

---

## Dark mode

This template includes `next-themes` for toggling between light and dark themes. See [next-themes docs](https://github.com/pacocoursey/next-themes) for usage.

---

## One-file Tailwind v4 config

Tailwind v4 uses **CSS-first configuration** — no `tailwind.config.js`. Everything lives in `src/index.css`:

```css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";

@theme inline {
  --color-primary: var(--primary);
  --radius-lg: var(--radius);
  /* ... */
}
```

This replaces the old `tailwind.config.js` + `postcss.config.js` setup entirely.
