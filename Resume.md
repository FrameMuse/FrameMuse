# Valery Zinchenko

**Senior Frontend Engineer · React & TypeScript**

📍 Podgorica, Montenegro · Open to remote (EU / US time zones) and relocation
📧 [valerii.zinchenko.work@gmail.com](mailto:valerii.zinchenko.work@gmail.com) · 📞 +382 67 248 468
🔗 [GitHub](https://github.com/framemuse) · [LinkedIn](https://linkedin.com/in/framemuse) · [Telegram](https://t.me/FrameMuse)

## Summary

Senior frontend engineer with 7+ years of production React and TypeScript. I work across the whole frontend environment:

- **Design:** Figma to pixel-accurate code, design systems and UI kits.
- **UX:** performance, accessibility, and interfaces that behave correctly in edge cases.
- **DX:** shared libraries, tooling and conventions that keep a team fast.
- **Web standards:** the DOM, rendering, SSR, and TC39 proposals.

I spent two years building a reactive rendering library, and I maintain 10+ npm packages. I also own the APIs and infrastructure behind my frontends, so I ship features end to end.

**AI Code Remedy:** I take frontends written with AI tools and make them production-ready. I find what's broken, fix performance, accessibility and standards issues, and restructure the code so a team can maintain it. I don't do big-bang rewrites.

## Experience

### Pinely International · Podgorica / Prague · Jul 2023 – Jun 2026
**Lead Web Developer** (Jan 2026 – Jun 2026) · **Senior Developer** (Nov 2024 – Dec 2025) · **Web Developer** (Jul 2023 – Oct 2024)

Promoted twice in three years, from Web Developer to Lead.

- **Led the frontend architecture** of a product ecosystem built from scratch for US clients: a React admin panel, a design editor (Figma plugin), an Electron desktop app, and **two shared npm libraries** used by all of them.
- **Moved a legacy editor to a pluggable widget architecture** in phases. New widgets shipped without breaking existing customers' content.
- **Audited two client codebases**, wrote up 100+ issues as a prioritized plan, and fixed the slowest user flows.
- **Built the company website** with Next.js 15 (SSR) and Payload CMS.
- **Set the team's frontend standards:** mentored developers, ran code review, and set up reusable GitHub Actions pipelines for every frontend deploy.
- Also built the backend for these products: a real-time NestJS/WebSocket API and a webhook integration layer (see *Beyond the frontend*).

### Andromeda Web Solutions · Remote · Sep 2022 – Jul 2023
**Frontend Developer**

- Sole developer of a production React + TypeScript + Redux app, from architecture through deployment.
- Built pixel-accurate responsive UI from Figma in plain CSS, with no CSS framework.
- Tracked down production issues with targeted client-side logging and fixed them.

### CodePandora · Remote · Nov 2021 – Sep 2022
**Full-Stack Developer** (frontend lead)

- Led development of two products, owning the frontend: a mentor-matching platform and a travel search and blogging platform (React, TypeScript, Redux).

### Siemens · Dec 2019 – Nov 2021
**Web Developer**

- Built and refactored a dashboard with infinite scroll and remote service controls.
- Mentored teammates and shortened onboarding for new developers.

### Freelance · Remote · Mar 2017 – Dec 2019
**Full-Stack Developer**

- Built React and TypeScript apps for content creators, and moved legacy jQuery/PHP projects to modern frontend stacks.
- Designed REST API contracts together with backend teams.

## Frontend R&D and open source

- **[Tama](https://github.com/pinely-international/tama)** *(2 years of R&D)*: reactive JSX rendering without a root, usable across frameworks. I designed the rendering model, list reconciliation and disposal.
- **[@denshya/reactive](https://github.com/denshya/reactive)**: a signals-based state engine with fine-grained updates and derived values.
- **[node-group](https://www.npmjs.com/package/node-group)**: a persistent DOM node range that is invisible to CSS, built without patching the DOM.
- **[react-modal-global](https://www.npmjs.com/package/react-modal-global)** and **[react-i18n-editor](https://www.npmjs.com/package/react-i18n-editor)**: maintained React libraries published on npm.
- **Writing:** articles on React internals, SSR and hydration, JavaScript performance, and API client architecture. I follow TC39 proposals and take part in the discussions.

## Beyond the frontend

My full-stack work, which means I can own a feature from the UI down to the database:

- **Integration layer:** a NestJS service that brings **20 external webhook sources** into one internal contract. It ran in production for years with no data-integrity bugs.
- **Production incident:** found a RabbitMQ connection leak that got the webhook server OOM-killed **every 2–3 hours**. I fixed it with guaranteed cleanup, graceful shutdown and memory alerts, and wrote the post-mortem.
- **Query performance, 8 s → 80 ms:** found a sequential scan in a 5-table join with `EXPLAIN` and fixed it with a composite index. I've also designed PostgreSQL schemas for tables of 50M rows.
- **Infrastructure:** set up Pinely's AWS from scratch (S3 with OIDC, Lambda, Amplify). Stopped a brute-force attack on a server with fail2ban and SSH keys only, with no breach.
- **Current contract work (Jul 2026 – present):** full-stack and backend engineering on a marketplace for in-game digital items and on a real-time prediction market platform.

## Skills

- **Core:** React, TypeScript, Next.js, Redux Toolkit, Zustand, signals, Vite, Electron
- **Design and UI:** Figma-to-code, responsive CSS without frameworks, design systems and UI kits, Figma plugins, Canvas 2D, Three.js
- **UX:** performance profiling, SSR and hydration, accessibility, error and loading states
- **DX:** shared npm libraries, TypeScript compiler / ESLint / Vite plugins, project templates and folder conventions, CI with GitHub Actions
- **Web standards:** DOM APIs, rendering and reconciliation, TC39 proposals
- **AI-assisted development:** agent workflows, reviewing and fixing generated code
- **Also:** Node.js, NestJS, PostgreSQL, WebSocket, Redis, AWS, Docker, Rust (Axum)

## Education and languages

- **Bachelor of Technology, Computer Software Engineering**, University of Pardubice, Czech Republic (2019 – 2022)
- **Conservatory degree in Percussion**, Volgograd Conservatory (2026)
- **Languages:** English (B2 certified, my daily working language), Russian (native), Czech (intermediate), Serbian (basic)
