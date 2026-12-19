# react-component-integration-setup

A Next.js (App Router) + TypeScript + Tailwind CSS v4 project set up the shadcn/ui way, with the **Orbit Cards Hero** component integrated.

## Structure

- `components/ui/orbit-cards-hero.tsx`: the `OrbitHero` component (client component with self-contained styles)
- `components/ui/demo.tsx`: demo with default settings
- `app/page.tsx`: renders the demo on the homepage
- `components.json`, `lib/utils.ts`: shadcn/ui configuration and the `cn()` helper

## Run

```bash
npm install
npm run dev
```

Add `?still` to the URL to turn off the animation (useful for screenshots). `hero-preview.png` is a screenshot taken in a sandbox where remote images were blocked.
