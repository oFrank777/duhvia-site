<div align="center">

<img src=".github/assets/banner.svg" alt="DUHVIA — sitio web de agencia digital" width="100%">

[![Demo](https://img.shields.io/badge/demo-duhvia--site.vercel.app-000000?logo=vercel&logoColor=white)](https://duhvia-site.vercel.app)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-0055FF?logo=framer&logoColor=white)

</div>

Sitio oficial de **DUHVIA**, agencia de innovación digital que ofrece desarrollo web, e-commerce, plataformas a medida, branding y UX, y contenido para redes sociales. Es una SPA con React 19 y TypeScript: el contenido está separado en módulos de datos y las animaciones usan Framer Motion.

**Demo:** https://duhvia-site.vercel.app

## Páginas

| Ruta | Página |
|---|---|
| `/` | Inicio: propuesta de valor, servicios, métricas, logos y testimonios |
| `/sobre-nosotros` | Equipo y misión |
| `/servicios` | Catálogo de servicios y planes de precios |
| `/portafolio` | Casos y proyectos |
| `/blog` | Artículos |
| `/contacto` | Formulario de contacto |

## Arquitectura

```
src/
├── components/   # Navbar, Footer, ServiceCard, PricingCard, ProjectCard,
│                 # TestimonialSlider, LogosMarquee, StatsStrip, FAQ, ImageShowcase
├── data/         # projects.ts, services.tsx, testimonials.ts (contenido tipado, sin hardcodear en la UI)
├── pages/        # una vista por ruta (React Router 7)
└── main.tsx
```

El contenido editorial (servicios, proyectos, testimonios) vive en `src/data/`, así que actualizarlo no exige tocar los componentes.

## Ejecutar en local

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # verificación de tipos (tsc -b) + build de producción
```

## Licencia

MIT © 2025 DUHVIA
