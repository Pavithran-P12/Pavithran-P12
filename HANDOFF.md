# Handoff: portfolio and CV work (as of 28 Nov 2026)

Read this first in a new chat, then `CLAUDE.md` (the standing rules for the repo). This file is the session log: what was done, what was decided, how it was checked, what went wrong and what's still open.

## 1. Where things stand

- **Repo:** `Pavithran-P12` (also the GitHub profile README). Static HTML/CSS/JS, served by GitHub Pages at **pavithranm.in**. No build step.
- **Deploy:** Pavithran pushes from **GitHub Desktop**. Claude edits files in the connected folder but never commits or pushes.
- **State at handoff:** all changes below are in the working tree, **not yet committed**. Modified: `CLAUDE.md`, `PORTFOLIO.md`, `README.md`, `assets/Pavithran-M-CV.pdf`, `cv/index.html`, `index.html`, `projects.html`, `style.css`, plus this new `HANDOFF.md`.
- Last commits before this session's work: `f9f50cd updated cv`, `82661e4 Update to add two more website`.
- **CV source of truth:** the Claude Doc "Pavithran M — CV (Full Stack .NET Developer)" in Pavithran's Claude account. On 28 Nov it was synced to match `cv/index.html` word for word, apart from doc-style headings.

## 2. What was done in this session (28 Nov 2026)

### 2.1 Website content update after the recent projects
- Added two projects: **Thirdspace by Losh** (thirdspacebylosh.in, client) and **Urban Air Quality Assistant** (PromptWars Challenge 6). Redesigned the **p12Vizha** mockup. **Nocturne was not added** (removed earlier at Pavithran's request: "remove the nocturne things all").
- Homepage `.work-grid` order (by complexity and how much was built): 01 Thirdspace by Losh · 02 p12Vizha (own product) · 03 ThirdSpace Play · 04 Urban Air Quality · 05 Smart Kids · 06 Frame OF Love.
- `projects.html` has 7 case studies with ids `thirdspacebylosh`, `p12vizha`, `thirdspace`, `urbanair`, `smartkids`, `frameoflove`, `portfolio`. Filter count text: "07 projects / clients, products, portfolio".
- **Urban Air Quality has no link anywhere.** Its live app is on `github.io`, which would reveal the GitHub username. It shows "Live demo available on request." The mockup is a plain `div`, not a link, and its "↗" was removed.
- New mockups, all hand-built HTML/CSS and labelled "interface study":
  - `.tsl-*` Thirdspace by Losh (Riso Zine look)
  - `.pvz-*` p12Vizha (warm paper with an entry pass); the old `.viz-*` block was deleted
  - `.uaq-*` Urban Air Quality
- Existing mockups: `.tsp-*` ThirdSpace Play · `.skc-*` Smart Kids · `.fol-*` Frame OF Love · `.portfolio-visual`.
- Grid sizing: 2 columns, gap `56px 48px`, `.work-card .project-visual` min-height 530px (505px at 901–1050px), single column below 900px. Frame OF Love is trimmed inside the grid (`.fol-window{width:72%}`, `.fol-photo{aspect-ratio:5/4}`).
- Hero, capabilities, experience (with a new "Construction business · Owner, 2020–2022" row), about (MBA in progress; PromptWars #68 of 57,420), credentials ("OpenChain Professional") and the JSON-LD `knowsAbout` list (Azure, Jenkins, Rancher, CI/CD, Supabase) were all updated.
- `README.md` and `PORTFOLIO.md` were updated to match (7 projects; Urban Air without a link).

### 2.2 CV rebuilt from the main CV doc
- `cv/index.html` was rebuilt in the site's style: Manrope plus DM Mono, accent `#b74624`, **2 A4 pages**.
- Sections:
  1. Profile, written in first person
  2. Skills: Backend, Frontend, Database, DevOps & Cloud, Practices, Tools
  3. Experience: Agilysys 7 bullets, Infosys 7, Construction 2
  4. Selected projects (the 4 best)
  5. Education & recognition
- **Project rule (Pavithran):** "don't dump all the projects: best ones on the resume, the rest on the portfolio, by complexity and implementation". The CV has **Thirdspace by Losh, p12Vizha, ThirdSpace Play and Urban Air Quality**, plus the line "More client work and case studies at pavithranm.in/projects.html".
- Bold is used **only on numbers**: 40+ tickets at 95% SLA, 30%, 40%, 20%, 25 employees, #68 of 57,420.
- Print CSS: `@page{size:A4;margin:12mm 14mm 11mm}`, print `.sheet` padding 0, `.job-head,.stack{break-after:avoid}`, `ul.points li{break-inside:avoid}`, prose `max-width:142mm`.
- Type scale: 7.4pt labels and meta, 8.6pt project text, 9pt body, 10–10.5pt job titles, 32pt name.
- The CV page loads `../visit-counter.js`. When rebuilding its `<head>`, don't drop that script; it happened once.

### 2.3 UX and wording passes
- **ui-ux-pro-max** guidance was applied to the CV and the site: line length 65–75ch, line-height 1.5–1.75, a consistent type scale.
- The site got a readability pass (end of `style.css`): reading text 15px, line-height 1.7, max 66ch; capability and contact blurbs 14px; case-note labels 11px.
- The **humanize-content** pass rewrote the copy in plain, specific words: no "business-critical", "enterprise-grade", "seamless" and similar.

### 2.4 unslop pass (heydamir/unslop)
- Pavithran linked `https://github.com/heydamir/unslop.git` and asked for that tool specifically. Claude cloned it, read `SKILL.md`, `references/signs.md` and `references/tokens.md`, and ran its audit.
- **Verdict: light slop → polish mode.** Only the signs it found were fixed. Palette, fonts, layout and mockups stayed.
- Pavithran's decisions (asked through questions):
  - Apply the fixes to **both** site and CV.
  - Serif accent words in headings: **keep the serif, drop the italic** (`h2 em`, `.archive-hero h1 em`, `.personal-mark` → `font-style: normal`).
  - Hero buttons: keep **Explore my work** (primary) and **Let's connect** (secondary). **Download CV was removed from the hero**; the CV is still in the nav, the CV strip and the contact sections. Its `.cv-link` CSS was deleted.
- Other fixes:
  - No uppercase tracked labels. `.eyebrow`, `.credentials-grid h3`, `.case-notes dt` and the CV's `.eyebrow`, `.label` and `dl.skills dt` are now sentence case with `letter-spacing:.01em`.
  - "Full-Stack" became "Full-stack".
  - Spacing nudged onto the 4px grid.
- **Deliberately left:**
  - Full stops in two-sentence headlines ("Less talk. More building."). Unslop would drop them; Pavithran was offered the change and hasn't asked for it.
  - Small negative tracking on brand logos inside client mockups (`.fol-brand`, `.tsp-brand`, `.skc-brand`, `.tsl-logo`): they imitate the clients' own brands.

### 2.5 Main CV doc synced
- The Claude Doc was edited directly (not as suggestions) to the new wording:
  - Header role line: "Full Stack .NET Developer · C# · ASP.NET Core · Angular · SQL Server".
  - Contacts: **GitHub link removed**, WhatsApp added.
  - Profile in first person. Skills as on the site, with PostgreSQL added.
  - Experience bullets as on the site, with the stack on each date line and the award bullets removed from the job lists (they're in Awards).
  - "Selected projects" holds the 4 projects plus the projects-page line. Frame OF Love and Portfolio were taken out of the CV.
  - The MBA reads "(in progress)".

## 3. Standing decisions (all still in force)

| Topic | Decision |
| --- | --- |
| GitHub exposure | No GitHub profile, repo or source links, and no `pavithran-p12.github.io` links on the site or CV. Repos are public, including client code. |
| Homepage layout | Projects in a **2-column grid with aligned rows**. Diagonal or staggered layouts and the faint frame were tried and **rejected**. |
| Mockups | Each one opens the live site in a new tab, except Urban Air, which has no link. Made-up sample data only; never client photos or real names. |
| Tone | Professional, not "vibe-coded". Positioned as a **.NET + Angular full-stack developer**. Show production-grade Azure, Jenkins and Rancher pipeline work at Agilysys, plus GitHub. |
| Naming | Say "Agilysys Spa", not "Angular booking SPA". Releases are **monthly**. |
| Construction business | One short row and 2 CV bullets only. Pavithran doesn't want the full story on the CV. |
| Contact | WhatsApp +91 97896 12615 (`https://wa.me/919789612615`); support link `https://razorpay.me/@pavithranm`; nav "Donate" with a hand-holding-heart icon. |
| Nocturne | Removed from the site; don't bring it back. |
| Visit counter | Supabase, publishable key only. **Never** the `service_role` or secret key. |
| CV length | 2 A4 pages, 4 projects, real text (readable by applicant-tracking systems). |

## 4. How the work was done and checked

- **Editing:** edit through the device shell in the connected folder with Python, or edit a copy in the cloud workspace and write files back. **Use a new, unique filename every time** a file is staged for write-back (for example `cv-2026-11-28c.pdf`). Reusing a name once wrote an **old cached file** back: an old CV page with GitHub and InOfficeIQ links. Confirm with `md5sum` on both sides after writing.
- **Local test server:** `python3 -m http.server 8082` on a copy of the site. A Playwright check script loads `index.html` at 1440/1050/375px and `projects.html` at 1440/375px, in light and dark. It reports horizontal overflow, console errors and mockup heights.
- **Expected noise:** one console error per page from the visit counter failing to reach Supabase from a test box (proxy, `ERR_TUNNEL`). It's harmless and fine on the live site.
- **CV PDF:** Playwright `page.pdf({format:'A4', printBackground:true, preferCSSPageSize:true})` from `cv/index.html`, saved over `assets/Pavithran-M-CV.pdf`. Check the page count is 2. Chrome → Print → Save as PDF (A4, margins None, background graphics on) gives the same result by hand.
- **Results on 28 Nov:**
  - 0 overflow at every width.
  - Equal mockup heights in the grid (530px desktop, 505px tablet).
  - CV is 2 pages.
  - Device files matched by md5: `index.html` 5a4f378d…, `style.css` e0028a22…, `cv/index.html` 675cf810…, CV PDF 5efde441….

## 5. Troubleshooting log

| Problem | Fix |
| --- | --- |
| Python f-string with a backslash raised a SyntaxError | Moved the string into a variable and used %-formatting |
| Write-back reused a cached older file | Unique filenames each time, then an md5 check |
| CV page lost `visit-counter.js` after a head rebuild | Re-added before `</head>` |
| A regex removal deleted the Frame OF Love case study (earlier session) | Restored from a saved copy; prefer exact string replacements that assert a count |
| A 820px media query hit print output | Changed it to `@media screen and (…)` |
| "CV online" link pointed at a folder | Use `cv/index.html` (folder links list files when opened locally) |
| Link checker failed on own-domain URLs right after a push | lychee excludes `pavithranm.in`; it only checks `*.html`, so `.md` files don't affect CI |
| Filter-count text overflowed on mobile | Shortened it |

## 6. Related context (other repos, same folder set)

These are connected alongside this repo:

- **Thirdspacebylosh** (client site, has its own `CLAUDE.md`)
- **EventPlatform** (p12Vizha, has an `AGENTS.md`)
- **Urban-Air-Quality-Assistant** (PromptWars, final score 97.29, rank #68)
- **SmartKids_SDC** (client site)

The Thirdspace site is the template for future event-organizer clients.

## 7. Open items and possible next steps

- [ ] Commit and push all working-tree changes from GitHub Desktop, then check pavithranm.in and the **Site checks** workflow.
- [ ] Optional: remove the full stops from the two-sentence headlines (unslop's rule), if Pavithran wants it.
- [ ] Optional: bump `<lastmod>` in `sitemap.xml` for `index.html`, `projects.html` and `cv/` after pushing.
- [ ] Making the repo private was discussed earlier. It isn't done, and it would affect the GitHub profile README and Pages on a free plan.

## 8. Starting the next chat

Say something like: "Pull `HANDOFF.md` and `CLAUDE.md` from the Pavithran-P12 repo and continue." The assistant should read both before changing anything, and treat section 3 as fixed unless Pavithran changes it.
