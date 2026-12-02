# Jardim Depressa landing page

A scroll-driven landing page for the São Paulo rock band Jardim Depressa, built with Next.js, GSAP, Lenis, and Motion.

![Hero section of the Jardim Depressa landing page](docs/readme/hero.png)

**Live demo:** [jd-landing-demo.vercel.app](https://jd-landing-demo.vercel.app)

## What it is

A one-page site with shows, music, merch, and a press kit. The page text is in Brazilian Portuguese. The hero has two design variants, `paste-up` and `sessão`. A fixed button in the bottom-left corner switches between them and saves the choice in `localStorage`.

## Technical highlights

- **One frame loop for the whole page.** `SmoothScroll.tsx` runs Lenis with `autoRaf: false` inside `gsap.ticker` and calls `ScrollTrigger.update` on each Lenis scroll event. The audio analyser in `audio-preview.ts` uses the same ticker instead of a second `requestAnimationFrame`.
- **Custom scroll snap.** `src/lib/snap-continuo.ts` replaces the `lenis/snap` plugin. It aims at the point where the gesture will land (`lenis.targetScroll`), scales duration with the square root of the distance (0.3 s to 1.05 s), and uses an easing curve that starts and ends at zero velocity. It never pulls the reader back more than 35% of a panel against the scroll direction.
- **Sticky panel stack.** `PanelStack.tsx` stacks sibling `sticky top-0 h-svh` panels, so each panel slides over the one before it. Scroll progress for each act goes into Motion values, not React state, so scrolling does not re-render the tree.
- **Audio-reactive previews.** `audio-preview.ts` plays short clips through one shared `<audio>` element and a Web Audio `AnalyserNode`. It normalizes bass, mid, and treble against an adaptive floor and ceiling, and detects bass hits. Subscribers write each frame straight to SVG paths and inline styles, not through `setState`.
- **Reduced motion.** The hero, marquee, panel stack, merch, and music sections check `prefers-reduced-motion`. GSAP uses `gsap.matchMedia` and Motion components use `useReducedMotion`. Under reduced motion the intro curtain is shorter, the panel stack freezes decorative movement, and the audio analyser is never built.

## Tech stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS 4
- GSAP with ScrollTrigger, Lenis, Motion
- Deployed on Vercel. `next build` prerenders every route as static content.

## Run locally

You need Node.js and npm.

```bash
npm ci
npm run dev
```

Open http://localhost:3000. To build a production version, run `npm run build`, then `npm run start`.

## Project layout

```text
src/
	app/            layout, page, global CSS, icons
	components/     page sections (Events, Music, MerchChapter, WhoWeAre, Footer)
	components/hero-lab/   the two hero variants and the variant switcher
	data/site.ts    links, show dates, and products
	lib/            scroll snap, Lenis helpers, audio analysis, easing curves
	fonts/          local display fonts
public/             photos, brand SVGs, product images, audio clips
```
