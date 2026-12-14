# Cruise Booking Website (flight-app)

A multi-page marketing and lead-generation website for a cruise booking agency, built with Next.js 15, Tailwind CSS and shadcn/ui-style components. Sample brand: "Royal Cruise Bookings".

[![Live](https://img.shields.io/badge/live-flight--app10.vercel.app-2ea44f)](https://flight-app10.vercel.app)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19%20RC-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-11-0055FF?logo=framer&logoColor=white)
![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/flight-app)

> The repository is named `flight-app`, but the project is a **cruise** booking site (the npm package is `cruise-app`).

## What it does

A call-driven sales site: visitors browse cruise lines and destinations, use a search form, and are pushed to book by phone or contact form. All site copy, contact details and content live in typed config files, so the whole site can be re-branded by editing `src/config/`.

## Features

- **Content-driven pages:** cruise lines (`/cruisers/[slug]`) with fleet details, and destinations (`/destinations/[slug]`), both generated from TypeScript config (`src/config/cruisers.ts`, `src/config/destinations.ts`).
- **Search form:** destination, departure port, length and date selectors that route to `/search` with query parameters. Results are a placeholder: the page shows a "call us" prompt, there is no live cruise inventory.
- **Lead capture:** contact page and book-now dialogs, banners and a start popup with a click-to-call phone number. The `/api/contact` route currently only validates required fields and returns success; it does not send or store messages.
- **Motion and UX:** Lenis smooth scrolling, page transitions, Framer Motion animations (blur-in, fade-in, number ticker), loading overlay.
- **SEO basics:** metadata and Open Graph image, `sitemap.ts`, `robots.ts`.
- **Legal pages:** privacy, terms, refunds, disclaimer and legal notice templates.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 15 (App Router), React 19 RC, TypeScript |
| Styling / UI | Tailwind CSS 3, Radix UI primitives, shadcn/ui pattern (`components.json`), cmdk, vaul, sonner, lucide-react |
| Motion | Framer Motion, Lenis |
| State | Zustand |
| Dates | date-fns, react-day-picker |

## Architecture

```mermaid
flowchart TD
    Config["src/config: site data, cruisers, destinations"] --> Pages
    subgraph Pages["Next.js App Router pages"]
        Home["/ (sections: hero, destinations, ships, testimonials, ...)"]
        Cruisers["/cruisers/[slug]"]
        Dest["/destinations/[slug]"]
        Search["/search"]
        Contact["/contact"]
    end
    Home --> Form["cruise-search-form"]
    Form -->|"query params: dest, port, length, date, line"| Search
    Contact -->|"POST"| API["/api/contact (validation only)"]
    Search --> CTA["Call us / book now CTA"]
```

## Project structure

```
src/
  app/              routes: home, about, contact, cruisers, destinations, search, legal pages, api/contact
  components/
    sections/       landing page sections (hero, destinations, ships, stats, testimonials, ...)
    animations/     blur-in, fade-in, gradual-spacing, number-ticker
    ui/             shadcn-style primitives
  config/           site config, cruise lines, destinations, footer links
  lib/              utilities, Lenis setup, date helpers
  store/            Zustand store (loading overlay)
public/             images (hero, destinations, ships, cruise lines), logo, Open Graph image
```

## Getting started

Prerequisites: Node.js 18.18+ and Yarn (a `yarn.lock` is committed; npm also works).

```bash
yarn install
yarn dev        # http://localhost:3001 (port set in package.json)
```

Other scripts: `yarn build`, `yarn start`, `yarn lint`.

## Status and notes

- Brand name, contact details, testimonials and statistics are defined in `src/config/` and the section components; replace them with your own before reusing the project.
- Cruise line names and logos belong to their respective owners and are used for illustration only.
- The root layout loads an Umami analytics script from a third-party host (`src/app/layout.tsx`); remove or replace it with your own analytics before reusing the project.
- Remaining to-dos are tracked in `_todos.md` (for example moving secrets to `.env` and changing the primary color).

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
