# Content Directory

All client-specific content lives here. Components and pages READ from these files — they never hardcode business names, services, or pricing.

## site.md
The main content file. Contains everything about the client's business:
- Business name, tagline, description
- Services offered with descriptions and prices
- Contact info, location, social links
- Class schedule (if applicable)

## Rules
- When building a section, pull text from site.md — don't invent content
- Keep content in markdown format for easy editing
- Client can update site.md without touching code
- Images are referenced by filename — actual files go in public/images/
