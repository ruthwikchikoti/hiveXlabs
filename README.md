# hiveXlabs

> Design. Build. Ship. Repeat.

The marketing website for **hiveXlabs** — a product studio that crafts modern web apps, AI-powered products, and design systems for companies that move fast and care about quality.

## What this site shows

- **Hero** — animated headline, intro, and key metrics (50+ products shipped, 98% client satisfaction, 3x faster delivery, 24/7 support).
- **Trusted by** — a marquee of partner companies (Scaler, InterviewBit, Epicure Robotics, Swifey, Pocket, OpenVision, PazCare, Dark Horse, Psychera).
- **Features & Benefits** — three pinned, scroll-driven sections covering what hiveXlabs offers:
  - Full-Stack Product Development — Next.js, TypeScript, component systems, CI/CD, MVP to scale.
  - AI & Automation — RAG, prompts, evaluations, guardrails, and outcome-driven iteration.
  - Design Systems & Performance — Core Web Vitals, accessibility, security, and observability from day one.
- **Project Portfolio** — horizontally scrolling showcase of work across dating, personal finance, fintech, food delivery, IoT vending, mental health, and events/jobs.
- **Contact** — a brief form that opens the user's mail client to `hello@hivexlabs.com`.
- **Footer** — navigation, social links, and copyright.

## Tech stack

- [Next.js 15](https://nextjs.org) (App Router) + React 19
- TypeScript
- [Tailwind CSS v4](https://tailwindcss.com)
- [GSAP](https://gsap.com) + ScrollTrigger for scroll-pinned animations
- [Framer Motion](https://www.framer.com/motion/) for component motion
- [OGL](https://github.com/oframe/ogl) for the WebGL "Threads" hero background
- [Lenis](https://lenis.darkroom.engineering/) for smooth scrolling
- [Lucide](https://lucide.dev) icons, [Outfit](https://fonts.google.com/specimen/Outfit) font

## Project structure

```
app/
  layout.tsx              # Root layout, metadata, fonts
  page.tsx                # Home page composition
  globals.css             # Tailwind + global styles
  components/
    Hero.tsx              # Animated hero with WebGL background
    Threads.tsx           # OGL/WebGL animated threads
    Legacy.tsx            # "Trusted by" logo marquee
    logoLoop.tsx          # Reusable infinite logo loop
    FeaturesAndBenefits.tsx  # Pinned scroll sections
    ProjectShowcase.tsx   # Horizontal project carousel
    ContactSection.tsx    # Contact form
    Footer.tsx            # Site footer
    GlassSurface.tsx      # Frosted-glass card primitive
components/
  GlassSurface.jsx        # Shared glass surface component
public/                   # Static assets
```

## Getting started

Install dependencies and start the dev server:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the site.

### Available scripts

- `npm run dev` — start the local development server
- `npm run build` — create a production build
- `npm run start` — run the production build
- `npm run lint` — run ESLint

## Contact

- Email: hivexlabsx@gmail.com
