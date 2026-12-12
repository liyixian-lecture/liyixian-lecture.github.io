# Li Yixian — Personal Homepage

Static personal homepage for GitHub Pages. No build step or external dependency is required.

## Site structure

- `index.html` — About Me and links to the main sections.
- `research.html` — Research interests and selected coursework, including the NFIP course paper.
- `notes.html` — Lecture notes and downloadable PDFs.
- `activity.html` — Student organisations and campus service.
- `reading.html` — Reading interests and writing practice; intentionally last in the navigation.
- `style.css` — Shared typography, layout, navigation, responsive rules, and focus states.
- `avatar.svg` — Personal mark: a muted olive-tree detail from James Tissot's *The Blind in the Ditch*, also used as the favicon. It is an artwork detail, not a representation of Li Yixian's physical appearance.
- `assets/` — Optimised decorative artwork backgrounds. The About page uses *The Blind in the Ditch*; Research uses the Gadarene demoniacs engraving.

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
- Off-white background, muted olive masthead, restrained gold section headings, and Nanjing University purple for links.
- No decorative colour gradients, cards, floating effects, or generic placeholders.
- Christian and Western esoteric art may appear only as restrained decorative context, never as the dominant content. Keep the two current images low-contrast, partially faded, behind page headings, and outside the reading measure. Do not add artwork to every page.
- The avatar should remain an indirect artwork detail rather than a stock portrait, saint, Christ figure, or fabricated likeness of the site owner.
- Body text should remain comfortable to read: 18 px on desktop and 17 px on mobile, with generous line height and bounded line lengths.
- Preserve keyboard focus states, working navigation, mobile layouts, and reduced-motion support.
- Update every page when changing shared navigation, contact details, affiliation, or footer text.

## Current progress

- Migrated the original single-page homepage to five linked HTML pages.
- Increased body, section, metadata, and mobile typography sizes for readability.
- Added the completed NFIP POT–GPD course paper to the Research page.
- Moved Reading & Writing to a separate page at the end of the navigation.
- Retained both versions of the machine-learning lecture notes with bilingual descriptions.
- Added two user-supplied artworks as subtle, responsive heading backgrounds on About and Research; the other pages remain text-only.
- Replaced the Ly monogram with a self-contained olive-tree artwork avatar across all pages and the favicon.
- Verified the shared desktop and mobile layout before the multi-page release.

## Maintenance checklist

1. Check all navigation links on every page after adding or renaming a page.
2. Test at desktop and 375 px mobile widths; there should be no horizontal overflow.
3. Confirm that newly added PDFs open and that displayed titles match the documents.
4. Keep the distinction between research interests, coursework, and publications explicit.
5. Update this README when the site structure or content policy changes.
