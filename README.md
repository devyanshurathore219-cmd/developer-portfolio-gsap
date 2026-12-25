# Personal Developer Portfolio — React & GSAP

An interactive developer portfolio featuring a scroll-driven canvas hero sequence, custom **GSAP** shutter page transitions with `prefers-reduced-motion` accessibility support, project case studies, and editorial typography (*Instrument Serif*, *Inter*, and *JetBrains Mono*).

## Features

- **Scroll-Driven Canvas Hero (`HeroCanvas.jsx`):** High-depth animated hero sequence synced with scroll progress.
- **GSAP Shutter Page Transitions:** Custom transition context coordinating route changes cleanly while respecting reduced-motion preferences.
- **Portfolio Gallery & Case Studies:** Multi-page navigation across Home, Portfolio Gallery, individual Project Case Studies, and Contact.
- **Editorial UI Sections:** Preloader, sticky cards, editorial services breakdown, animated stat counters, tech stack orbit, and contact modal/finale.

## Tech Stack

- **Core:** React 19, JavaScript (ES6+), Vite 8
- **Routing:** React Router v7
- **Styling:** Tailwind CSS v4, PostCSS, Autoprefixer
- **Animation & Icons:** GSAP 3.15, Lucide React
- **Linting:** oxlint

## Project Structure

```text
src/
├── App.jsx                   # Routes & GSAP TransitionContext
├── pages/
│   ├── Home.jsx
│   ├── PortfolioGallery.jsx
│   ├── ProjectCaseStudy.jsx
│   └── ContactPage.jsx
└── components/
    ├── ContactFinale.jsx     ├── ContactModal.jsx
    ├── EditorialServices.jsx ├── Footer.jsx
    ├── HeroCanvas.jsx        ├── Navbar.jsx
    ├── PortfolioShowcase.jsx ├── Preloader.jsx
    ├── StatCounter.jsx       ├── StickyCard002.jsx
    └── TechStackOrbit.jsx
```

## Getting Started

```bash
git clone https://github.com/devyanshurathore219-cmd/developer-portfolio-gsap.git
cd developer-portfolio-gsap
npm install
npm run dev
```

To build and lint:

```bash
npm run lint
npm run build
```

## Author

**Devyanshu Rathore** — [GitHub](https://github.com/devyanshurathore219-cmd) · [LinkedIn](https://www.linkedin.com/in/devyanshu-rathore-a578303b2)
