<img src="assets/banner.svg" alt="MXCRO AI Todo List: Slate-900 Isometric Frontend Stack Card" width="100%">

<p align="left">
  <img src="https://img.shields.io/badge/React-19.2.7-0f172a?style=flat&logo=react&logoColor=61DAFB" alt="React 19.2.7">
  <img src="https://img.shields.io/badge/TypeScript-6.0.2-0f172a?style=flat&logo=typescript&logoColor=3178C6" alt="TypeScript 6.0.2">
  <img src="https://img.shields.io/badge/Vite-8.1.1-0f172a?style=flat&logo=vite&logoColor=646CFF" alt="Vite 8.1.1">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4.3.3-0f172a?style=flat&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS 4.3.3">
  <img src="https://img.shields.io/badge/Framer_Motion-12.42.2-0f172a?style=flat&logo=framer&logoColor=FFFFFF" alt="Framer Motion 12.42.2">
  <img src="https://img.shields.io/badge/Recharts-3.9.2-0f172a?style=flat" alt="Recharts 3.9.2">
  <img src="https://img.shields.io/badge/Oxlint-1.71.0-0f172a?style=flat" alt="Oxlint 1.71.0">
</p>

> [!NOTE]
> **Scaffold Status:** This repository currently holds the initialized root toolchain configuration and locked dependency graph (`package.json`, `package-lock.json`, `vite.config.ts`, `tsconfig.app.json`, `tailwind.config.js`, `.oxlintrc.json`, and `index.html` targeting `/src/main.tsx`). Application modules under `src/` are pending commit.

---

## Build & Runtime Pipeline

```mermaid
flowchart LR
    SRC["index.html & src/main.tsx (ES2023 TS)"] --> LINT["Oxlint 1.71 (.oxlintrc.json)"]
    SRC --> CSS["Tailwind CSS v4.3 + PostCSS + Autoprefixer"]
    LINT --> VITE["Vite 8.1 + @vitejs/plugin-react 6.0"]
    CSS --> VITE
    VITE --> RUNTIME["React 19.2 + Framer Motion 12.42 + Recharts 3.9 + Lucide 1.25"]
    VITE --> DIST["tsc -b && vite build -> dist/"]

    style SRC fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
    style LINT fill:#312e81,stroke:#818cf8,stroke-width:1.5px,color:#e0e7ff
    style CSS fill:#134e4a,stroke:#2dd4bf,stroke-width:1.5px,color:#ccfbf1
    style VITE fill:#1e1b4b,stroke:#a78bfa,stroke-width:2px,color:#f5f3ff
    style RUNTIME fill:#0c4a6e,stroke:#38bdf8,stroke-width:1.5px,color:#e0f2fe
    style DIST fill:#1e293b,stroke:#94a3b8,stroke-width:1.5px,color:#f1f5f9
```

---

## `npm` Scripts (`package.json`)

```bash
npm install
```

| Script | Command | Purpose |
| :--- | :--- | :--- |
| `npm run dev` | `vite` | Launch Vite 8 dev server with React Fast Refresh |
| `npm run build` | `tsc -b && vite build` | Run TypeScript project reference build and bundle production assets |
| `npm run lint` | `oxlint` | Lint React, TypeScript, and Oxc rules via `.oxlintrc.json` |
| `npm run preview` | `vite preview` | Serve compiled `dist/` bundle locally |

---

## Stack & Configuration Manifest

| File | Active Settings |
| :--- | :--- |
| [`package.json`](package.json) | `mxcro-to-do-list` (`type: "module"`) · React `^19.2.7`, Tailwind `^4.3.3`, Framer Motion `^12.42.2`, Recharts `^3.9.2`, Lucide `^1.25.0`, Vite `^8.1.1`, TS `~6.0.2`, Oxlint `^1.71.0` |
| [`index.html`](index.html) | Document title `Mxcro To Do List`; mounts `<script type="module" src="/src/main.tsx"></script>` |
| [`tsconfig.app.json`](tsconfig.app.json) | `target: "es2023"`, `jsx: "react-jsx"`, `moduleResolution: "bundler"`, `verbatimModuleSyntax`, `erasableSyntaxOnly`, `noUnusedLocals`, `include: ["src"]` |
| [`tailwind.config.js`](tailwind.config.js) | `darkMode: 'class'`, scans `./index.html` and `./src/**/*.{js,ts,jsx,tsx}` |
| [`.oxlintrc.json`](.oxlintrc.json) | Plugins: `react`, `typescript`, `oxc`; enforces `react/rules-of-hooks: error` and `react/only-export-components: warn` |
| [`vite.config.ts`](vite.config.ts) | Configured with `@vitejs/plugin-react` |
| [`postcss.config.js`](postcss.config.js) | PostCSS pipeline wired alongside `@tailwindcss/postcss` and `autoprefixer` |
