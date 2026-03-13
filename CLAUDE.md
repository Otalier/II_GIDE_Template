# G.I.D.E Client Site — Template

This is a G.I.D.E client website template. Every client site is built from this base.

## Stack
- **Astro** — static site generator (marketing pages, 0KB JS by default)
- **React** — interactive components via Astro "islands" (only loads JS where needed)
- **ShadCN/ui** — component library (buttons, cards, dialogs, forms, etc.)
- **Tailwind CSS v4** — utility-first styling
- **Paystack** — Nigerian payment gateway (inline checkout)

## Rules — FOLLOW THESE ALWAYS
1. **Use CSS variables from `src/styles/global.css`** — NEVER hardcode colours, font sizes, or spacing
2. **Use ShadCN components from `src/components/ui/`** — don't install other component libraries
3. **Use Tailwind classes** — no inline styles, no separate CSS files per component
4. **React components are islands** — add `client:visible` or `client:load` when using them in .astro files
5. **Content comes from `src/content/site.md`** — don't hardcode business names, services, or pricing in components
6. **Mobile-first** — design for small screens first, add responsive classes for larger screens
7. **Performance** — no unnecessary JavaScript. If it can be static HTML, make it static HTML
8. **Accessibility** — use semantic HTML, alt text on images, proper heading hierarchy (h1 → h2 → h3)

## Folder Structure
```
src/
  pages/          → Astro pages (.astro files)
  components/     → React components (ShadCN + custom)
  content/        → Client content (markdown)
  styles/         → Theme CSS variables
  layouts/        → Shared page layouts (nav, footer, meta)
  lib/            → Utilities (cn helper, etc.)
public/
  images/         → Client images (logo, photos)
```

## Theming
All colours, fonts, spacing, and shape are controlled by CSS variables in `src/styles/global.css`.
To rebrand for a new client:
1. Change the variables in the "CLIENT BRAND" section
2. Update `src/content/site.md` with client info
3. Replace images in `public/images/`

## Payment Integration
Use Paystack Inline JS for simple Astro pages. Use `react-paystack` for React island components.
Never commit real Paystack API keys — use environment variables.

## When Building Sections
- Read the theme variables first — use `var(--primary)` not literal colours
- Read `src/content/site.md` for business name, services, pricing
- Check existing components in `src/components/ui/` before creating new ones
- Keep components small and focused — one component per file
- Use `class` in .astro files, `className` in .tsx files
