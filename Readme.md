<p align="center">
  <strong>Español</strong> · <a href="./Readme.en.md">English</a>
</p>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=26&pause=1200&color=818CF8&center=true&vCenter=true&width=620&lines=Desarrollador+Frontend;Interfaces+r%C3%A1pidas+y+accesibles;Astro+%C2%B7+React+%C2%B7+TypeScript;Flujo+de+trabajo+potenciado+por+IA" alt="Desarrollador Frontend · Interfaces rápidas y accesibles · Flujo de trabajo potenciado por IA" />

![Astro](https://img.shields.io/badge/Astro-4B4B4B?style=for-the-badge&logo=astro&logoColor=BC52EE)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

</div>

---

## 👋 Sobre mí

Ingeniero en Sistemas (2026) y desarrollador frontend. En 2022 empecé de forma autodidacta en desarrollo web; en 2024 completé el programa de Mentors International y en 2026 construí y desplegué mi primer sistema full-stack. Mis primeros proyectos (2024–2025), hechos con HTML, CSS y JavaScript, están en [@Bryan14Saenz](https://github.com/Bryan14Saenz).

Hoy construyo interfaces rápidas y accesibles con Astro, React, TypeScript y Tailwind CSS, con un flujo de trabajo potenciado por IA. Mi siguiente meta es profundizar en backend, bases de datos y arquitecturas para consolidarme como desarrollador Full-Stack.

---

## 🎯 Proyectos

### [📚 note-management-system](https://github.com/14BryanEspinoza/note-management-system)

Sistema de gestión académica full-stack: autenticación, estudiantes, notas, reportes con gráficos y exportación CSV. Construido con React 19, Vite 8, Express 5, Sequelize 6, SQLite y Zod, con deploy en Vercel y Railway.

💡 Lo que aprendí

- **Autenticación y sesiones en servidor** — contraseñas con `scrypt` y salt aleatorio, tokens de 32 bytes persistidos en SQLite con expiración y revocación en logout
- **API y datos tipados** — Zod estricto en cada endpoint, `helmet` con CSP, CORS por lista blanca y rate limit; Sequelize 6 sobre SQLite con borrado en cascada
- **Pruebas y accesibilidad** — Vitest + Supertest y Testing Library con umbrales de cobertura, más 11 pruebas E2E con Playwright y `axe-core` sin violaciones
- **Deploy con persistencia** — frontend en Vercel, API en Railway con volumen SQLite y Docker Compose con nginx sin privilegios

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white) — [**Demo ↗**](https://note-management-system-tawny.vercel.app/) · [**Repo ↗**](https://github.com/14BryanEspinoza/note-management-system)

---

### [🎨 portfolio-web](https://github.com/14BryanEspinoza/portfolio-web)

Portafolio personal con 13 proyectos web y full-stack (Astro 7, React 19, TypeScript y Tailwind CSS v4), stack por niveles, trayectoria y contacto. El sitio está construido con Astro 7, Tailwind CSS v4, TypeScript y Zod: catálogo en Content Collections, filtros por tecnología, SEO con datos estructurados y deploy automático a GitHub Pages sobre dominio propio.

💡 Lo que aprendí

- **Catálogo tipado y filtros** — 13 proyectos en Content Collections validadas con Zod y filtros por tecnología (Todos, Full-Stack, React, Astro) en JavaScript puro, progresivos sin JS
- **SEO técnico completo** — metadatos, Open Graph con imagen 1200×630, JSON-LD `Person` e `ItemList`, sitemap y `robots.txt`
- **Design system y assets self-hosted** — tokens en `@theme` de Tailwind v4, JetBrains Mono en WOFF2 con preload e imágenes optimizadas con Sharp en WebP/AVIF
- **Calidad y deploy** — Husky + lint-staged en cada commit; lint, formato, `astro check` y build en CI con quality gate antes de GitHub Pages

![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white) — [**Demo ↗**](https://14bryanespinoza.is-a.dev/) · [**Repo ↗**](https://github.com/14BryanEspinoza/portfolio-web)

---

### [🌋 nica-page](https://github.com/14BryanEspinoza/nica-page)

Guía turística de Nicaragua con 47 entradas repartidas en cinco secciones: turismo, gastronomía, historia, cultura y flora y fauna. Astro 7 en modo estático con Content Collections validadas con Zod en build.

💡 Lo que aprendí

- **Content Collections con Zod** — 47 entradas en Markdown validadas en build: un frontmatter inválido rompe el build en vez de publicar contenido roto
- **Imágenes y navegación** — `astro:assets` + Sharp con variantes AVIF/WebP y `srcset` responsive, más View Transitions con prefetch entre rutas sin SPA
- **SEO por ruta** — `title`, `description` y `keywords` únicos, `canonical` y Open Graph dinámicos, sitemap y `robots.txt`

![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Content Collections](https://img.shields.io/badge/Content_Collections-334155?style=flat-square&logoColor=white) — [**Demo ↗**](https://14bryanespinoza.github.io/nica-page/) · [**Repo ↗**](https://github.com/14BryanEspinoza/nica-page)

---

### Otros proyectos

| Proyecto | Descripción | Stack | Demo |
| --- | --- | --- | --- |
| [FakeStore](https://github.com/14BryanEspinoza/fake-store) | Tienda virtual con catálogo, búsqueda, filtros, carrito persistente y perfil editable | React 19, React Router 7, Zod | [Demo ↗](https://fakestore-two-ashy.vercel.app) |
| [Dashboard App](https://github.com/14BryanEspinoza/dashboard-app) | Panel de inventario y ventas con KPIs, gráficos y respaldos CSV/JSON | React 19, Chart.js, Zod | [Demo ↗](https://dashboard-app-eight-blond.vercel.app/) |
| [Games App](https://github.com/14BryanEspinoza/games-app) | Arcade de minijuegos con reto diario y puntajes validados | React 19, Tailwind, Zod | [Demo ↗](https://games-app-14be.vercel.app/) |
| [Todo App](https://github.com/14BryanEspinoza/todo-app) | Gestor de tareas con prioridades, vencimientos, tema y respaldos JSON | React 19, Tailwind, Zod | [Demo ↗](https://todo-app-seven-mu-97.vercel.app/) |
| [TranslateApp](https://github.com/14BryanEspinoza/translate-app) | Traductor de 15 idiomas con swap, lectura en voz alta e historial | React 19, MyMemory API, Zod | [Demo ↗](https://translate-app-two-ochre.vercel.app/) |
| [Space Tourism](https://github.com/14BryanEspinoza/space-tourism) | Sitio de turismo espacial con rutas estáticas y tabs accesibles | Astro 7, Tailwind, Zod | [Demo ↗](https://14bryanespinoza.github.io/space-tourism/) |

Los 13 proyectos, con demo y repo, están en [**el portafolio ↗**](https://14bryanespinoza.is-a.dev/#projects).

---

## 🧭 Cómo trabajo

| Principio | En la práctica |
| --- | --- |
| **Mobile-first** | Diseño y maqueto desde 360 px. Los breakpoints agregan detalle, no reparan lo que faltó. |
| **Accesibilidad por defecto** | HTML semántico, contraste AA, foco visible y `aria-label` en iconos. Se revisa en cada cambio, no al final. |
| **Calidad automatizada** | TypeScript strict, ESLint y Prettier. Husky + lint-staged en los proyectos que usan hooks; el CI valida lint, formato, tipos y build en todos. |
| **Entrega continua** | GitHub Actions valida y despliega a GitHub Pages en cada push a `main`; los proyectos full-stack suman Vercel + Railway y Docker Compose. |
| **Contenido tipado** | Los datos se validan en build con Zod: un error de contenido rompe el build, no el sitio publicado. |
| **Documentación como entregable** | Cada repo declara su alcance real en el README: qué hace, cómo correrlo y qué queda fuera. |

---

## 🤖 Cómo uso IA

Trabajo con asistencia de IA (OpenCode, Antigravity, Warp) y lo digo abiertamente: la uso para acelerar, no para delegar el criterio. Lo que automatizo y lo que verifico yo:

| Lo que automatizo | Lo que verifico yo |
| --- | --- |
| Scaffolding de componentes y configuración inicial | Que cada endpoint valide con Zod y devuelva errores tipados |
| Primer borrador de tests y de documentación | Pruebas reales con umbrales de cobertura, `axe-core` sin violaciones y Lighthouse en CI |
| Refactors repetitivos y migraciones mecánicas | Que lint, formato, tipos, build y presupuesto de bundle sigan en verde antes de cada push |

---

## 🛠️ Stack

**Frontend**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)

**Herramientas**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Backend**

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=flat-square&logo=sequelize&logoColor=white)

**Base de datos**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Calidad**

![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white) ![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=flat-square&logo=prettier&logoColor=black) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Testing Library](https://img.shields.io/badge/Testing_Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

**IA asistida**

![Antigravity](https://img.shields.io/badge/Antigravity-475569?style=flat-square) ![OpenCode](https://img.shields.io/badge/OpenCode-334155?style=flat-square&logo=opencode&logoColor=white) ![Warp Terminal](https://img.shields.io/badge/Warp_Terminal-01A4FF?style=flat-square&logo=warp&logoColor=white)

---

## 📈 Actividad en GitHub

<div align="center">

<img src="https://github-trophies.vercel.app/?username=14BryanEspinoza&theme=tokyonight&no-frame=true&no-bg=true&column=7&margin-w=8&margin-h=8" alt="Logros de GitHub" />

<img height="190em" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=14BryanEspinoza&theme=tokyonight" alt="Resumen de actividad en GitHub" />

<img height="190em" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=14BryanEspinoza&theme=tokyonight" alt="Lenguaje con más commits" />

<br/>

<a href="https://committers.top/nicaragua">
  <img src="https://user-badge.committers.top/nicaragua/14BryanEspinoza.svg" alt="Ranking de commits públicos en Nicaragua" />
</a>

</div>

---

## ✉️ Contacto

<div align="center">

Estoy disponible para trabajo remoto en LATAM o presencial en Nicaragua.

[![Email](https://img.shields.io/badge/14bryespinoza@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:14bryespinoza@gmail.com)
[![WhatsApp](https://img.shields.io/badge/+505_82693769-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/50582693769)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/14bryanespinoza)
[![X](https://img.shields.io/badge/Twitter-111111?style=for-the-badge)](https://x.com/14BryanEspinoza)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge)](https://github.com/14bryanespinoza)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge)](https://www.facebook.com/14bryanespinoza)
[![Portafolio](https://img.shields.io/badge/Portafolio-006EA8?style=for-the-badge)](https://14bryanespinoza.is-a.dev/)

<sub>Programo no para resolver problemas, sino para crear soluciones.</sub>

</div>
