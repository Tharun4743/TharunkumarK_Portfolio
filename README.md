<div align="center">

# TharunkumarK_Portfolio — Interactive Developer Portfolio & Systems Showcase

**A statically prerendered React 18, TypeScript, and Vite 6 developer portfolio showcasing full-stack engineering, cloud architecture, and AI systems.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Portfolio-10B981?style=for-the-badge&logo=vercel&logoColor=white)](https://tharunkumark4743.vercel.app)
[![VSB GitHub Showcase](https://img.shields.io/badge/Route-VSB_Showcase-0284C7?style=for-the-badge&logo=github&logoColor=white)](https://tharunkumark4743.vercel.app/vsb-engineering-college-github-profiles/)

[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.0_SSR_Prerender-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-0055FF?style=flat-square&logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![License](https://img.shields.io/badge/License-Proprietary-DC2626?style=flat-square)](LICENSE.md)

</div>

---

## Visual Preview

![Tharunkumar K Portfolio Cover](public/og-image.jpg)

```mermaid
flowchart TD
    Visitor["Recruiter / Engineering Lead"] --> Edge["Vercel & Netlify Static Edge CDN"]
    Edge --> Prerender["Build-Time SSR Prerendered HTML (prerender.js)"]
    Prerender --> Hydration["React 18 Client Hydration (src/App.tsx)"]
    Hydration --> HomeRoute["Main Portfolio View (/)"]
    Hydration --> VsbRoute["VSB GitHub Showcase (/vsb-engineering-college-github-profiles/)"]
    HomeRoute --> Projects["8 Flagship Case Studies & Category Filters"]
    HomeRoute --> Palette["20-Theme CSS Switcher & Ctrl+K Command Palette"]
    HomeRoute --> Assistant["On-Device AIChatbot (QA_DATABASE) & GitHub Telemetry"]
```

---

## Existing Solutions & Critical Gaps

- **Client-Only SPA Portfolios**: Standard React/Vite portfolios ship an empty `<div id="root"></div>` shell until JavaScript hydrates, hurting first-contentful paint, search engine indexing, and social/recruiter link previews across multi-route pages.
- **Static Resumes & External API Dependencies**: Traditional portfolios either present flat PDFs without interactive exploration or rely on live third-party APIs (GitHub REST, LLM endpoints) that hit rate limits, expose keys, or fail offline.
- **Single-Theme & Mouse-Bound Navigation**: Most developer sites lock visitors into one color scheme and lack keyboard-first navigation (`Ctrl+K` / `Cmd+K`) or structured Q&A for fast recruiter screening.

---

## Proposed Solution

`TharunkumarK_Portfolio` pairs **build-time SSR prerendering** (`prerender.js` + `src/entry-server.tsx`) with a **zero-backend React 18 & TypeScript client** to deliver instant, SEO-complete HTML for both the main portfolio (`/`) and the dedicated campus showcase (`/vsb-engineering-college-github-profiles/`). Interactive case studies (`src/constants.ts`), a 20-palette CSS custom-property theme engine (`THEMES` in `src/App.tsx`), a `Ctrl+K` command palette, pre-synced GitHub telemetry (`src/contributionData.ts`), and an on-device `AIChatbot` (`QA_DATABASE` in `src/components/AIChatbot.tsx`) all run client-side without external API keys or backend servers.

---

## Technical Approach & System Architecture

1. **Build-Time Prerendering Pipeline**: `vite.config.ts` bundles client assets with split vendor chunks (`vendor-react`, `vendor-framer`, `vendor-icons`) and `prerender.js` invokes `ReactDOMServer.renderToString` via `src/entry-server.tsx` to emit static HTML for `/` and `/vsb-engineering-college-github-profiles/`.
2. **Modular Data & UI Layer**: `src/constants.ts`, `src/contributionData.ts`, and `src/type.ts` feed `src/App.tsx` and `src/VsbShowcase.tsx`, driving `TiltCard` project modals, category filters, and the `AIChatbot` (`QA_DATABASE`).
3. **Runtime Theme & Edge Delivery**: CSS custom properties (`--theme-primary`, `--theme-secondary`, `--theme-bg-soft`, `--theme-glow`) update dynamically across 20 presets, deployed to Vercel (`vercel.json`) and Netlify (`netlify.toml`, `public/_redirects`).

```mermaid
flowchart LR
    Src["TypeScript Source (src/App.tsx, src/VsbShowcase.tsx)"] --> Vite["Vite 6 Build (vite.config.ts)"]
    Data["Typed Data (src/constants.ts, src/contributionData.ts)"] --> Src
    Vite --> SSR["Node Prerender (prerender.js + src/entry-server.tsx)"]
    SSR --> StaticHTML["Static HTML (/ and /vsb-engineering-college-github-profiles/)"]
    StaticHTML --> CDN["Edge CDN (Vercel & Netlify)"]
    CDN --> Client["React 18 Hydration + 20-Theme Engine + Ctrl+K + AIChatbot"]
```

---

## Impact

- **Instant SEO & Multi-Route Indexing**: Build-time SSR prerendering serves complete HTML and per-route metadata/JSON-LD for both `/` and `/vsb-engineering-college-github-profiles/` with zero runtime server cost.
- **Zero-Latency Recruiter Screening**: Pre-synced GitHub metrics (37 repositories, 6,081 commits, 6,266 contributions, 169 active days) and the local `QA_DATABASE` `AIChatbot` answer technical and background queries without API rate limits.
- **Resilient Dual-Platform Delivery**: Split vendor bundles and static edge configurations (`vercel.json`, `netlify.toml`) ensure fast, reliable loading across both Vercel and Netlify deployments.

---

## Key Features

- **Build-Time SSR Prerendering & Multi-Route Output**: Uses `src/entry-server.tsx` and `prerender.js` (`ReactDOMServer.renderToString`) to generate static HTML for both the main portfolio (`/`) and the dedicated campus showcase route (`/vsb-engineering-college-github-profiles/` via `src/VsbShowcase.tsx`) with per-route SEO metadata and JSON-LD schema markup.
- **Interactive 8-Project Engineering Showcase**: Presents deep architectural case studies in `src/constants.ts` across `All`, `Full-Stack`, `AI`, and `IoT` categories—covering *GOAT Code Editor*, *VSBEC IT Vault*, *SecureMailScope*, *FINDORA AI*, *Smart Helmet IoT Safety System*, *Work Suite HRMS*, *Aura — Offline Multimodal RAG*, and *CampusConnect*—with `TiltCard` micro-interactions and expandable modal breakdowns.
- **Dynamic 20-Palette Theme Engine**: Applies 20 curated color presets (`THEMES` in `src/App.tsx`) dynamically at runtime via CSS custom properties (`--theme-primary`, `--theme-secondary`, `--theme-bg-soft`, `--theme-glow`) integrated into `tailwind.config.js`.
- **Keyboard-First Command Palette (`Ctrl+K` / `Cmd+K`)**: Provides instant fuzzy search and arrow-key navigation across portfolio sections (`About`, `Skills`, `Experience`, `Education`, `Projects`, `Achievements`, `Certifications`, `Contact`), external developer links, email copy, and the VSB GitHub Showcase page.
- **Zero-API Client-Side AI Assistant & GitHub Telemetry**: Embeds `AIChatbot` (`src/components/AIChatbot.tsx`) backed by a structured local `QA_DATABASE` for instant recruiter Q&A alongside pre-synced contribution metrics (`src/contributionData.ts`: 37 repositories, 6,081 commits, 6,266 total contributions, and 169 active days).
- **Dual-Platform Edge Hosting Configuration**: Configured for zero-backend static edge delivery on both Vercel (`vercel.json`) and Netlify (`netlify.toml`, `public/_redirects`) with split vendor chunks (`vendor-react`, `vendor-framer`, `vendor-icons`).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend Framework** | React 18 (`react`, `react-dom`), TypeScript 5.7 |
| **Build & Prerendering** | Vite 6 (`@vitejs/plugin-react`, `@vitejs/plugin-react-swc`), Node SSR Prerender (`prerender.js` + `src/entry-server.tsx`) |
| **Styling & Motion** | Tailwind CSS 3.4, PostCSS, Autoprefixer, Framer Motion 11, Lucide React |
| **Architecture & Data** | Modular TypeScript data layer (`src/constants.ts`, `src/contributionData.ts`, `src/type.ts`), Local `QA_DATABASE` chatbot |
| **Hosting & SEO** | Vercel (`vercel.json`), Netlify (`netlify.toml`), Sitemaps (`public/sitemap*.xml`), JSON-LD Schema, Google Tag Manager |

---

## Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## License

Copyright (c) 2024–2026 **Tharunkumar K**. All Rights Reserved.  
Licensed under the Proprietary and Strictly Restricted Software License. See [LICENSE.md](LICENSE.md) for full terms and conditions.

<!--
SEO & Recruiter Metadata:
Repository: TharunkumarK_Portfolio
Author: Tharunkumar K (@Tharun4743)
Role: Full-Stack Systems Engineer & AI/ML Developer | B.Tech IT, V.S.B. Engineering College (VSBEC), Karur (2024-2028)
Live Demo: https://tharunkumark4743.vercel.app | Alternate: https://tharunkumark4743.netlify.app/
Keywords: TharunkumarK_Portfolio, Tharunkumar K portfolio, Tharun4743, React 18, TypeScript, Vite 6 SSR Prerendering, Tailwind CSS, Framer Motion, Command Palette, AIChatbot, VSB Engineering College GitHub Profiles, Full-Stack Engineering, Cloud Architecture, AI Systems Showcase
-->