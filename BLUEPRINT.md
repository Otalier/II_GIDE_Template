# G.I.D.E Build Blueprint

> Step-by-step recipe for building a client site from this template.
> Follow these steps in order. [CODE] steps are deterministic — same every time.
> [AGENT] steps use AI — give specific instructions, let it iterate until done.

---

## Pre-Build Checklist

Before starting, you need from the client:
- [ ] Business name and tagline
- [ ] List of services with descriptions and prices
- [ ] Contact info (phone, email, address, WhatsApp)
- [ ] Logo file (PNG or SVG)
- [ ] Photos (hero image, team, location — whatever they have)
- [ ] Brand colours (if they have them — otherwise pick from their logo)
- [ ] Social media links

---

## Phase 1: Setup (5 minutes)

### Step 1 — [CODE] Clone and rename
```bash
git clone https://github.com/Otalier/II_GIDE_Template.git [client-name]
cd [client-name]
rm -rf .git
git init
npm install
```

### Step 2 — [CODE] Add client images
Copy logo and photos into `public/images/`.

### Step 3 — [CODE] Set theme colours
Open `src/styles/global.css`. Update the "CLIENT BRAND" section:
- `--primary` → client's main brand colour
- `--primary-foreground` → text on primary (usually white)
- `--secondary` → supporting colour
- `--accent` → highlight colour
- `--radius` → shape feel (0 = sharp, 0.5 = balanced, 1+ = soft)
- `--font-heading` → heading font (import it at top of file)

Use https://oklch.com to convert hex colours to oklch format.

### Step 4 — [CODE] Fill client content
Open `src/content/site.md`. Fill in ALL fields:
- Business name, tagline, description
- Services with prices
- Contact details
- Social links
- Schedule (if applicable)

---

## Phase 2: Build (Agent does this)

### Step 5 — [AGENT] Generate hero section
**Goal:** A hero section that matches the client's brand and business type.
**Input:** Theme colours are set. Content is in site.md. Logo is in public/images/.
**Instructions to agent:**
```
Read src/content/site.md and src/styles/global.css.
Build a hero section in src/pages/index.astro that:
- Uses the business name and tagline from site.md
- Uses theme CSS variables for all colours and spacing
- Has a clear CTA button linking to #services or a signup/contact action
- Is mobile-first and responsive
- Looks professional and matches the business type
Iterate until the hero looks polished. Check with a screenshot.
```

### Step 6 — [AGENT] Generate services section
**Goal:** Display the client's services in an attractive grid.
**Instructions to agent:**
```
Read services from src/content/site.md.
Build a services section using ShadCN Card components.
- One card per service with name, description, and price
- Use theme variables for colours, spacing, and border radius
- Responsive grid: 1 column mobile, 2 tablet, 3 desktop
Iterate until the layout is clean and balanced.
```

### Step 7 — [AGENT] Generate remaining sections
**Goal:** About, testimonials, contact, and any business-specific sections (e.g. class schedule for a gym).
**Instructions to agent:**
```
Read src/content/site.md for content.
Build the remaining sections in index.astro:
- About section with business description
- Testimonials (if provided in site.md)
- Schedule/timetable (if applicable — use a clean table or card layout)
- Contact section with phone, email, address, WhatsApp link
- Footer with copyright and "Built by G.I.D.E" link
Use theme variables. Mobile-first. Keep it clean.
```

### Step 8 — [AGENT] Add navigation
**Goal:** Sticky nav bar with logo and section links.
**Instructions to agent:**
```
Add a navigation bar to BaseLayout.astro or index.astro:
- Business logo (from public/images/)
- Links to each section (#services, #about, #contact)
- Mobile hamburger menu using ShadCN Sheet component
- Sticky at top, blurred background
- Height matches --nav-height variable
```

---

## Phase 3: Polish (Agent does this)

### Step 9 — [AGENT] Add animations
**Instructions to agent:**
```
Add subtle entrance animations to sections:
- Fade-in on scroll for service cards, about section, testimonials
- Use CSS animations or GSAP if installed — no heavy libraries
- Keep it subtle — professional, not flashy
```

### Step 10 — [AGENT] Mobile check
**Instructions to agent:**
```
Review every section at mobile width (375px).
Fix any:
- Text overflow or wrapping issues
- Buttons too small to tap (min 44px touch target)
- Images not responsive
- Spacing too tight or too loose on small screens
Screenshot each section at mobile width to verify.
```

### Step 11 — [AGENT] SEO and performance
**Instructions to agent:**
```
- Verify all images have alt text
- Check heading hierarchy (one h1, h2s for sections, h3s for subsections)
- Ensure meta title and description are set in BaseLayout
- Run `npm run build` — fix any build errors
- Check bundle size — should be near 0KB JS for static sections
```

---

## Phase 4: Payment (if client needs checkout)

### Step 12 — [CODE] Add Paystack
```bash
npm install react-paystack
```

### Step 13 — [AGENT] Build checkout component
**Instructions to agent:**
```
Create src/components/PaystackCheckout.tsx:
- React component using react-paystack
- Reads amount from props
- Uses Paystack test key from environment variable (import.meta.env.PUBLIC_PAYSTACK_KEY)
- Success callback shows a confirmation message
- Use as Astro island: <PaystackCheckout client:visible amount={10000} />
NEVER hardcode API keys in the component.
```

### Step 14 — [CODE] Add environment variable
Create `.env`:
```
PUBLIC_PAYSTACK_KEY=pk_test_xxxxx
```
Add `.env` to `.gitignore`.

---

## Phase 5: Deploy

### Step 15 — [CODE] Deploy to Vercel
```bash
npm run build          # verify build works
npx vercel             # deploy (follow prompts)
```

### Step 16 — [YOU] Review and send to client
- Open the preview URL on your phone
- Check every section
- Send link to client for feedback
- Iterate based on feedback

---

## Time Estimate

| Phase | Time |
|-------|------|
| Setup (Steps 1-4) | 5-10 min |
| Build (Steps 5-8) | 20-40 min (agent works, you review) |
| Polish (Steps 9-11) | 10-20 min |
| Payment (Steps 12-14) | 10 min |
| Deploy (Steps 15-16) | 5 min |
| **Total** | **~1-2 hours** |
