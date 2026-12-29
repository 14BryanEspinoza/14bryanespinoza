<p align="center">
  <a href="./Readme.md">Español</a> · <strong>English</strong>
</p>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=26&pause=1200&color=818CF8&center=true&vCenter=true&width=620&lines=Frontend+Developer;Fast+and+accessible+interfaces;Astro+%C2%B7+React+%C2%B7+TypeScript;AI-assisted+workflow" alt="Frontend Developer · Fast and accessible interfaces · Astro · React · TypeScript · AI-assisted workflow" />

![Astro](https://img.shields.io/badge/Astro-4B4B4B?style=for-the-badge&logo=astro&logoColor=BC52EE)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

</div>

---

## 👋 About me

Systems Engineer (2026) and frontend developer. In 2022 I started learning web development on my own; in 2024 I completed the Mentors International program, and in 2026 I built and deployed my first full-stack system. My first projects (2024–2025), built with HTML, CSS and JavaScript, live in [@Bryan14Saenz](https://github.com/Bryan14Saenz).

Today I build fast, accessible interfaces with Astro, React, TypeScript and Tailwind CSS, in an AI-assisted workflow. My next goal is to go deeper into backend, databases and architecture to establish myself as a Full-Stack developer.

---

## 🎯 Projects

### [📚 note-management-system](https://github.com/14BryanEspinoza/note-management-system)

Full-stack academic management system: authentication, students, grades, reports with charts and CSV export. Built with React 19, Vite 8, Express 5, Sequelize 6, SQLite and Zod, deployed on Vercel and Railway.

💡 What I learned

- **Server-side authentication and sessions** — `scrypt`-hashed passwords with a random salt, 32-byte tokens persisted in SQLite with expiration and revocation on logout
- **Typed API and data** — strict Zod on every endpoint, `helmet` with CSP, allow-listed CORS and rate limiting; Sequelize 6 over SQLite with cascading deletes
- **Testing and accessibility** — Vitest + Supertest and Testing Library with coverage thresholds, plus 11 Playwright E2E tests and `axe-core` with zero violations
- **Deploy with persistence** — frontend on Vercel, API on Railway with a SQLite volume, and Docker Compose with an unprivileged nginx

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white) — [**Demo ↗**](https://note-management-system-tawny.vercel.app/) · [**Repo ↗**](https://github.com/14BryanEspinoza/note-management-system)

---

### [🎨 portfolio-web](https://github.com/14BryanEspinoza/portfolio-web)

Personal portfolio with 13 web and full-stack projects (Astro 7, React 19, TypeScript and Tailwind CSS v4), tiered stack, background and contact. The site is built with Astro 7, Tailwind CSS v4, TypeScript and Zod: catalog in Content Collections, technology filters, SEO with structured data and automatic deploys to GitHub Pages on a custom domain.

💡 What I learned

- **Typed catalog and filters** — 13 projects in Zod-validated Content Collections and technology filters (All, Full-Stack, React, Astro) in plain JavaScript, progressive without JS
- **Full technical SEO** — metadata, Open Graph with a 1200×630 image, JSON-LD `Person` and `ItemList`, sitemap and `robots.txt`
- **Design system and self-hosted assets** — tokens in Tailwind v4 `@theme`, JetBrains Mono in WOFF2 with preload, and images optimized with Sharp to WebP/AVIF
- **Quality and deploy** — Husky + lint-staged on every commit; lint, format, `astro check` and build in CI with a quality gate before GitHub Pages

![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white) — [**Demo ↗**](https://14bryanespinoza.is-a.dev/) · [**Repo ↗**](https://github.com/14BryanEspinoza/portfolio-web)

---

### [🌋 nica-page](https://github.com/14BryanEspinoza/nica-page)

Nicaragua travel guide with 47 entries across five sections: tourism, food, history, culture, and flora and fauna. Astro 7 in static mode with Content Collections validated with Zod at build time.

💡 What I learned

- **Content Collections with Zod** — 47 Markdown entries validated at build time: an invalid frontmatter breaks the build instead of publishing broken content
- **Images and navigation** — `astro:assets` + Sharp with AVIF/WebP variants and responsive `srcset`, plus View Transitions with prefetch between routes without a SPA
- **Per-route SEO** — unique `title`, `description` and `keywords`, dynamic `canonical` and Open Graph, sitemap and `robots.txt`

![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Content Collections](https://img.shields.io/badge/Content_Collections-334155?style=flat-square&logoColor=white) — [**Demo ↗**](https://14bryanespinoza.github.io/nica-page/) · [**Repo ↗**](https://github.com/14BryanEspinoza/nica-page)

---

### Other projects

| Project | Description | Stack | Demo |
| --- | --- | --- | --- |
| [FakeStore](https://github.com/14BryanEspinoza/fake-store) | Virtual store with catalog, search, filters, persistent cart and editable profile | React 19, React Router 7, Zod | [Demo ↗](https://fakestore-two-ashy.vercel.app) |
| [Dashboard App](https://github.com/14BryanEspinoza/dashboard-app) | Inventory and sales dashboard with KPIs, charts and CSV/JSON backups | React 19, Chart.js, Zod | [Demo ↗](https://dashboard-app-eight-blond.vercel.app/) |
| [Games App](https://github.com/14BryanEspinoza/games-app) | Arcade of mini-games with a daily challenge and validated scores | React 19, Tailwind, Zod | [Demo ↗](https://games-app-14be.vercel.app/) |
| [Todo App](https://github.com/14BryanEspinoza/todo-app) | Task manager with priorities, due dates, theme and JSON backups | React 19, Tailwind, Zod | [Demo ↗](https://todo-app-seven-mu-97.vercel.app/) |
| [TranslateApp](https://github.com/14BryanEspinoza/translate-app) | Translator for 15 languages with swap, read-aloud and history | React 19, MyMemory API, Zod | [Demo ↗](https://translate-app-two-ochre.vercel.app/) |
| [Space Tourism](https://github.com/14BryanEspinoza/space-tourism) | Space tourism site with static routes and accessible tabs | Astro 7, Tailwind, Zod | [Demo ↗](https://14bryanespinoza.github.io/space-tourism/) |

All 13 projects, with demo and repo, are in [**the portfolio ↗**](https://14bryanespinoza.is-a.dev/#projects).

---

## 🧭 How I work

| Principle | In practice |
| --- | --- |
| **Mobile-first** | I design and build from 360 px. Breakpoints add detail; they don't repair what was missing. |
| **Accessibility by default** | Semantic HTML, AA contrast, visible focus and `aria-label` on icons. It's reviewed on every change, not at the end. |
| **Automated quality** | TypeScript strict, ESLint and Prettier. Husky + lint-staged in the projects that use hooks; CI validates lint, format, types and build on every repo. |
| **Continuous delivery** | GitHub Actions validates and deploys to GitHub Pages on every push to `main`; full-stack projects add Vercel + Railway and Docker Compose. |
| **Typed content** | Data is validated at build time with Zod: a content error breaks the build, not the published site. |
| **Documentation as a deliverable** | Every repo states its real scope in the README: what it does, how to run it and what's out of scope. |

---

## 🤖 How I use AI

I work with AI assistance (OpenCode, Antigravity, Warp) and I say so openly: I use it to speed things up, not to hand over judgment. What I automate and what I verify myself:

| What I automate | What I verify myself |
| --- | --- |
| Component scaffolding and initial setup | That every endpoint validates with Zod and returns typed errors |
| First drafts of tests and documentation | Real test runs with coverage thresholds, `axe-core` with zero violations and Lighthouse in CI |
| Repetitive refactors and mechanical migrations | That lint, format, types, build and bundle budget stay green before every push |

---

## 🛠️ Stack

**Frontend**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)

**Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Backend**

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=flat-square&logo=sequelize&logoColor=white)

**Database**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Quality**

![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white) ![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=flat-square&logo=prettier&logoColor=black) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Testing Library](https://img.shields.io/badge/Testing_Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

**AI-assisted**

![Antigravity](https://img.shields.io/badge/Antigravity-475569?style=flat-square) ![OpenCode](https://img.shields.io/badge/OpenCode-334155?style=flat-square&logo=opencode&logoColor=white) ![Warp Terminal](https://img.shields.io/badge/Warp_Terminal-01A4FF?style=flat-square&logo=warp&logoColor=white)

---

## 📈 GitHub Activity

<div align="center">

<img src="https://github-trophies.vercel.app/?username=14BryanEspinoza&theme=tokyonight&no-frame=true&no-bg=true&column=7&margin-w=8&margin-h=8" alt="GitHub achievements" />

<img height="190em" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=14BryanEspinoza&theme=tokyonight" alt="GitHub activity summary" />

<img height="190em" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=14BryanEspinoza&theme=tokyonight" alt="Language with the most commits" />

<br/>

<a href="https://committers.top/nicaragua">
  <img src="https://user-badge.committers.top/nicaragua/14BryanEspinoza.svg" alt="Public commit ranking in Nicaragua" />
</a>

</div>

---

## ✉️ Contact

<div align="center">

I'm available for remote work across LATAM or on-site in Nicaragua.

[![Email](https://img.shields.io/badge/14bryespinoza@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:14bryespinoza@gmail.com)
[![WhatsApp](https://img.shields.io/badge/+505_82693769-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/50582693769)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/14bryanespinoza)
[![X](https://img.shields.io/badge/Twitter-111111?style=for-the-badge)](https://x.com/14BryanEspinoza)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge)](https://github.com/14bryanespinoza)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge)](https://www.facebook.com/14bryanespinoza)
[![Portfolio](https://img.shields.io/badge/Portfolio-006EA8?style=for-the-badge)](https://14bryanespinoza.is-a.dev/)

<sub>I code not to solve problems, but to create solutions.</sub>

</div>
