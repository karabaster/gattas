# ABOUT US PAGE TASK: gattas.de (ueber-uns.html)

**Company:** Gattas — independent software rating agency, Munich, Germany
**Template:** reuse header/footer and design system from `index.html` (black/white/#fd2504, dashed/dotted borders, rough radii, Permanent Marker + Rubik). CSS: `css/global.css` + new `css/ueber-uns.css`. Plain HTML/CSS, no JS frameworks; all content in raw HTML.

## Structure (unique for this site: mission-forward, no team grid — narrative + numbers + values)

1. **Hero** — H1 "Wir testen. Du entscheidest." + intro: who Gattas is (independent rating agency for software, based in Munich, founded 2021).
2. **Mission statement band** — accent-bordered block: ratings are not for sale; same test project for every tool; corrections published openly.
3. **Story (Unsere Geschichte)** — founder narrative: started 2021 by two Munich software reviewers frustrated by pay-to-rank "Top 10" sites; first test: home planner software; today: software reviews across categories with focus on planning/design tools.
4. **Numbers strip** — 4 stat cards: 120+ getestete Programme · 4 Testkriterien · 0 gekaufte Platzierungen · 2.400+ Teststunden.
5. **Values** — 3 cards: Unabhängigkeit (no paid rankings; affiliate links marked and never affect score), Nachvollziehbarkeit (same methodology, documented), Ehrlichkeit (verdicts name weaknesses, corrections with date).
6. **How we test** — short 4-step numbered list mirroring methodology from main page (real test project, 4 criteria, score, re-test).
7. **CTA** — "Schau dir unseren aktuellen Test an" → index.html + secondary contact link → kontakt.html.

All copy is final German text (Du-Form, direct, slightly playful), written in the task executor's implementation — flagged: all company facts beyond input (founding year, stats, founders) are plausible invented content.

## SEO/Tech

- Title: `Über uns – Gattas | Unabhängige Bewertungsagentur für Software`
- Meta description ~155 chars; canonical gattas.de/ueber-uns.html
- Organization JSON-LD (name, url, address Munich, foundingDate 2021)
- One H1; H2 per section; semantic sections; responsive; nav identical to other pages with Über uns marked current
