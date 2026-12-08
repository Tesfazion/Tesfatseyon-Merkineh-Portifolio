# Tesfatseyon Merkineh | Software Engineer & Founder

Full-stack web developer and short-form video editor building production-ready digital products for clients worldwide.

[![Live Site](https://img.shields.io/badge/Live%20Site-tesfatseyon.dev-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://tesfatseyon.dev)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev)
[![Vite 7](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev)
[![React Router 7](https://img.shields.io/badge/React%20Router-7-ca4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.dev)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## About Me

I am Tesfatseyon Merkineh, a software engineer and founder based in Wolaita-Sodo, Ethiopia. I build full-stack web products with React, TypeScript, Node.js, and PostgreSQL, and I edit short-form video for TikTok, Instagram Reels, and YouTube Shorts. As founder of Sunshine Tech Solution, I deliver web design, software development, IT infrastructure, IoT, and cybersecurity services to local and international clients. Available for freelance and full-time remote work.

## Skills

**Web Development:** React 19, TypeScript, Next.js, Node.js, PostgreSQL, Supabase, Express, WebSockets  
**Video Editing:** CapCut, DaVinci Resolve, Premiere Pro, After Effects, Photoshop, Audition  
**Engineering:** Responsive UI, accessibility, SEO, performance optimization, CI/CD, automated testing, design systems

## Projects

**VisionSpeak AI** — Browser-side speaking-practice coach that analyzes camera and microphone signals on-device and reports results through a Next.js and PostgreSQL backend.

**LeadForge AI** — Lead-management workspace for prospect discovery, outreach, and conversation workflows, built with Next.js, Node.js, and Supabase.

**NetVisor Suite** — Network operations application for infrastructure inventory, IP/VLAN management, monitoring, and team access, with an OpenAPI specification and WebSocket live updates.

**Hospital Management System** — Patient, staff, appointment, and medical-record dashboard built around a normalized patient record as the single source of truth, with booking-time conflict checks.

Each project links to its source repository and, where available, its live deployment.

## Features

- Dual-discipline portfolio: software engineering and video editing
- Responsive, mobile-first layout across desktop, tablet, and phone
- Multi-language support including right-to-left (RTL) Arabic
- Case studies with problem, approach, outcome, and evidence links
- Searchable command palette (⌘K) for content discovery
- Markdown blog with generated metadata and RSS feed
- Production security headers and SEO schema (JSON-LD, Open Graph, sitemap)
- Lazy-loaded routes with vendor chunking for fast first paint
- Build-time validation for content integrity

## Live Demo

- **Website:** https://tesfatseyon.dev
- **Web portfolio:** https://tesfatseyon.dev/web
- **Video portfolio:** https://tesfatseyon.dev/video

## Installation

### Requirements

- Node.js 20+
- npm

### Setup

```bash
git clone https://github.com/Tesfazion/Tesfatseyon-Merkineh-Portifolio.git
cd Tesfatseyon-Merkineh-Portifolio/portfolio
npm ci
npm run dev
```

Open http://localhost:5173

## Usage

- Switch between software engineering and video editing modes from the header
- Open project case studies from the work grid to review scope, stack, and outcomes
- Read blog posts at /blog and filter by topic
- Download CV/résumé PDFs from the résumé section
- Contact via Telegram, email, or phone

## Project Structure

```
portfolio/
├── index.html
├── package.json
├── vite.config.js
├── vercel.json
├── public/
│   ├── CV-Tesfatseyon-Web-Developer.pdf
│   ├── CV_Tesfatseyon_VideoEditor.pdf
│   ├── favicon.svg
│   └── backgrounds/
├── tools/
│   ├── build_post_index.mjs
│   ├── check_posts.mjs
│   ├── check_studies.mjs
│   ├── check_tokens.mjs
│   └── read_cv.py
└── src/
    ├── App.jsx
    ├── components/
    ├── config.js
    ├── content/
    ├── hooks.js
    ├── lib/
    ├── main.jsx
    ├── pages/
    └── styles/
```

## Architecture

Single-page React application built with Vite. Routes are lazy-loaded so the landing page ships without portfolio, blog, or 404 code. Identity, projects, and navigation live in `src/config.js`; long-form case studies live in `src/content/case-studies.js` and load into the project modal on demand. Blog posts are bundled per-post through `import.meta.glob`, with metadata committed in `src/content/posts.index.json` so visitors never download every post body. Build-time checks (`check_tokens`, `check_posts`, `check_studies`) fail the build on drift or missing references.

## Performance & Security

- Immutable asset caching (`max-age=31536000`, immutable)
- Strict Content Security Policy; no inline scripts except styles
- `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`, `frame-ancestors: none`
- Link targets validated against an explicit protocol allowlist
- User-generated content escaped before HTML injection

## Accessibility

- Skip links and landmark regions
- Focus-trapped modals and navigation drawer
- Route announcements for screen readers
- Reduced-motion support
- Semantic HTML throughout

## Contact

For work, collaboration, or product opportunities:

- **Email:** tesfatseyon16@gmail.com
- **Telegram:** https://t.me/Zizo1616
- **Phone:** +251983708869, +251959030794
- **LinkedIn:** https://www.linkedin.com/in/tesfatseyon-merkinh-becho-a38626402
- **GitHub:** https://github.com/Tesfazion
- **Instagram:** https://www.instagram.com/nani161669/
- **X:** https://x.com/tesfatseyo35302

## Contributing

This is a personal portfolio. Issues and suggestions are welcome via GitHub Issues. Please open an issue before submitting a pull request.

## License

MIT License. Copyright (c) 2026 Tesfatseyon Merkineh.
