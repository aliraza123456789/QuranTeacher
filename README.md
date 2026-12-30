# Online Quran Teacher

> Modern Next.js 16 & React 19 web platform for an online Quran teaching academy, featuring course showcases, teacher profiles, a kids zone, blog publishing, trial booking with email delivery, and Cloudflare deployment via OpenNext.

![Next.js](https://img.shields.io/badge/Next.js-16.0-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19.0-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4.19-06B6D4?logo=tailwindcss&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Deploy-OpenNext%20Cloudflare-F38020?logo=cloudflare&logoColor=white)
![License](https://img.shields.io/badge/License-ISC-blue)

## Overview

**Online Quran Teacher** (`online-quran-teacher`) is a responsive web application built with Next.js App Router, TypeScript, Tailwind CSS, and Radix UI primitives. It presents courses, instructors, testimonials, blog articles, and a mobile app showcase page, paired with interactive booking and contact workflows powered by email API endpoints and EmailJS.

## Key Features

- **Multi-Page App Router Architecture**:
  - `/` — Full landing page composed of modular sections (`HeroSection`, `TrustSection`, `CoursesSection`, `HowItWorksSection`, `TeachersSection`, `KidsZoneSection`, `TestimonialsSection`, `BlogSection`, `CTASection`)
  - `/blog` & `/blog/[slug]` — Blog listing and article detail pages backed by `src/components/data/blogData.ts`
  - `/mobile-app` — Dedicated mobile app showcase page (`MobileAppPage.tsx`)
- **Interactive Booking & Contact**: `BookingModal`, `BlogModal`, `ComingSoonModal`, and floating `WhatsAppButton`.
- **Email Delivery Pipeline**: Supports Next.js API route (`src/app/api/send-email/route.ts`), serverless Netlify function (`netlify/functions/send-email.js`), and client-side `@emailjs/browser` via `emailService.ts`.
- **Polished Motion & Typography**: Framer Motion (`12.29.3`) with reusable `ScrollReveal` and `StaggerContainer` components, `canvas-confetti`, and configured `Poppins` (headings), `Inter` (body), and `Amiri` (Arabic) font families.
- **Comprehensive UI Component Library**: Accessible Radix UI / shadcn-style primitives under `src/components/ui/` with dark-mode class support (`next-themes`).
- **Cloudflare Edge Deployment**: Pre-configured with `@opennextjs/cloudflare` (`1.3.0`) for building, previewing, and deploying to Cloudflare.

## Tech Stack

| Category | Library / Tool | Version |
| :--- | :--- | :--- |
| Framework | Next.js / React / React DOM | `^16.0.0` / `^19.0.0` |
| Language | TypeScript | `~5.9.3` |
| Styling | Tailwind CSS / PostCSS / Autoprefixer | `^3.4.19` / `^8.5.13` / `^10.5.0` |
| UI Primitives | Radix UI / Lucide Icons / Vaul / CMDK / Sonner | Latest ranges |
| Forms & Validation | React Hook Form / Zod / Hookform Resolvers | `^7.70.0` / `^4.3.5` / `^5.2.2` |
| Animations & Data Viz | Framer Motion / Canvas Confetti / Embla Carousel / Recharts | `^12.29.3` / `^1.9.4` / `^8.6.0` / `^2.15.4` |
| Email | `@emailjs/browser` | `^4.4.1` |
| Edge Deployment | `@opennextjs/cloudflare` | `^1.3.0` |

## Project Structure

```text
QuranTeacher/
├── package.json
├── next.config.mjs
├── tailwind.config.js
├── postcss.config.js
├── eslint.config.js
├── tsconfig.json
├── netlify/
│   └── functions/
│       └── send-email.js             # Serverless email handler (Netlify)
└── src/
    ├── app/
    │   ├── layout.tsx
    │   ├── page.tsx
    │   ├── api/send-email/route.ts   # Next.js API email route
    │   ├── blog/
    │   │   ├── page.tsx
    │   │   └── [slug]/page.tsx
    │   └── mobile-app/page.tsx
    └── components/
        ├── App.tsx
        ├── main.tsx
        ├── animations/               # ScrollReveal, StaggerContainer
        ├── data/                     # blogData.ts
        ├── hooks/                    # use-mobile, useCountUp, useScrollPosition
        ├── lib/                      # emailService.ts, utils.ts
        ├── pages/                    # BlogPage, BlogDetailPage, MobileAppPage
        ├── sections/                 # Hero, Trust, Courses, HowItWorks, Teachers, KidsZone, Testimonials, Blog, CTA
        ├── shared/                   # Navbar, Footer, BookingModal, BlogModal, ComingSoonModal, WhatsAppButton
        └── ui/                       # Radix UI / shadcn-style primitives
```

## Getting Started

### Prerequisites

- Node.js (LTS recommended) and `npm`
- Configure required email service environment variables locally (e.g., in `.env.local`) without committing secrets.

### Installation & Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/aliraza123456789/QuranTeacher.git
   cd QuranTeacher
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Next.js development server:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Script | Command | Description |
| :--- | :--- | :--- |
| `dev` | `npm run dev` | Starts the Next.js development server (`next dev`) |
| `build` | `npm run build` | Builds the app for Cloudflare via `opennextjs-cloudflare build` |
| `start` | `npm run start` | Runs the production Next.js server (`next start`) |
| `lint` | `npm run lint` | Runs ESLint checks via `next lint` |
| `preview` | `npm run preview` | Builds and previews the Cloudflare OpenNext bundle locally |
| `deploy` | `npm run deploy` | Builds and deploys to Cloudflare via OpenNext |

## Maintainer & License

- **Maintainer**: [@aliraza123456789](https://github.com/aliraza123456789)
- **License**: `ISC` (as specified in `package.json`).
