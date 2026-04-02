# MD. Minaj Uddin Portfolio

A modern, responsive portfolio website for MD. Minaj Uddin, built with React, Vite, TypeScript, Tailwind CSS, and Framer Motion. The site presents a polished personal brand with animated sections, featured projects, skills, and direct contact links.

## Overview

This project is a single-page portfolio experience designed to showcase:

- A hero section with profile image, social links, and animated presentation
- An about section highlighting software engineering and web development focus
- A skills section with core technologies and tools
- A featured projects gallery with live project links
- A CraftSite Studio promotional section
- A contact section with email, Instagram, and LinkedIn
- A responsive navigation bar and mobile menu
- Light and dark theme switching

The site uses smooth scrolling, card-based layouts, and motion-driven UI details to create a clean and presentation-ready experience for a hackathon submission.

## Features

- Responsive layout for desktop and mobile
- Animated page sections powered by Framer Motion
- Theme toggle for light and dark modes
- SEO-friendly metadata in `index.html`
- Project showcase with external live demo links
- Contact shortcuts for email and social profiles
- Modern typography using Playfair Display and DM Sans
- Tailwind-based design system with reusable section and card styles

## Tech Stack

- React 18
- TypeScript
- Vite
- Tailwind CSS
- Framer Motion
- React Router DOM
- TanStack Query
- Lucide React
- shadcn/ui-style component primitives

## Project Structure

```text
src/
  App.tsx                Main app shell with routing and providers
  main.tsx               React entry point
  index.css              Global theme tokens and shared styles
  pages/
    Index.tsx            Home page composition
    NotFound.tsx         404 fallback route
  components/
    Navbar.tsx           Sticky navigation and theme toggle
    HeroSection.tsx      Intro section with portrait and socials
    AboutSection.tsx     Personal overview and strengths
    SkillsSection.tsx    Skills and technologies grid
    ProjectsSection.tsx  Featured projects showcase
    CraftSiteSection.tsx CraftSite Studio promo block
    ContactSection.tsx   Contact links and socials
    Footer.tsx           Copyright footer
  assets/                Images used by the portfolio
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- bun, npm, or pnpm

### Install dependencies

```bash
bun install
```

If you prefer npm:

```bash
npm install
```

### Run the development server

```bash
bun dev
```

Or with npm:

```bash
npm run dev
```

The app will usually be available at `http://localhost:5173`.

### Build for production

```bash
bun run build
```

Or with npm:

```bash
npm run build
```

### Preview the production build

```bash
bun run preview
```

## Available Scripts

- `dev` - start the Vite development server
- `build` - generate a production build
- `build:dev` - build in development mode
- `preview` - preview the production build locally
- `lint` - run ESLint across the project
- `test` - run Vitest tests once
- `test:watch` - run Vitest in watch mode

## Sections In The Site

- Home: personal introduction, portrait, and social profiles
- About: background, focus areas, and working style
- Skills: technical toolkit and design/dev capabilities
- Projects: sample websites and portfolio work
- CraftSite Studio: studio branding and outbound links
- Contact: email, Instagram, and LinkedIn

## Content And Links

The project includes live links to sample work such as clinic, school, hotel, calculator, real estate, and portfolio demo pages. It also links to Minaj Uddin's social profiles and email for direct contact.

## Deployment

This project is ready for static hosting platforms such as:

- Vercel
- Netlify
- GitHub Pages

For deployment, build the app and publish the generated `dist` folder.

## Notes For Hackathon Submission

- The UI is clean, responsive, and presentation-friendly.
- The app demonstrates practical frontend composition, motion design, and routing.
- The project is easy to demo because all content is on a single landing page.
- The portfolio already includes metadata for social sharing and browser previews.

## Customization

If you want to adapt this portfolio for another person or team, the main files to update are:

- `src/components/HeroSection.tsx`
- `src/components/AboutSection.tsx`
- `src/components/ProjectsSection.tsx`
- `src/components/ContactSection.tsx`
- `index.html`

## License

This project is currently presented as a personal portfolio, with MIT License
