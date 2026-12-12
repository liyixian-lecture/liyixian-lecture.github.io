# Li Yixian — Personal Homepage

Static personal homepage for GitHub Pages. No build step is required. The shared masthead loads the Overpass webfont used by the reference academic homepage, with local sans-serif fallbacks.

## Site structure

- `index.html` — About Me and links to the main sections.
- `research.html` — Research interests and selected coursework, including the NFIP course paper.
- `notes.html` — Lecture notes and downloadable PDFs.
- `activity.html` — Student organisations and campus service.
- `reading.html` — Reading interests and writing practice; intentionally last in the navigation.
- `style.css` — Shared typography, layout, navigation, responsive rules, and focus states.
- `assets/167427997017525c713313c32c06627162dd082989b66eda3.jpg` — User-selected square artwork showing snowy mountains, travellers, and planets under a starry sky; used directly as the shared avatar and favicon. It is an artistic personal mark, not a physical portrait.
- `assets/` — User-supplied artwork. The shared masthead is an equal-width montage of `99CAC03359C124AC02.jpg`, *The Blind in the Ditch*, `99AC843359C124AD39.jpg`, and `99EE743359C124AB1C.jpg`, darkened with an olive-grey overlay. Four panels appear in one row on desktop and in a two-by-two grid on mobile.

All navigation uses ordinary HTML links so that it works on GitHub Pages without routing configuration or JavaScript.

## Content preferences

- Keep About Me bilingual, with Chinese first and English after it.
- Use English as the primary language outside About Me. Lecture-note descriptions are English only, without repeated Chinese summaries. Present all listed notes, textbooks, and primers as Li Yixian's own learning, research, and writing work, in calm and restrained language.
- Affiliation: School of Business, Nanjing University (南京大学商学院), Financial Engineering.
- Contact: `LiYixian2027@outlook.com`.
- Research priorities: extreme value theory and statistical modelling; philosophy of mathematics and mathematical logic. Quantitative finance connects the methods with financial applications.
- Distinguish course papers from formal research publications. The NFIP paper is completed coursework, not a journal publication.
- Keep reading and personal interests separate from research and place them after academic content.
- Do not invent papers, awards, positions, research outcomes, or links. Add only verified work and real files.

## Design preferences

- Understated academic and editorial presentation rather than a dashboard, card grid, or promotional landing page.
- Off-white body background. The darker olive-grey artwork masthead follows the reference academic layout: 64 px square avatar, 18 px bold Overpass name with the Chinese name inline and no divider, and a 16 px regular tagline below. Header text is off-white for contrast against the montage.
- No cards, floating effects, generic placeholders, or decorative images behind page-body headings.
- Christian and Western esoteric art may appear only as restrained decorative context, never as the dominant content. Keep artwork confined to the single shared masthead; page-body headings remain plain.
- Body text should remain comfortable to read: 18 px on desktop and 17 px on mobile, with generous line height and bounded line lengths.
- Preserve keyboard focus states, working navigation, mobile layouts, and reduced-motion support.
- Update every page when changing shared navigation, contact details, affiliation, or footer text.

## Current progress

- Migrated the original single-page homepage to five linked HTML pages.
- Increased body, section, metadata, and mobile typography sizes for readability.
- Added the completed NFIP POT–GPD course paper to the Research page, with the PDF and its `gpd_output.zip` data, figures, and audit-output supplement.
- Added the set-theory textbook and logic-summer-school primer to Lecture Notes with English-first titles and descriptions.
- Refined the shared masthead to match the reference academic typography and removed all page-heading artwork; only the darkened masthead image remains.
- Moved Reading & Writing to a separate page at the end of the navigation.
- Retained both versions of the machine-learning lecture notes with English-only descriptions.
- Verified the shared desktop and mobile layout before the multi-page release.

## Maintenance checklist

1. Check all navigation links on every page after adding or renaming a page.
2. Test at desktop and 375 px mobile widths; there should be no horizontal overflow.
3. Confirm that newly added PDFs open and that displayed titles match the documents.
4. Keep the distinction between research interests, coursework, and publications explicit.
5. Update this README when the site structure or content policy changes.
