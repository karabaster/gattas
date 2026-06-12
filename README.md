# gattas.de — Rating page "beste hausplaner software kostenlos"

Static site for the rating agency **Gattas**. Design language derived from dieraumpiraten.de: black/white + accent `#fd2504`, dotted/dashed section borders, rough uneven ("hand-drawn") border-radii, fonts Permanent Marker (display) + Rubik (body).

## Structure

```
gattas/
├── index.html          ← Main rating page (15 tools, promoted: raum-planer-online.de at #2)
├── ueber-uns.html      ← About us
├── kontakt.html        ← Contacts
├── datenschutz.html    ← GDPR privacy policy
├── css/
│   ├── global.css      ← Reset, typography, tokens, header/footer, buttons, cards, tables, FAQ, icons
│   ├── beste-hausplaner-software-kostenlos.css  ← Main page styles
│   ├── kontakt.css     ← Contacts page styles
│   └── ueber-uns.css   ← About page styles
└── README.md
```

## Conventions

- No browser JavaScript: CSS-checkbox mobile menu, `<details>` accordions.
- All icons inline SVG with `currentColor` and ARIA attributes.
- Mobile-first, single breakpoint at 768px.
- Image placeholders are `.img-placeholder` divs containing the image-generation prompt.
- All CTAs link to https://raum-planer-online.de/. Header menu links to internal anchors; footer links to the other .html pages.

## Adding a new page

1. Copy header + footer markup from `index.html`.
2. Create `css/{page-slug}.css` for page-specific styles; keep `global.css` linked first.
3. Update footer/header navigation in **all** existing HTML files.
