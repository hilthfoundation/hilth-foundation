# Hilth Foundation

An editorial education nonprofit website with documentary photography, bold display type, generous paper-colored surfaces, and clear, practical actions.

## Live reference review

The five reference homepages informed the design. Temporary comparison screenshots have been removed from the repository.

- City Year — https://www.cityyear.org/: photographic scale, tinted image fields, student-centered language.
- The Humane League — https://thehumaneleague.org/: emphatic headline hierarchy, highlighted phrases, angular section edge.
- Girls Who Code — https://girlswhocode.com/: expressive graphic marks, color blocking, distinct programme routes.
- charity: water — https://www.charitywater.org/: authentic human photography and a clear primary action.
- GiveDirectly — https://www.givedirectly.org/: concise conversion copy and factual proof near the hero.

The implementation is original HTML/CSS. Reference photographs, logos, proprietary fonts and source code are not included in the website.

## Tokens

- Logo purple: `#5143DE` (dominant flat color in logo.jpeg).
- Logo green: `#06D7A0` (dominant accent in favicon.jpeg).
- Deep purple: `#4032BC` (interactive hover).
- White: `#FFFFFF`
- Alternate surface: `#F5F4FA`
- Text: `#211C39`; body: `#49435B`
- Rules: `#DEDBE9`
- Type uses Bricolage Grotesque for display headings and the text next to the logo, and DM Sans for body copy, navigation and forms. Both typefaces are hosted locally. Headings use sentence case. The original logo artwork is unchanged.
- Corners: 0–4px. No decorative glows or floating card shadows.

## Rules

No emojis or Unicode glyphs used as icons anywhere on the website, including navigation, buttons, notifications and staff-supplied content. Use the existing Lucide SVG icons or `assets/icons/hilth-symbols.svg` instead. Decorative icons must have `aria-hidden="true"`; icon-only controls must have an accessible name.

Use the existing Hilth logo and real Foundation photos. Feature one school programme beside a linked catalogue of the other three. Programme symbols use the local SVG sprite in `assets/icons/hilth-symbols.svg`; interface and social icons retain the existing library. Arrows signal navigable actions and are hidden from assistive technology.

Mobile uses a distinct photo-first hero composition. The header keeps donation and menu actions visible. At 900px and below, navigation becomes a keyboard-accessible menu with scroll locking, Escape support and focus containment. At 600px and below, programme layouts become one column.

Do not add unverified quotes, statistics, events or launch claims. Retain proposed-programme labels and existing content-feed behavior. Changes to colors or type go in `css/agency.css`, loaded after the legacy functional stylesheet on every page.

The shared footer closes with a large newsletter invitation, then a three-column brand, navigation and contact directory. Mobile stacks the newsletter and brand above two compact link columns. Main color fields use the sampled logo purple and green; neutrals support readable text.

Programmes uses a documentary photo field, purple wash, green headline marker and angular white lower edge. Leadership uses a solid purple split masthead above an untinted framed documentary group photo overlapping the purple-to-white seam. Work and Events use a neutral surface and an untinted photograph beside centered copy on desktop, with the photograph above the copy on phones.

The homepage links to a sourced visit story on Work. The story is visible independently of the outreach feed. Keep the date and any outcome tied to a primary source, and describe illustrative photographs as general outreach unless their connection to the visit is confirmed. Events places its newsletter signup beside the calendar.

Use a consistent mobile headline scale across campaign, programme-detail and contact introductions. Contact and volunteer introductions use the same green headline marker as campaign pages. Form labels align with the left edge of their fields. Green callouts use dark text. Event history uses a native single-choice radio group, and its empty state links to event announcements while the school invitation stays in the separate callout. Get involved is available from the shared navigation.

Leadership portraits use a consistent monochrome treatment and uniform 4:5 portrait frames filled edge-to-edge (`object-fit: cover`, focused at upper-center).

Programme information architecture: programs.html is a short directory retaining #hsip, #insights, #90days and #mentorship. Four root-level detail pages hold the full descriptions and existing form. about.html contains the belief statement, four-step learning path and regional context. Chris is featured separately on the home page. All five leadership profiles, including Stephen Abuakwah, share one consistent card layout in a 3+2 desktop grid (2-column on tablet, stacked vertically on phones) with uniform 4:5 monochrome portrait frames and flat neutral surfaces. Cards use equal heights at each screen size.

Readable type floor: no text below 12px, except the compact header donate button on narrow phones. Body copy on green uses the dark text color. Focus outlines switch to white on purple fields and dark on green.
