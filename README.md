# Raihan — Full-Stack Developer Portfolio

A premium, dark-themed personal portfolio for **Raihan** — Senior Full-Stack Developer & AI Systems Architect (React × Django) from Dhaka, Bangladesh. Rebuilt from a static template into a cinematic "creative developer" experience with a real database-backed content layer.

All content — projects, skills, certificates, FAQs and contact messages — is served live from **Supabase (Postgres)** through **Vercel serverless API routes**. Nothing is hardcoded.

## Highlights

- **Cinematic intro loader** — staggered name reveal with a progress line
- **Custom cursor** — lime dot + spring-trailing ring (auto-disabled on touch devices)
- **Film-grain overlay & scroll progress bar**
- **Animated hero** — clip-reveal display typography (Syne), rotating role ticker, parallax portrait, spinning "open to work" badge
- **About** — word-by-word statement reveal, animated stat counters, frontend/backend focus cards
- **Tech stack** — proficiency bars grouped by Frontend / Backend / DevOps & Cloud / Tools, animated on scroll
- **Selected work** — filterable, layout-animated project grid (SaaS, FinTech, Full-Stack, E-Commerce, Frontend, UI Design) featuring production case studies (ManageAML, BetterFunds, Owly) with real live-site screenshots
- **Certificates, FAQ accordion, contact form** with server-side validation persisted to the database
- **Fully responsive** — full-screen staggered mobile menu, zero horizontal overflow
- Lucide icons, Framer Motion animations, JetBrains Mono accents, film-grain + glow-orb atmosphere

## Tech Stack

| Layer     | Technology |
|-----------|------------|
| Frontend  | React 19, TypeScript, Vite 7, Tailwind CSS v4, Framer Motion, lucide-react |
| Backend   | Vercel serverless functions (`/api/*.js`) |
| Database  | Supabase (Postgres) via `@supabase/supabase-js` |
| Fonts     | Syne (display), Inter (body), JetBrains Mono (labels) |

## Project Structure

```
├── api/                    # Vercel serverless API routes
│   ├── db-client.js        # Shared Supabase client (pre-configured)
│   ├── projects.js         # GET /api/projects
│   ├── skills.js           # GET /api/skills
│   ├── certificates.js     # GET /api/certificates
│   ├── faqs.js             # GET /api/faqs
│   └── messages.js         # POST /api/messages (validated contact form)
├── public/
│   ├── images/projects/    # Project screenshots (incl. live client sites)
│   ├── images/certs/       # Certificate scans
│   ├── images/profile/     # Portraits
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Cursor.tsx      # Custom cursor
│   │   ├── Navbar.tsx      # Fixed nav + mobile overlay menu
│   │   ├── Hero.tsx        # Animated hero with role ticker
│   │   ├── Marquee.tsx     # Infinite scrolling strips
│   │   ├── About.tsx       # Statement, stats, focus cards
│   │   ├── Skills.tsx      # Grouped animated skill bars
│   │   ├── Projects.tsx    # Filterable project grid
│   │   ├── Certificates.tsx
│   │   ├── Faq.tsx         # Accordion
│   │   ├── Contact.tsx     # Validated form -> /api/messages
│   │   ├── Footer.tsx
│   │   └── SectionHeading.tsx
│   ├── lib/
│   │   ├── api.ts          # Typed fetch layer for all routes
│   │   └── motion.ts       # Shared easing / animation presets
│   ├── App.tsx             # Intro loader, data loading, page assembly
│   └── index.css           # Tailwind v4 theme tokens + utilities
└── vercel.json             # Env wiring for Supabase
```

## Database Schema (Supabase)

| Table          | Key columns |
|----------------|-------------|
| `projects`     | `title`, `description`, `image`, `tags` (jsonb), `live_url`, `github_url` (optional), `category`, `year`, `featured`, `sort_order` |
| `skills`       | `name`, `category` (Frontend / Backend / DevOps & Cloud / Tools), `level` (0–100), `sort_order` |
| `certificates` | `title`, `issuer`, `year`, `description`, `image`, `credential_url`, `sort_order` |
| `faqs`         | `question`, `answer`, `sort_order` |
| `messages`     | `name`, `email`, `subject`, `message`, `read`, `created_at` |

## Environment Variables

Create a `.env.local` file from `.env.example` and configure:

- `NEXT_PUBLIC_SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY` (server-side only; never expose it as a `VITE_` variable)

For a deployed Vercel project, add these same variables in the project's Environment Variables settings.

## Local Development

```bash
npm install
cp .env.example .env.local  # then fill in your Supabase values
npm run dev
```

The Vite dev server runs both the frontend and the existing `/api/*` handlers locally. No separate API server or `vercel dev` process is needed.

## Build & Deploy

```bash
npm run build      # type-check (tsc) + production bundle to dist/
```

Deployed on **Vercel** — every push redeploys the static bundle plus the `/api` serverless functions.

---

© 2026 Raihan — designed & built with intent in Dhaka, Bangladesh.
