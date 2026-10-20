# Muhammad Hassan Askari — Developer Portfolio

<div align="center">

[![Live Demo](https://img.shields.io/badge/Demo-portfolioaskarisyed.vercel.app-blue?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolioaskarisyed.vercel.app/)
[![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript_5-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg?style=for-the-badge)](LICENSE)

<br />

**Remote-Ready Software Developer (AI & Full-Stack)**  
Specializing in Scalable Backends, Applied AI / RAG Systems, Cloud DevOps, and Cross-Platform Applications.

[🌐 Live Portfolio](https://portfolioaskarisyed.vercel.app/) • [🔬 Research Portfolio](https://research-with-askari.vercel.app/) • [💼 LinkedIn](https://www.linkedin.com/in/syed-hassan-askari/) • [🐙 GitHub](https://github.com/AskariSyed) • [✉️ Email](mailto:askari.syed04@gmail.com)

</div>

---

## 📖 Overview

This repository houses the complete source code for **Muhammad Hassan Askari's** interactive personal engineering portfolio. Built with **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Vite**, this website is engineered for sub-second load times, fluid 60 FPS micro-interactions, dark/light theme switching, and comprehensive SEO optimization.

The portfolio highlights real-world production engineering, applied AI architectures (RAG, Computer Vision, Few-Shot Classifiers), distributed systems, and cross-platform clients.

---

## ✨ Key Features

- **⚡ Blazing Fast & Modern Stack**: Built with React 19, TypeScript, and Vite for instant HMR and optimized production asset chunking.
- **🎨 Tailwind CSS v4 Integration**: Uses the newest `@tailwindcss/vite` engine with CSS variable theme tokens and zero runtime overhead.
- **🌌 Interactive Background Canvas**: Real-time cursor-following reactive grid and ambient glow animation with automatic scroll fade (`InteractiveBackground` & `ScrollAnimationBackground`).
- **📐 Interactive Wireframe Graphics**: Custom parametric SVG and CSS visual previews for every project architecture (e.g., greedy scheduling algorithm, vector embeddings pipeline, lane segmentation, and business simulation engine).
- **🌓 Theme Engine (Dark/Light)**: Zero-flash theme switching powered by inline pre-hydration script, CSS variables, and persistent `localStorage` synchronization.
- **🔍 Deep Project Detail Modals**: Accessible, smooth modal dialogues displaying problem statements, architectural solutions, key metrics, and direct source/demo links.
- **📄 Embedded Resume & Privacy Modals**: Instant in-app PDF preview modal and privacy transparency modal without requiring separate page reloads.
- **📈 Telemetry & Core Web Vitals**: Integrated with `@vercel/analytics` and `@vercel/speed-insights` for real-time monitoring of Core Web Vitals (LCP, FID, CLS).
- **🚀 Advanced SEO & Crawling**:
  - Full OpenGraph and Twitter card metadata.
  - JSON-LD Structured Data Schema (`Person`, `WebSite`, `ProfilePage`).
  - Automated dynamic XML sitemap generator executed prior to build (`scripts/update-sitemap.mjs`).

---

## 🛠️ Tech Stack & Libraries

| Category | Technologies |
|---|---|
| **Core Framework** | [React 19](https://react.dev/), [TypeScript](https://www.typescriptlang.org/) |
| **Build Tooling** | [Vite 8](https://vitejs.dev/), [esbuild](https://esbuild.github.io/) |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) (`@tailwindcss/vite`), Vanilla CSS |
| **Motion & Animation** | [Framer Motion](https://www.framer.com/motion/) / Motion 12 |
| **Icons** | [Lucide React](https://lucide.dev/) |
| **Analytics & Telemetry**| [Vercel Analytics](https://vercel.com/analytics), [Vercel Speed Insights](https://vercel.com/docs/speed-insights) |
| **Deployment** | [Vercel](https://vercel.com) with custom security headers and cache policies |

---

## 📂 Repository Structure

```text
hassan-portfolio/
├── public/                     # Static assets (Favicons, OpenGraph image, CV, logos, robots.txt)
│   ├── CV/                     # Resume PDF downloads
│   ├── favicon.svg             # Vector site favicon
│   ├── og-image.jpg            # Open Graph social banner
│   ├── robots.txt              # Search engine crawler directives
│   └── sitemap.xml             # XML sitemap (auto-updated on build)
├── scripts/
│   ├── remove_green_screen.py  # Asset preprocessing utility
│   └── update-sitemap.mjs      # Automated dynamic sitemap updater
├── src/
│   ├── components/             # Reusable UI sections & modals
│   │   ├── About.tsx           # Bio, background, and career journey
│   │   ├── CallToAction.tsx    # High-conversion contact CTA
│   │   ├── Contact.tsx         # Direct contact methods, email & phone
│   │   ├── Experience.tsx      # Professional roles (PTA, HBL) & milestones
│   │   ├── Footer.tsx          # Minimal footer with socials & copyright
│   │   ├── Header.tsx          # Sticky navigation bar & theme toggler
│   │   ├── Hero.tsx            # Main hero section with interactive status badges
│   │   ├── InteractiveBackground.tsx  # Cursor-reactive particle/grid canvas
│   │   ├── MagneticProjectCard.tsx    # Tilt/magnetic hover project card
│   │   ├── PrivacyModal.tsx    # Modal explaining privacy & analytics
│   │   ├── ProjectDetailModal.tsx     # Deep-dive breakdown of selected project
│   │   ├── ProjectGraphic.tsx  # Custom SVG architectural schematics
│   │   ├── Projects.tsx        # Project catalog with category filters
│   │   ├── ResumeModal.tsx     # In-app CV previewer with download link
│   │   ├── ScrollAnimationBackground.tsx # Scroll-driven hero ambient layer
│   │   ├── ScrollRevealSection.tsx    # Motion scroll trigger container
│   │   ├── SectionHeader.tsx   # Reusable styled section headers
│   │   ├── TechIcon.tsx        # Branded vector badges for skills
│   │   └── TechStack.tsx       # Comprehensive categorized skills matrix
│   ├── context/                # React Context providers
│   │   ├── PrivacyModalContext.tsx
│   │   ├── ResumeModalContext.tsx
│   │   └── ThemeContext.tsx    # Dark / Light theme provider
│   ├── data/
│   │   └── portfolioData.ts    # Single source of truth for projects, skills, & bio
│   ├── hooks/
│   │   └── useScrollObserver.ts # Optimized intersection and scroll listener hook
│   ├── App.tsx                 # Root application composition & providers
│   ├── index.css               # Global Tailwind CSS directives & custom utility styles
│   └── main.tsx                # Application entrypoint
├── index.html                  # HTML template with SEO meta tags & theme script
├── package.json                # Project dependencies & scripts
├── tsconfig.json               # TypeScript compiler configuration
├── vercel.json                 # Vercel routing, caching, and security headers
└── vite.config.ts              # Vite configuration (aliases, chunk splitting)
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
- **Node.js** (v18.0.0 or later recommended) or **Bun**
- **npm**, **pnpm**, or **yarn**

### 1. Clone the Repository

```bash
git clone https://github.com/AskariSyed/Portfolio.git
cd Portfolio/hassan-portfolio
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Launch Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the application with Hot Module Replacement (HMR).

### 4. Build for Production

```bash
npm run build
```

This script runs the TypeScript type-checker (`tsc --noEmit`), updates the dynamic sitemap timestamp, and compiles production-ready minified bundles into the `dist/` directory.

### 5. Preview Production Build

```bash
npm run preview
```

---

## 📜 Available NPM Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Vite development server on port `3000` with network host access. |
| `npm run build` | Runs TypeScript compilation checks and builds minified production assets. |
| `npm run preview` | Spins up a local web server to preview the production build in `./dist`. |
| `npm run sitemap:update` | Updates the `<lastmod>` timestamps in `public/sitemap.xml`. |
| `npm run lint` | Runs the TypeScript compiler to catch type mismatches and errors. |
| `npm run clean` | Removes the `dist/` build directory and temporary server files. |

---

## 💼 Featured Projects in the Portfolio

| Project | Highlights & Tech Stack | Link |
|---|---|---|
| **CUI Wah Job Fair Portal** | Production recruitment coordination portal with greedy interview scheduling & concurrency-safe slot allocation. Built with **ASP.NET Web API**, **C#**, and **SQL**. | [GitHub](https://github.com/AskariSyed/HireBridge) |
| **Topaz Executive: Business Simulation** | Deterministic quarterly business simulation engine modeling multi-region sales, factory maintenance, and corporate accounting. Built with **React**, **TypeScript**, and **Tailwind CSS**. | [Live Demo](https://topaz-vbe.vercel.app/) |
| **AI Email Copilot** | Context-aware AI email assistant with semantic retrieval over personal email history. Built with **FastAPI**, **PostgreSQL**, **pgvector**, and **LLMs**. | [GitHub](https://github.com/AskariSyed/AI-Email-Copilot) |
| **LaneGuard Lane Detection** | Highway lane boundary detection benchmarking classical OpenCV geometry against a YOLOv8n-seg model on the TuSimple dataset. Built with **Python**, **OpenCV**, and **YOLOv8**. | [GitHub](https://github.com/AskariSyed/Lane_Guard) |
| **Snow-Robust Traffic Sign Classifier** | Cascaded deep learning restoration and classification pipeline achieving a **+19.32% accuracy improvement** under severe snow. Built with **PyTorch** and **EfficientNet-B2**. | Private / Research |
| **AI-Generated Image Detector** | Few-shot unseen generative model detector reaching **~0.96 ROC-AUC** with 50 examples per generator across 50 conditions. Built with **PyTorch** and **Deep Learning**. | Private / Research |
| **TaxCalc Pakistan** | Cross-platform property tax and legal charge calculator with multi-share Filer/Non-Filer verification and PDF export. Built with **Flutter**, **Dart**, and **Provider**. | [GitHub](https://github.com/AskariSyed/TaxCalculator) |
| **Parallel Plagiarism Checker** | Multi-threaded code similarity engine evaluating pairwise combinations ($n\text{C}2$) concurrently with live CPU profiling. Built with **Python**, **Streamlit**, and **Multiprocessing**. | [GitHub](https://github.com/AskariSyed/ParallelPlagiarismChecker) |

---

## 🔒 Security & Performance Features

Configured via `vercel.json`:
- **Security Headers**: Includes `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `X-XSS-Protection: 1; mode=block`, `Referrer-Policy: strict-origin-when-cross-origin`, and strict `Permissions-Policy`.
- **Caching Strategy**: Long-term immutable caching (`max-age=31536000, immutable`) for hashed assets and stale-while-revalidate for WebP imagery.
- **Rollup Chunk Splitting**: Custom manual chunks defined in `vite.config.ts` separating React core, Framer Motion, and Lucide icons to maximize browser cache hit rates.

---

## 📬 Contact & Connect

- **Name**: Muhammad Hassan Askari
- **Role**: Software Developer (AI & Full-Stack)
- **Location**: Islamabad, Pakistan *(Available for remote work worldwide)*
- **Email**: [askari.syed04@gmail.com](mailto:askari.syed04@gmail.com)
- **LinkedIn**: [linkedin.com/in/syed-hassan-askari](https://www.linkedin.com/in/syed-hassan-askari/)
- **GitHub**: [github.com/AskariSyed](https://github.com/AskariSyed)
- **Portfolio**: [portfolioaskarisyed.vercel.app](https://portfolioaskarisyed.vercel.app/)

---

## 📄 License

This project is licensed under the [Apache-2.0 License](LICENSE).
