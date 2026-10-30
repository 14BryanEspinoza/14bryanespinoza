<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=26&pause=1200&color=818CF8&center=true&vCenter=true&width=620&lines=Desarrollador+Frontend;Interfaces+r%C3%A1pidas+y+accesibles;Astro+%C2%B7+TypeScript+%C2%B7+Tailwind+CSS;Flujo+de+trabajo+potenciado+por+IA" alt="Desarrollador Frontend · Interfaces rápidas y accesibles · Astro, TypeScript y Tailwind CSS · Flujo de trabajo potenciado por IA" />

![Astro](https://img.shields.io/badge/Astro-4B4B4B?style=for-the-badge&logo=astro&logoColor=BC52EE)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

</div>

---

## 🎯 Proyectos

### [🎨 portfolio-web](https://github.com/14BryanEspinoza/portfolio-web)

Sitio personal con proyectos, stack por niveles, trayectoria y contacto. Construido con Astro 7, Tailwind CSS v4 y TypeScript: HTML estático, SEO por sección y deploy automático a GitHub Pages sobre dominio propio.

💡 Lo que aprendí

- **Design system propio** — tokens de color y tipografía en `@theme`, sin archivo de configuración JS
- **SEO técnico completo** — metadatos por página, Open Graph con imagen generada a 1200×630 y datos estructurados con JSON-LD
- **Cero dependencias externas en runtime** — tipografía self-hosted en WOFF2 y assets optimizados con Sharp en build
- **Calidad como puerta de entrada** — lint, format y `astro check` corren en CI antes del deploy

![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white) — [**Demo ↗**](https://14bryanespinoza.is-a.dev/) · [**Repo ↗**](https://github.com/14BryanEspinoza/portfolio-web)

---

### [🌋 nica-page](https://github.com/14BryanEspinoza/nica-page)

Guía turística de Nicaragua con 47 entradas repartidas en cinco secciones: turismo, gastronomía, historia, cultura y naturaleza. Astro 7 en modo estático con Content Collections validadas en build.

💡 Lo que aprendí

- **Content Collections con Zod** — si un frontmatter falta o es inválido, el build falla en vez de publicar contenido roto
- **Imágenes optimizadas en build** — `astro:assets` + Sharp con variantes AVIF/WebP y `srcset` responsive
- **View Transitions con prefetch** — navegación instantánea entre rutas sin SPA
- **SEO por ruta** — `title`, `description` y `keywords` únicos, `canonical` y Open Graph dinámicos, más sitemap y `robots.txt`

![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Content Collections](https://img.shields.io/badge/Content_Collections-334155?style=flat-square&logoColor=white) — [**Demo ↗**](https://14bryanespinoza.github.io/nica-page/) · [**Repo ↗**](https://github.com/14BryanEspinoza/nica-page)

---

## 🧭 Metodologías

| Principio | En la práctica |
| --- | --- |
| **Mobile-first** | Diseño y maqueto desde 360 px. Los breakpoints agregan detalle, no reparan lo que faltó. |
| **Accesibilidad por defecto** | HTML semántico, contraste AA, foco visible y `aria-label` en iconos. Se revisa en cada cambio, no al final. |
| **Calidad automatizada** | TypeScript strict, ESLint y Prettier. Husky + lint-staged los ejecutan en cada commit y el CI bloquea si fallan. |
| **Entrega continua** | GitHub Actions construye y despliega a GitHub Pages en cada push a `main`, con quality gate previo. |
| **Contenido tipado** | Los datos se validan en build con Zod: un error de contenido rompe el build, no el sitio publicado. |
| **Documentación como entregable** | Cada repo declara su alcance real en el README: qué hace, cómo correrlo y qué queda fuera. |

---

## 🛠️ Stack

**Frontend**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

**Herramientas**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Backend**

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)

**Base de datos**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Calidad**

![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white) ![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=flat-square&logo=prettier&logoColor=black)

**IA asistida**

![Antigravity](https://img.shields.io/badge/Antigravity-475569?style=flat-square) ![OpenCode](https://img.shields.io/badge/OpenCode-334155?style=flat-square&logo=opencode&logoColor=white) ![Warp Terminal](https://img.shields.io/badge/Warp_Terminal-01A4FF?style=flat-square&logo=warp&logoColor=white)

---

## 📊 GitHub Stash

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

**¿Tienes un proyecto en mente o buscas un frontend para tu equipo?**

Estoy disponible para trabajo remoto en LATAM o presencial en Nicaragua.

[![Email](https://img.shields.io/badge/14bryespinoza@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:14bryespinoza@gmail.com)
[![WhatsApp](https://img.shields.io/badge/+505_8269_3769-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/50582693769)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/14bryanespinoza)
[![X](https://img.shields.io/badge/X-111111?style=flat-square&logo=x&logoColor=white)](https://x.com/14BryanEspinoza)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/14bryanespinoza)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/14bryanespinoza)
[![Portafolio](https://img.shields.io/badge/Portafolio-006EA8?style=flat-square&logo=googlechrome&logoColor=white)](https://14bryanespinoza.is-a.dev/)

<sub>Programo no para resolver problemas, sino para crear soluciones.</sub>

</div>
