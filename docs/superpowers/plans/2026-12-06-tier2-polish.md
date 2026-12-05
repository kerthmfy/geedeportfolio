# Tier 2 Polish Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal:** Add Tier 2 polish only — favicon/meta/social tags, CV skill grouping + print CSS, roadmap timeline markers, small hover motion — with no homepage card descriptions.

**Architecture:** Plain static HTML/CSS. One new `favicon.svg`; head tags added to the five existing HTML files; enhancements concentrated in the existing single `style.css`; two small markup changes (`cv.html` skills, `roadmap.html` marker).

**Tech Stack:** HTML5, CSS3 (existing `style.css`), inline SVG favicon. No JS, no dependencies.

**Spec:** `docs/superpowers/specs/2026-12-06-tier2-polish-design.md`

## Global Constraints

- No one-line descriptions on the homepage `.port` cards (deliberate removal by owner).
- Static HTML/CSS only; no new dependencies, frameworks, or build step.
- Keep existing fonts (Big Shoulders Display, Hanken Grotesk), colours, 5 pages, and nav labels.
- All new motion disabled under `@media (prefers-reduced-motion:reduce)`.
- All 14 existing CV skill tags retained after regrouping.
- Existing `:focus-visible` outline remains.

## Review Focus

- Reduced-motion users: card lift and nav transition must not animate.
- Printing the CV/letter: nav, colour bar, action links and footer hidden; paper/CV content not cropped.
- Narrow mobile widths: roadmap markers and skill-group headings must not overflow or cause horizontal scroll.
- Homepage ports: titles only — a checker must confirm no `<p>` descriptions were re-added inside `.port`.
- Social preview: `og:image` resolves to the existing repo-root `photo.jpg`; each page has its own description.

---

### Task 1: Favicon + meta/social tags on all 5 pages

**Files:**
- Create: `favicon.svg`
- Modify: `index.html`, `letter.html`, `cv.html`, `video.html`, `roadmap.html` (head only)

**Interfaces:**
- Produces: `favicon.svg` referenced by every page via `<link rel="icon" href="favicon.svg" type="image/svg+xml">`; per-page `description`, `og:title`, `og:description`, `og:type=website`, `og:image=photo.jpg`, `twitter:card=summary_large_image`.

- [x] **Step 1: Verify current absence** — `grep -c 'rel="icon"' *.html` shows 0 per file (no existing favicon to clobber).
- [x] **Step 2: Create `favicon.svg`** — 64×64, ink `#2b2140` rounded rect, bold mustard `#e0a526` "K" centred.
- [x] **Step 3: Add head tags to each page** — favicon link plus its own description/og tags; descriptions derived from each page's existing lede (index: portfolio summary; letter: unsolicited Apple letter; cv: escalation resolution + support tools; video: short self-introduction; roadmap: next several years). Review Focus check: `og:image` is `photo.jpg` on all 5.
- [x] **Step 4: Verify** — `grep -c 'og:image' *.html` = 1 per file; `grep -c 'name="description"' *.html` = 1 per file.

### Task 2: `style.css` — motion, roadmap markers, skill groups, print

**Files:**
- Modify: `style.css`

**Interfaces:**
- Produces: `.port` hover/focus lift transition; `.top a` underline transition; `.road li::before` timeline dot + `.here` marker pill styles; `.skillgroup` heading styles; `@media print` rules. Consumes class names used in Task 3 markup.

- [x] **Step 1: Motion** — add `transition:transform .25s` to `.port`; `.port:hover/.port:focus-visible { transform:translateY(-4px) }` (plug lift from existing lines stays). Add `transition:border-color .2s` to `.top a`. Extend the existing `prefers-reduced-motion` block to set `transition:none` for both. Review Focus check: reduced-motion block covers `.plug`, `.port`, `.top a`.
- [x] **Step 2: Roadmap** — `.road li{position:relative}`; dot via `::before` (filled moss circle with wall-colour ring) sitting on the existing left border; `.road .here` pill (moss background, white text, small, uppercase) styled inline with step 1 in Task 3.
- [x] **Step 3: Skill groups** — `.skillgroup{font-family display; small heading style}` spacing above each `.tags` list.
- [x] **Step 4: Print** — `@media print`: hide `.top`, `footer`, `.acts`, and `body::before`; set `.paper{box-shadow:none}`; avoid breaking inside `.job`/`li` where sensible. Review Focus check: print block contains `.top` and `footer`.
- [x] **Step 5: Verify** — `grep -n 'prefers-reduced-motion\|@media print' style.css` shows both blocks.

### Task 3: Markup — CV skill groups + roadmap "you are here"

**Files:**
- Modify: `cv.html` (Skills section), `roadmap.html` (step 1)

**Interfaces:**
- Consumes: `.skillgroup` / `.here` styles from Task 2.
- Produces: two grouped `.tags` lists in CV; `<span class="here">Now — you are here</span>` in roadmap step 1.

- [x] **Step 1: Regroup skills in `cv.html`** — replace the single 14-tag list with: heading "Support tools" + tags (Salesforce, Genesys Cloud, Microsoft 365, Technical documentation, Written and verbal communication); heading "Technical" + tags (Python, Bash, Objective-C, Linux (Ubuntu), Docker, Caddy, Tailscale, Networking, Troubleshooting). No tag text changed or dropped.
- [x] **Step 2: Roadmap marker** — add the `.here` pill next to step 1's "Now to 2027" line.
- [x] **Step 3: Verify no descriptions re-added** — `grep -A2 'class="port"' index.html` shows only `.hole`, `.plug`, `h3` (no `<p>`). Review Focus check for homepage.
- [x] **Step 4: Verify skill count** — CV Skills section still contains all 14 original tag strings.

### Task 4: Verification + visual preview

**Files:** none (read-only checks)

- [x] **Step 1: Static checks** — all Task 1–3 greps pass; HTML files still reference `style.css`; no new external dependencies added.
- [x] **Step 2: Preview** — open `index.html`, `cv.html`, and `roadmap.html` in the browser/in-app preview and screenshot; confirm: favicon/meta don't affect layout, ports lift on hover, roadmap dot + pill visible, CV skill groups readable, nothing overflows at narrow width.
- [x] **Step 3: Report** — list changed files and checks run; note anything unverified (e.g. print output checked via CSS rules, not a physical print).
