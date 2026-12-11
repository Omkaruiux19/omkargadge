# Project Context & Coding Standards

## Architecture & Stack
- Framework: React / Next.js with strict TypeScript (`.tsx` / `.ts`).
- Styling: Tailwind CSS with clean, minimal, dark-mode-first tokens and subtle tactile neomorphic depth—avoid visual clutter.
- Motion & 3D: Prefer GPU-composited properties (`transform`, `opacity`) and smooth spring/scroll-driven animations (Framer Motion / GSAP / Three.js) over layout-thrashing properties (`top`, `left`, `width`, `height`).

## TypeScript Rules
- Never use `any`; define explicit interfaces or types for all props, animation configs, and portfolio project data.
- Keep components modular, single-responsibility, and under ~150 lines where practical.
- Always wrap browser-only APIs (`window`, `document`, `requestAnimationFrame`, WebGL/canvas refs) inside `useEffect` or client-only guards so SSR/build steps never fail.

## Animation & Performance Guardrails
- Clean up every `requestAnimationFrame`, scroll listener, and GSAP/Three.js instance on component unmount.
- Respect `prefers-reduced-motion` when writing scroll-driven or auto-rotating sequences.
- Maintain 60fps performance: throttle or memoize heavy scroll handlers and avoid unnecessary React re-renders during continuous scroll progress.

## Output Preferences
- Provide complete, copy-pasteable TypeScript code blocks rather than partial snippets with placeholders.
- Keep explanations concise and focused on architecture, performance trade-offs, and visual feel.
-
