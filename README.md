# Li Yixian — Personal Homepage

Static personal homepage for GitHub Pages. No build step or external dependency is required.

## Site structure

- `index.html` — About Me and links to the main sections.
- `research.html` — Research interests and selected coursework, including the NFIP course paper.
- `notes.html` — Lecture notes and downloadable PDFs.
- `activity.html` — Student organisations and campus service.
- `reading.html` — Reading interests and writing practice; intentionally last in the navigation.
- `style.css` — Shared typography, layout, navigation, responsive rules, and focus states.
- `avatar.svg` — Square personal mark: a muted olive-tree detail from James Tissot's *The Blind in the Ditch*, also used as the favicon. It is an artwork detail, not a representation of Li Yixian's physical appearance.
- `assets/` — User-supplied artwork used by the live site. The masthead uses the panoramic landscape `99AC843359C124AD39.jpg`; About uses *The Blind in the Ditch* and Research uses `加达拉群鬼.jpg`.

All navigation uses ordinary HTML links so that it works on GitHub Pages without routing configuration or JavaScript.

## Content preferences

- Keep About Me bilingual, with Chinese first and English after it.
- Use English as the primary language outside About Me. The lecture-note descriptions retain Chinese followed by an English explanation.
- Affiliation: School of Business, Nanjing University (南京大学商学院), Financial Engineering.
- Contact: `LiYixian2027@outlook.com`.
- Research priorities: extreme value theory and statistical modelling; philosophy of mathematics and mathematical logic. Quantitative finance connects the methods with financial applications.
- Distinguish course papers from formal research publications. The NFIP paper is completed coursework, not a journal publication.
- Keep reading and personal interests separate from research and place them after academic content.
- Do not invent papers, awards, positions, research outcomes, or links. Add only verified work and real files.

## Design preferences

- Understated academic and editorial presentation rather than a dashboard, card grid, or promotional landing page.
- Off-white background, light panoramic-art masthead with a white readability gradient and black header text, restrained gold section headings, and Nanjing University purple for links.
- No cards, floating effects, or generic placeholders. Gradients are reserved for softening artwork and blending the masthead into the page.
- Christian and Western esoteric art may appear only as restrained decorative context, never as the dominant content. Keep the two current images low-contrast, partially faded, behind page headings, and outside the reading measure. Do not add artwork to every page.
- Body text should remain comfortable to read: 18 px on desktop and 17 px on mobile, with generous line height and bounded line lengths.
- Preserve keyboard focus states, working navigation, mobile layouts, and reduced-motion support.
- Update every page when changing shared navigation, contact details, affiliation, or footer text.

## Current progress

- Migrated the original single-page homepage to five linked HTML pages.
- Increased body, section, metadata, and mobile typography sizes for readability.
- Added the completed NFIP POT–GPD course paper to the Research page, with the PDF and its `gpd_output.zip` data, figures, and audit-output supplement.
- Added user-supplied artwork to the shared masthead and the About and Research headings; the other page bodies remain text-only.
- Moved Reading & Writing to a separate page at the end of the navigation.
- Retained both versions of the machine-learning lecture notes with bilingual descriptions.
- Verified the shared desktop and mobile layout before the multi-page release.

## Maintenance checklist

1. Check all navigation links on every page after adding or renaming a page.
2. Test at desktop and 375 px mobile widths; there should be no horizontal overflow.
3. Confirm that newly added PDFs open and that displayed titles match the documents.
4. Keep the distinction between research interests, coursework, and publications explicit.
5. Update this README when the site structure or content policy changes.
