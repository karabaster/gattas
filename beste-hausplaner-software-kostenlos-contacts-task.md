# CONTACTS PAGE TASK: gattas.de (kontakt.html)

**Company:** Gattas — independent software rating agency, Munich, Germany
**Template:** match `index.html` (header, footer, nav, dieraumpiraten-derived design: black/white/#fd2504, dashed/dotted borders, rough border-radii, Permanent Marker + Rubik). CSS: `css/global.css` + new `css/kontakt.css` (page-scoped only).

## Invented company data (plausible for domain/city)

- Address: Gattas UG (haftungsbeschränkt), Lindwurmstraße 88, 80337 München, Deutschland
- Phone: +49 89 2154 7730 (editorial) · +49 89 2154 7731 (partnerships)
- Emails: redaktion@gattas.de · info@gattas.de · presse@gattas.de
- Hours: Mo–Do 9:00–17:30, Fr 9:00–15:00; weekends closed

## Element combination chosen for this site (unique mix, 6 of pool)

1. Hero with heading + short intro (marker-style, rotated accent)
2. Two-column layout: contact form left, info panel right (reversed on mobile to info first)
3. Department cards ×3 (Redaktion / Hersteller & Partner / Presse) with SVG icons, dashed cards
4. Physical address block with map-pin SVG icon + business-hours table (dotted border)
5. Embedded Google Maps iframe pinned to Lindwurmstraße 88, München
6. "Bevor du schreibst" mini-accordion (2 `<details>`: review requests by vendors; correction requests)

Layout pattern: two-column with sticky-feel info panel; full-width map below; accordion last.

## Form

`<form action="#" method="POST">`: Name (required), E-Mail (required, type=email), Thema (select: Allgemein / Test-Vorschlag / Korrektur / Presse), Nachricht (textarea, required), GDPR consent checkbox (required) linking to datenschutz.html. Proper `<label>`s, aria, validation attributes. Submit button = .btn .btn-primary.

## Tone

Du-Form, friendly-direct (matches rating page); no hype. German.

## SEO/Tech

- Title: `Kontakt – Gattas | Unabhängige Software-Tests aus München`
- Meta description with Gattas + München + contact intent
- Breadcrumb-free; H1 "Sag uns Bescheid"; semantic sections; nav identical to index.html with Kontakt highlighted; footer identical
- Update ALL existing pages' navigation to include Kontakt → kontakt.html (footer nav already links there from index.html)
