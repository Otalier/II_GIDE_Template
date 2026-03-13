# Styles Directory

## global.css
The theme file. ALL visual design decisions live here as CSS variables.

## Rules
- NEVER create additional CSS files — use Tailwind classes in components
- NEVER hardcode colours anywhere — always reference variables (--primary, --background, etc.)
- To change the site's look, change variables in global.css — not individual components
- The @theme inline section maps variables to Tailwind — don't edit it manually
- Descriptions are provided above each variable — read them before changing values
- Use https://oklch.com to pick new colours in the correct format
