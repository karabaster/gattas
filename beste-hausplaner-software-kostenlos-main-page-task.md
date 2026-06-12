# MAIN PAGE TASK: beste hausplaner software kostenlos

**Domain:** gattas.de · **Brand:** Gattas · **Language:** German
**Page target:** Rating page by independent rating agency Gattas. 15 free home-planner tools tested; promoted service **raum-planer-online.de** at **position #2**. All CTA links → https://raum-planer-online.de/. Menu links → internal anchors.
**Design reference:** https://www.dieraumpiraten.de/ (overrides the eToro reference in the uploaded page plan)

---

## 1. Design System (derived from dieraumpiraten.de)

- **Palette:** white background, black (`#111`/`#000`) text and structural elements, accent **`#fd2504`** for CTAs, badges, highlights. No other accent colors.
- **Borders:** sections separated by **dotted and dashed black borders** (`border: 3px dashed #111` / `2px dotted #111`); cards with **uneven, rough borders** — implement via irregular `border-radius` values (e.g. `255px 15px 225px 15px / 15px 225px 15px 255px`) giving a hand-drawn look, plus slight `transform: rotate(-0.5deg)` on accents.
- **Typography:** display font **"Permanent Marker"** (handwritten marker, Google Fonts) for H1/H2/badges/labels — matching dieraumpiraten's hand-drawn pirate aesthetic; body font **"Rubik"** (clean sans). Headings mix lowercase/UPPERCASE playfully (dieraumpiraten pattern: "so einfach geht's", "DARf's ein bisschen mehr sein?").
- **Buttons:** chunky, black border 3px, white→`#fd2504` fill on primary, rough border-radius, hard offset box-shadow (`4px 4px 0 #111`), shadow shifts on hover.
- **Tone:** playful but trustworthy — Du-Form, direct, like dieraumpiraten ("AHOI"-style energy) but calibrated to a rating agency: opinions allowed, facts precise.
- **Icons:** ~12 inline SVG, hand-drawn feel (stroke 2–2.5, slightly rounded), `currentColor`: check, cross, star, chevron, arrow, hamburger, blueprint, 3D cube, euro tag, monitor/devices, ruler, shield.

## 2. Page Structure (12 blocks, from approved page plan)

1. **Hero** — H1 `Beste Hausplaner Software kostenlos: 15 Tools im ehrlichen Test`, subline "Getestet von der Gattas-Redaktion · Stand Juni 2026", trust microcopy, primary CTA "Zum Testsieger-Tipp" → raum-planer-online.de. Image placeholder with generation prompt.
2. **Methodik-Strip** — 4 criteria cards (Benutzerfreundlichkeit, Funktionsumfang, Kosten, Export) with SVG icons, dashed-border cards.
3. **Top-3 Podium** — Planner 5D / **raum-planer-online.de (highlighted, badge "Preis-Leistungs-Tipp der Redaktion", rough red border)** / Sweet Home 3D; star SVGs, mini-verdicts; CTA only on card #2.
4. **Vergleichstabelle** (`#vergleich`) — 15 rows; columns Platz, Software, Kostenlos-Umfang, Einstiegspreis, 3D-Rendering, Plattformen, Bewertung; SVG check/cross; zebra rows; horizontal scroll on mobile; inline CTA only row #2; row #2 highlighted.
5. **Promo-Banner** — `#fd2504` background block, rough borders: why raum-planer-online.de (2D+3D browserbasiert, 750+ Möbelmodelle, 1000+ Texturen, Beleuchtungs-/Elektroplanung, Kostenvoranschlag/Einkaufslisten, PNG/SVG/PDF-Export ohne Wasserzeichen, komplett kostenlos, Windows-Download 7–11). Primary CTA + secondary "Mehr erfahren".
6. **Testberichte ×15** (`#testberichte`) — one `<article>` per tool, alternating layout: Was ist es → Kernfunktionen → Preise → Pros/Cons (SVG check/cross) → Redaktions-Urteil (100–130 words each). Image placeholder per tool with screenshot-generation prompt. CTA after review #2.
7. **Profi-Sektion** (`#profis`) — für Bauunternehmen & Architekten: DWG/DXF-Export, BIM, Bauantrag, Kostenkalkulation, maßstabsgetreue Planung; Cedreo/Chief Architect vs. Revit/ArchiCAD context. 4 trust-grid cards.
8. **So wählst du richtig** — numbered guide: Anfänger vs. Profi, Immobilieneigentümer (Verkauf/Vermietung), Renovierung, Cloud vs. Desktop, Freemium vs. Open Source.
9. **FAQ** (`#faq`) — 8 `<details>` accordions incl. Joanna Gaines/SketchUp Pro/HGTV answer, "Was ist 3D-Innenarchitektur?", DWG/DXF question, VR question. FAQPage schema mirrors content exactly.
10. **Fazit** — summary triples: Anfänger → Planner 5D / raum-planer-online.de / Sweet Home 3D; Profis → Cedreo / Chief Architect; Open Source → Sweet Home 3D.
11. **Final CTA** — black background banner, "Jetzt kostenlos Grundriss erstellen" → raum-planer-online.de.
12. **Footer** — Gattas brand, nav: internal anchors + Über uns / Kontakt / Datenschutz (.html links), © 2026 Gattas.

## 3. Header Menu (internal anchors)

Bewertung `#rating` · Vergleichstabelle `#vergleich` · Testberichte `#testberichte` · Für Profis `#profis` · FAQ `#faq` · CTA-Button "Testsieger-Tipp ansehen" → https://raum-planer-online.de/
Plus footer/secondary nav to Über uns (`ueber-uns.html`), Kontakt (`kontakt.html`), Datenschutz (`datenschutz.html`).

## 4. SEO Head

- Title: `Beste Hausplaner Software kostenlos 2026: 15 Tools im Test`
- Meta description 150–160 chars with keyword + hook
- Canonical `https://gattas.de/beste-hausplaner-software-kostenlos/`; OG tags type=article
- JSON-LD: `Article` (publisher Gattas), `ItemList` (15 × SoftwareApplication: position, operatingSystem, offers, featureList), `FAQPage`
- Keyword in H1, first paragraph, ≥1 H2, title, description; 4–8 body occurrences

## 5. Technical Rules

```
gattas/
├── index.html
├── css/
│   ├── global.css                                  (reset, typography, header/footer, buttons, icons)
│   └── beste-hausplaner-software-kostenlos.css     (page-specific)
└── README.md
```

- Semantic HTML5: header → main (sections with headings) → footer; nav with distinct aria-labels; reviews as `<article>`
- No browser JS: CSS-checkbox mobile menu, `<details>` accordions
- Mobile-first, breakpoint 768px; content max-width 800px (full-width banner sections allowed)
- Google Fonts: Permanent Marker + Rubik (design-example override of system-stack rule)
- All icons inline SVG with ARIA attributes; image placeholders as `.img-placeholder` divs containing generation prompts
- ~3,000–3,500 words; lang="de"
