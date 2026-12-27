<div align="center">

<img src="assets/banner.svg" alt="MXCRO AI Todo List: Smart task management and productivity analytics" width="100%">

<br>

**A modern AI-oriented task manager and productivity analytics app scaffolded with React 19, TypeScript, Vite 8, Tailwind CSS v4, Framer Motion, and Recharts.**

![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.1-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12.42-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-3.9-22B5BF?style=for-the-badge)
![Oxlint](https://img.shields.io/badge/Oxlint-1.71-8B5CF6?style=for-the-badge)

[**💡 Overview**](#-overview) &nbsp;•&nbsp; [**🧭 Workflow**](#-task-workflow) &nbsp;•&nbsp; [**✨ Features**](#-features) &nbsp;•&nbsp; [**🚀 Quick Start**](#-quick-start) &nbsp;•&nbsp; [**🧩 Architecture**](#-architecture)

</div>

---

## 💡 Overview

**MXCRO AI Todo List** (`mxcro-to-do-list`) is designed as a fast, responsive task management workspace combining intelligent task organization, priority and label workflows, local persistence, and daily/weekly/monthly analytics visualizations.

The project pairs **React 19** and **TypeScript** with **Tailwind CSS v4** (`class`-based dark/light mode), **Framer Motion** micro-interactions, **Lucide** icons, **Recharts** productivity dashboards, and **Oxlint** static checks inside a **Vite 8** build pipeline.

> [!NOTE]
> This repository currently contains the initialized root Vite, TypeScript, Tailwind CSS, and Oxlint scaffold alongside the dependency lockfile (`index.html` mounts `/src/main.tsx`). Application source modules under `src/` are ready to be added on top of this configuration.

---

## 🧭 Task Workflow

```mermaid
flowchart LR
    A(["📝 Task Capture"]) --> B(["🤖 AI Organization"]) --> C(["🏷️ Priorities & Labels"]) --> D(["🔍 Filter & Local Storage"]) --> E(["📊 Analytics Reports"])
    classDef blue fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef violet fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef teal fill:#0f766e,stroke:#5eead4,color:#fff
    classDef amber fill:#d97706,stroke:#fcd34d,color:#fff
    class A blue
    class B,C violet
    class D teal
    class E amber
```

---

## ✨ Features

### 🎯 Planned Product Capabilities

<table>
<tr>
<td width="50%" valign="top">

#### 🤖 AI-Powered Task Management
Smart task capture and automated organization to break down daily action items cleanly.

</td>
<td width="50%" valign="top">

#### 📊 Analytics & Reports
Daily, weekly, and monthly completion insights backed by **Recharts** (`recharts ^3.9.2`).

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🏷️ Priorities, Categories & Labels
Structured task prioritization, custom categories, labels, and fast search/filtering.

</td>
<td width="50%" valign="top">

#### 🌓 Dark & Light Responsive UI
Adaptive layout styled with **Tailwind CSS v4** (`darkMode: 'class'`) and **Lucide React** icons.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### ✨ Smooth Motion Feedback
Fluid list transitions and state animations powered by **Framer Motion** (`framer-motion ^12.42.2`).

</td>
<td width="50%" valign="top">

#### 💾 Local-First Persistence
Client-side local data storage for instant load times without external server round-trips.

</td>
</tr>
</table>

### 🛠️ Configured Stack & Tooling (`package.json`)

| Layer | Package | Version | Purpose |
| --- | --- | --- | --- |
| UI Runtime | `react` / `react-dom` | `^19.2.7` | Component rendering & concurrent UI |
| Language | `typescript` | `~6.0.2` | Strict type-checking via `tsconfig.app.json` |
| Bundler | `vite` / `@vitejs/plugin-react` | `^8.1.1` | Fast HMR dev server & production bundle |
| Styling | `tailwindcss` / `@tailwindcss/postcss` / `autoprefixer` | `^4.3.3` | Utility styling with `darkMode: 'class'` |
| Motion & Icons | `framer-motion` / `lucide-react` | `^12.42.2` / `^1.25.0` | Animations and crisp vector iconography |
| Charts | `recharts` | `^3.9.2` | Productivity & report visualizations |
| Linting | `oxlint` | `^1.71.0` | React, TypeScript & Oxc lint rules (`.oxlintrc.json`) |

---

## 🚀 Quick Start

### 1️⃣ Install dependencies

```bash
git clone https://github.com/mxcro-exe/MXCRO-AI-Todo-List.git
cd MXCRO-AI-Todo-List
npm install
```

### 2️⃣ Available scripts

| Command | Action |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check (`tsc -b`) and build production assets (`vite build`) |
| `npm run lint` | Run `oxlint` with React, TypeScript, and Oxc rules |
| `npm run preview` | Preview the production `dist/` output locally |

> [!TIP]
> Ensure `src/main.tsx` (referenced by `index.html`) is created before running `npm run dev` or `npm run build`.

---

## 🧩 Architecture

```mermaid
flowchart LR
    HTML["🌐 index.html<br/>Mounts /src/main.tsx"] --> APP["⚛️ React 19 + TypeScript 6<br/>tsconfig.app.json"]
    APP --> UI["🎨 Tailwind CSS v4<br/>darkMode: class + Lucide Icons"]
    APP --> MOTION["✨ Framer Motion<br/>State & List Transitions"]
    APP --> CHARTS["📊 Recharts<br/>Daily / Weekly / Monthly Reports"]
    APP <--> STORE["💾 Browser Local Storage<br/>Tasks, Priorities & Labels"]
    DEV["⚡ Vite 8 + Oxlint<br/>.oxlintrc.json"] -.->|"Dev HMR & Production Build"| APP
    classDef ui fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef core fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef ext fill:#0f766e,stroke:#5eead4,color:#fff
    classDef tool fill:#d97706,stroke:#fcd34d,color:#fff
    class HTML,UI,MOTION ui
    class APP,CHARTS core
    class STORE ext
    class DEV tool
```

<details>
<summary><b>📁 Project Structure</b></summary>

<br>

```text
MXCRO-AI-Todo-List/
├── assets/
│   └── banner.svg          # Repository hero banner
├── .gitignore              # Ignores node_modules, dist, logs, *.local
├── .oxlintrc.json          # Oxlint config (react, typescript, oxc plugins)
├── index.html              # Root HTML shell loading /src/main.tsx
├── package.json            # Dependencies & dev/build/lint/preview scripts
├── package-lock.json       # Locked npm dependency graph
├── postcss.config.js       # PostCSS configuration
├── README.md               # Project documentation
├── tailwind.config.js      # Tailwind config (darkMode: 'class')
├── tsconfig.json           # Project references (app & node tsconfigs)
├── tsconfig.app.json       # ES2023 browser app TypeScript config
├── tsconfig.node.json      # Vite config TypeScript settings
└── vite.config.ts          # Vite + @vitejs/plugin-react setup
```

</details>
