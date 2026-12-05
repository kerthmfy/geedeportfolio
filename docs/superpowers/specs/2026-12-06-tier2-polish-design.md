# Tier 2 Polish — Design

**Date:** 2026-12-06
**Status:** Approved by site owner ("build that") after presentation in chat.

## Intent and why

Polish the existing 5-page static portfolio (`index`, `letter`, `cv`, `video`, `roadmap`) without changing its identity. The site already has a distinctive look — Big Shoulders Display + Hanken Grotesk, lavender wall, one accent colour per page (mustard/blue/rose/moss), and the homepage plug/rack motif. The owner asked for Tier 2 polish items only.

## Goals

1. Add a favicon and per-page description/social-preview tags on all 5 pages.
2. CV: group existing skill tags into "Support tools" and "Technical"; add print styling.
3. Roadmap: clearer timeline markers, with a "Now — you are here" marker on step 1.
4. Small motion: slight lift on homepage cards on hover/focus, smoother nav underline — disabled under `prefers-reduced-motion`.

## Non-goals / out of scope

- **No one-line descriptions on the homepage cards.** The owner deliberately removed them ("i dont like one description thats why i removed it"). Do not re-add card descriptions.
- No hero copy rewrite, no buttons/CTA row, no next-page footer links, no video-page bullets, no letter-page mobile rework (other Tier 1 items).
- No redesign: keep fonts, colours, page set, nav labels, plug/rack concept.

## Anti-goals

- Don't make it generic/corporate; don't add a framework, build step, or JS dependency.

## Constraints

- Plain static HTML/CSS only, no new dependencies.
- `photo.jpg` (repo root) is the social preview image.
- Every existing CV skill must survive regrouping.
- All new motion must respect `prefers-reduced-motion`.
- Existing `:focus-visible` outline must remain visible/usable.

## Approaches considered

- **A. Light polish (chosen, Tier 2 only):** keep identity, add favicon/meta, CV grouping + print, roadmap markers, small motion. High impact, low risk.
- **B. Tone-down corporate:** remove plug gimmick, cleaner cards. Safer for strict audiences but loses what makes the site memorable. Rejected by owner choosing Tier 2.
- **C. Full redesign:** scroll animation/interactive pieces. More impressive, much more work, easier to break on GitHub Pages. Rejected for now.

## Details decided in conversation

- Favicon: simple bold "K" SVG (`favicon.svg`), ink background with mustard letter, matching existing palette.
- Meta copy per page is derived from each page's existing lede/title (no new claims).
- Skills groups:
  - Support tools: Salesforce, Genesys Cloud, Microsoft 365, Technical documentation, Written and verbal communication
  - Technical: Python, Bash, Objective-C, Linux (Ubuntu), Docker, Caddy, Tailscale, Networking, Troubleshooting
- Roadmap step 1 (Now to 2027) carries the "you are here" marker.
- Print: hide top nav, colour bar, action links and footer; keep content readable on paper.

## Left to the builder

- Exact CSS values for lift/transition timing, timeline dot styling, and print sizes — within the constraints above.
- Verification method (grep checks + visual preview per page).
