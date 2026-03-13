# Components Directory

## ui/
Pre-installed ShadCN components. Do NOT edit these directly — they are the base library.
Available: button, card, dialog, input, label, separator, badge, avatar, sheet, navigation-menu, accordion, tabs, textarea, select.

To add more ShadCN components: `npx shadcn@latest add [component-name]`

## Custom Components
Create client-specific components alongside the ui/ folder (NOT inside it).
Example: `Hero.tsx`, `PricingSection.tsx`, `ClassSchedule.tsx`

## Rules
- Import ShadCN components from `@/components/ui/[name]`
- Use `cn()` from `@/lib/utils` for conditional classes
- Use Tailwind classes — no inline styles
- Read colours from CSS variables (e.g. `text-primary`, `bg-muted`) — NEVER hardcode colours
- Export components as named exports for Astro islands: `export function Hero() {}`
- Keep components focused — one responsibility per file
- Props over hardcoded values — make components reusable
