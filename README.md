<img src="assets/banner.svg" alt="MXCRO AI Todo List: Slate-900 Isometric Frontend Stack Card" width="100%">

<p align="left">
  <img src="https://img.shields.io/badge/React-19.2.7-0f172a?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19.2.7">
  <img src="https://img.shields.io/badge/TypeScript-6.0.2-0f172a?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript 6.0.2">
  <img src="https://img.shields.io/badge/Vite-8.1.1-0f172a?style=for-the-badge&logo=vite&logoColor=646CFF" alt="Vite 8.1.1">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4.3.3-0f172a?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS 4.3.3">
  <img src="https://img.shields.io/badge/Framer_Motion-12.42.2-0f172a?style=for-the-badge&logo=framer&logoColor=FFFFFF" alt="Framer Motion 12.42.2">
  <img src="https://img.shields.io/badge/Recharts-3.9.2-0f172a?style=for-the-badge" alt="Recharts 3.9.2">
  <img src="https://img.shields.io/badge/Oxlint-1.71.0-0f172a?style=for-the-badge" alt="Oxlint 1.71.0">
</p>

> [!NOTE]
> **Toolchain Scaffold Baseline:** This repository contains the locked root frontend architecture, strict TypeScript 6 compiler settings, Tailwind CSS v4 pipeline, and Oxlint rules (`package.json`, `package-lock.json`, `vite.config.ts`, `tsconfig.app.json`, `tailwind.config.js`, `.oxlintrc.json`, `index.html`). Application source files under `src/` (mounted at `/src/main.tsx`) are pending commit — see [`ai-to-do-list-for-personal-usage`](https://github.com/mxcro-exe/ai-to-do-list-for-personal-usage) for screenshots and live preview.

---

## ⚙️ Build & Runtime Pipeline

```mermaid
flowchart LR
    SRC["📄 index.html & src/main.tsx<br/>ES2023 Strict TS 6.0"] --> LINT["🔍 Oxlint 1.71<br/>.oxlintrc.json"]
    SRC --> CSS["🎨 Tailwind v4.3<br/>@tailwindcss/postcss + Autoprefixer"]
    LINT --> VITE["⚡ Vite 8.1 Bundler<br/>@vitejs/plugin-react 6.0"]
    CSS --> VITE
    VITE --> RUNTIME["🚀 React 19.2 · Framer Motion 12.42<br/>Recharts 3.9 · Lucide 1.25"]
    VITE --> DIST["📦 Production dist/<br/>tsc -b && vite build"]

    style SRC fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
    style LINT fill:#312e81,stroke:#818cf8,stroke-width:1.5px,color:#e0e7ff
    style CSS fill:#134e4a,stroke:#2dd4bf,stroke-width:1.5px,color:#ccfbf1
    style VITE fill:#1e1b4b,stroke:#a78bfa,stroke-width:2px,color:#f5f3ff
    style RUNTIME fill:#0c4a6e,stroke:#38bdf8,stroke-width:1.5px,color:#e0f2fe
    style DIST fill:#1e293b,stroke:#94a3b8,stroke-width:1.5px,color:#f1f5f9
```

---

## 🧰 Locked Stack & Tooling Capabilities (`package.json`)

| Package / Tool | Version | Role in Workspace |
| --- | :---: | --- |
| ⚛️ **`react` / `react-dom`** | `^19.2.7` | Next-gen React runtime powering task views, Kanban, and AI drawer |
| 🔷 **`typescript`** | `~6.0.2` | Strict `ES2023` compiler (`verbatimModuleSyntax`, `erasableSyntaxOnly`, `noUnusedLocals`) |
| ⚡ **`vite` + `@vitejs/plugin-react`** | `^8.1.1` | Sub-second HMR dev server and optimized tree-shaken production builds |
| 🎨 **`tailwindcss` + `@tailwindcss/postcss`** | `^4.3.3` | Modern utility styling with `darkMode: 'class'` and `autoprefixer` |
| ✨ **`framer-motion`** | `^12.42.2` | Fluid micro-interactions, layout transitions, and spring physics |
| 📊 **`recharts`** | `^3.9.2` | Productivity curves, completion streaks, and priority allocation charts |
| 🎯 **`lucide-react`** | `^1.25.0` | Crisp icon system across task cards, filters, and status badges |
| 🔍 **`oxlint`** | `^1.71.0` | Rust-powered linter enforcing `react/rules-of-hooks: error` & Oxc rules |

---

## 📦 `npm` Scripts & Configuration Manifest

```bash
git clone https://github.com/mxcro-exe/MXCRO-AI-Todo-List.git
cd MXCRO-AI-Todo-List
npm install
```

| Script | Command | Purpose |
| :--- | :--- | :--- |
| **`npm run dev`** | `vite` | Launch Vite 8 dev server with React Fast Refresh |
| **`npm run build`** | `tsc -b && vite build` | Type-check project references and bundle `dist/` |
| **`npm run lint`** | `oxlint` | Run Rust-based lint checks across `react`, `typescript`, & `oxc` rules |
| **`npm run preview`** | `vite preview` | Preview compiled production `dist/` bundle locally |

<details>
<summary><b>🔧 Verified Root Config Files</b></summary>

- [`index.html`](index.html) — Sets title `Mxcro To Do List` and mounts `<script type="module" src="/src/main.tsx"></script>`
- [`tsconfig.app.json`](tsconfig.app.json) — `target: "es2023"`, `jsx: "react-jsx"`, `moduleResolution: "bundler"`, `include: ["src"]`
- [`tailwind.config.js`](tailwind.config.js) — `darkMode: 'class'`, scans `./index.html` and `./src/**/*.{js,ts,jsx,tsx}`
- [`.oxlintrc.json`](.oxlintrc.json) — Plugins: `react`, `typescript`, `oxc`; enforces `react/rules-of-hooks: error`
- [`postcss.config.js`](postcss.config.js) — Wired with `@tailwindcss/postcss` and `autoprefixer`

</details>
