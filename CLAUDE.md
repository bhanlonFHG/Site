# FHG Builders Website — Project Brief

> The source of truth for every Claude session on the FHG website. It lives at the root of the repo, and the copy in the Claude Project should match it.
> Last updated: 2026-12-17

---

## Rules for every session

1. **Work from the latest `dev` branch, every time.** Never edit from memory, old uploads, or files pasted into an earlier chat.
   - If the Site folder is connected, confirm it's on `dev` and has just been pulled in GitHub Desktop.
   - Otherwise, read straight from GitHub. The repo is public, so no token is needed:
     - `git clone --branch dev --depth 1 https://github.com/bhanlonFHG/Site`
     - or single files: `https://raw.githubusercontent.com/bhanlonFHG/Site/dev/<path>`
2. **Run `/check` before editing.** If anything fails, stop and resolve it first.
3. **All changes go to `dev`. Never edit `main` directly.** Brent reviews and merges `dev` into `main`, which is what goes live.
4. **No tokens, passwords or API keys** in the repo, a chat, or the Project files. The repo is public.
5. **Edit whole files cleanly.** Edit the connected folder in place, or deliver complete files, never partial snippets. Use Python read/replace/write scripts for multi-line HTML/CSS edits rather than find-and-replace.
6. **Avoid duplicate scripts.** Before reinserting a script block, strip every existing copy of it. Use distinct JS variable names (e.g. `heroSlides`, not `slides`).
7. **Keep nav and footer identical across pages.** If one changes, update every page and this file.
8. **No placeholder or stock images.** If a section needs photos that don't exist, flag it and pause.
9. **Mobile first.** Every component must be responsive. Check at 375px, 768px and 1280px.
10. **End of session:** update the Open Items and Session Log below.

---

## Who's who

| Name | Role |
|------|------|
| Brent Hanlon | Owner. Reviews and merges `dev` into `main` |
| Amanda Groves | Website development on `dev` |
| Jesse Steinert | On the About team section. His email and phone number are not on the site |

---

## Repo, branches and deployment

| Item | Value |
|------|-------|
| Repo | `github.com/bhanlonFHG/Site` (public) |
| Working branch | `dev` |
| Live branch | `main`. Netlify publishes it to **fhgbuilders.com** |
| Dev preview | `dev--fhgbuilderssite.netlify.app` (needs branch deploys turned on for `dev` in Netlify) |
| Netlify subdomain | `fhgbuilderssite.netlify.app` |
| Version control | GitHub Desktop, no terminal |
| DNS | Bluehost nameservers (moved Dec 2026). Email runs on Microsoft 365. **Don't touch DNS.** |

### Workflow
1. In GitHub Desktop, switch to `dev`, then **Fetch origin** and **Pull origin**.
2. Edit with Claude.
3. **Commit to dev**, then **Push origin**.
4. Review the changes on the dev preview.
5. Open a pull request from `dev` into `main`. Brent merges it, and Netlify publishes within about a minute.
6. Rollback: in Netlify, go to Deploys, click the last good deploy and choose **Publish deploy**.

If two people are working, pull before starting and don't edit the same page at the same time.

---

## Tech stack

- Plain HTML / CSS / vanilla JS. No framework, no build step, no package.json.
- What's committed is what goes live.

---

## File structure

```
Site/
├── CLAUDE.md                 ← this file
├── README.md
├── .gitignore                ← excludes .DS_Store
├── favicon.ico               ← 16/32/48px, black mountain mark
├── favicon.svg               ← mountain mark; switches to light in dark mode
├── apple-touch-icon.png      ← 180px, black mark on #F1F1F0
├── index.html                ← Home
├── residential.html
├── commercial.html
├── development.html
├── portfolio.html
├── about.html
├── css/
│   ├── main.css              ← global styles, brand tokens, shared components
│   ├── portfolio.css
│   ├── development.css
│   └── about.css
├── js/
│   ├── main.js               ← nav, hero slider, scroll animations, inquiry form
│   ├── portfolio.js          ← portfolio filters, project modal, project data
│   └── gallery-manifest.json ← residential gallery image lists
└── images/
    ├── hero/                 ← hero slider images
    ├── team/                 ← jesse.jpg, brent.jpg, dan.jpg, kirk.jpg (About headshots, 600×720)
    ├── residential/          ← cover-*.jpg + gallery-*/ (11 projects)
    └── Commercial/           ← cover-*.jpg + gallery-cherryvalley/, gallery-clarkson/
```

---

## Pages

| Page | Sections | Extra CSS/JS |
|------|----------|--------------|
| `index.html` | Hero slider → Brand statement + stats → Services (residential + commercial) → Featured portfolio → Inquiry (contact form) → Footer | — |
| `residential.html` | Hero → Brand statement → Services → Process → Inquiry → Footer | — |
| `commercial.html` | Hero → Brand statement → Services → Process → Inquiry → Footer | — |
| `development.html` | Header → Approach → Projects → Criteria → Contact (`#contact`) → Footer | `development.css` |
| `portfolio.html` | Filterable project grid (18 projects) with a gallery modal → Footer | `portfolio.css`, `portfolio.js` |
| `about.html` | Header → Team ("The principals": Jesse, Dan, Kirk, Brent, with headshots and job titles) → Philosophy → Inquiry → Footer | `about.css` |

**Team headshots:** 600×720 (5:6, the card shape), color, no adjustments. Brent, Dan and Jesse are cropped to the same placement: head (hair to chin) about 43% of the frame height, eyes about 30% from the top, face centered. Kirk's source photo is tighter than that, so it's only resized; his face reads larger. Crop new or replacement headshots to the same placement.

**Nav (all pages):** Logo (inline SVG) · Residential · Commercial · Projects · Development · About · "Start Your Project" CTA → the contact form: `#inquiry` on Home, Residential and Commercial (the pages that have the form), `index.html#inquiry` on Development, About and Portfolio.

**Footer (all pages, identical):** brand blurb · Our Services links · Contact (Brent's 719-237-4448 and bhanlon@fhgbuilders.com only) · Start a Project ("Send a Message", same target as the nav CTA, and "View All Projects") · © 2026 legal line. No Calendly and no Privacy/Terms links.

**Calendly is not used anywhere on the site** (removed 2026-12-15). All "start a project" CTAs go to the contact form.

**Head (all pages):** the same three favicon tags (`favicon.ico`, `favicon.svg`, `apple-touch-icon.png`) sit just above the Google Fonts links. They're built from the mountain path in the logo SVG.

**Phone number:** Brent's 719-237-4448 is the only phone number on the site.

---

## Brand tokens (from `css/main.css`)

| Token | Value | Use |
|-------|-------|-----|
| `--c-bg` | `#F1F1F0` | Primary background |
| `--c-bg-alt` | `#E8E8E6` | Alternate sections |
| `--c-dark` | `#181818` | Dark sections, footer |
| `--c-text` | `#181818` | Primary text |
| `--c-text-mid` | `#444444` | Secondary text |
| `--c-text-muted` | `#787878` | Captions, labels |
| `--c-accent` | `#1E3A4A` | Steel blue accent |
| `--c-gold` | `#A07840` | Bronze accent |

- **Display font:** Barlow Condensed (300, 400, 500, 600)
- **Body font:** DM Sans (300, 400, 500, italic 300)
- **Spacing:** `--sp-xs` 0.5rem · `--sp-sm` 1rem · `--sp-md` 2rem · `--sp-lg` 4rem · `--sp-xl` 7rem
- **Layout:** `--max-w` 1200px · `--nav-h` 72px (60px on mobile)

---

## Brand and copy

- **Tagline system (two lines, used together):**
  - "Standards Raised." leads, with "Construction Shouldn't Be Hard." under it, on Residential, Commercial and Design contexts. The Residential and Commercial heroes use the same pair and styling.
  - "Construction Shouldn't Be Hard." leads in Development contexts
- **Positioning:** a contractor brand, not a lifestyle brand. National-contractor rigor with boutique attention. Competes on craft, design intelligence and reliability, not price.
- **Voice:** confident and direct. Not corporate-stiff, not contractor-casual. Keep Brent's own phrasing where it exists.
- **Never write** generic contractor copy ("we take pride in our work," "no job too big or too small").
- **"Enterprise-grade project management"** is being replaced (see Open Items). Don't add new instances.
- **Proof points on the site:** 15+ years of experience *each* principal (not combined) · $150K–$10M project range.
- **Geography:** Denver metro. Luxury residential is the flagship credential.
- **Photography first.** No stock photos.

---

## Contact details used on the site

| Item | Value |
|------|-------|
| Calendly | Not used (removed 2026-12-15) |
| Contact form submissions | Emailed to bhanlon@fhgbuilders.com by Netlify Forms. Forms: `home-inquiry`, `residential-inquiry`, `commercial-inquiry`. The recipient is set in Netlify (Forms > Submission notifications), not in the code |
| Primary | Brent, bhanlon@fhgbuilders.com, 719-237-4448 |
| Secondary | None. Jesse's email and phone number are not on the site |
| Legal name in footer | FHG Builders, LLC, licensed general contractor in Colorado |

---

## Open items (priority order)

- [ ] **Contact forms: finish the Netlify setup.** The code is done (Netlify Forms attributes, spam honeypot, real submission in `js/main.js`). Still needed, by someone with Netlify access: (1) Forms > **Enable form detection**; (2) redeploy; (3) Forms > Submission notifications > add an email notification to bhanlon@fhgbuilders.com for **any form**; (4) Brent clicks the confirmation link Netlify emails him; (5) send a test inquiry from the live site. Until then, the forms show an error with Brent's email and phone.
- [ ] **Copy:** replace "enterprise-grade project management" everywhere it appears (Home headline, footer blurb on every page, meta descriptions, About, Commercial, Development). Brent to choose the replacement line.
- [ ] **Tagline casing:** the hero uses "Construction Shouldn't Be Hard." and other places use "Construction shouldn't be hard." Pick one.
- [ ] **Development page:** three "Photo Coming Soon" project cards. The page has no form of its own, so its CTAs go to the Home form, whose project types are residential only.
- [ ] **Portfolio:** 9 of 18 projects still say "Photos coming soon." Photos for **Cherry Valley** and **Clarkson St** are already in `images/Commercial/`, but their galleries aren't wired up (`gallery-manifest.json` only lists residential projects).
- [ ] **Basics:** Open Graph/social preview tags, `sitemap.xml`, `robots.txt`.
- [ ] **Testimonials:** the section was removed. Re-add it once real client quotes are available.
- [ ] **About page on phones:** the team cards switch to a wide 4:3 shape, which can't fit every full head (Kirk's chin touches the bottom edge). Option: use the tablet layout on phones (2 columns, 5:6 cards).
- [ ] **Kirk's headshot:** a less tightly framed version would let it match the other three.
- [ ] **Minor:** rename `images/hero/hero-commercial 1.jpg` and `hero-commercial 2.jpg` to drop the spaces, and update the references.

---

## Session log

| Date | What changed |
|------|--------------|
| 2026-05 | Initial static site |
| 2026-06 | Home, Residential, Commercial, Development, Portfolio and About built. `dev` and `main` in sync (last commit 6/29) |
| 2026-12-14 | fhgbuilders.com moved to Netlify (Bluehost nameservers). HTTPS live |
| 2026-12-15 | CLAUDE.md rewritten for the shared Project and the dev → main workflow. Amanda onboarding |
| 2026-12-15 | Repo CLAUDE.md replaced with the rewritten version. Commercial hero tagline (desktop + mobile) changed to match Residential: "Standards Raised." / "Construction Shouldn't Be Hard." |
| 2026-12-15 | Calendly removed everywhere (Home/Residential inquiry widget, footer link, About button, CSS). "Schedule a Consultation" buttons now say "Start Your Project" and go to the form. Footer: Brent's phone/email only, © 2026, Privacy/Terms removed; standard footer added to Portfolio. Nav and footer identical on all pages |
| 2026-12-15 | Home, Residential and Commercial forms wired to Netlify Forms (emails to bhanlon@ once the Netlify notification is set up). Required fields now enforced; email subject includes the person's name; error message if sending fails. Fixed the form-handler console error on pages without a form |
| 2026-12-15 | Inquiry form centered (single-column layout). Home stat: removed "Not collective experience…" line. Development title now "We Build / Where We Believe." (smaller on phones so it stays two lines). Portfolio subtitle no longer leaves "standard." alone on a line. Jesse's 303 number removed from Commercial and Development. Favicon added (ico, svg, apple-touch) to every page |
| 2026-12-15 | Removed the vertical "Scroll" indicator from the Residential and Commercial heroes (it sat behind the project name). Home still has it |
| 2026-12-15 | Commercial contact section now matches Home: single centered form ("Send us a message"), "Reach us directly" box removed (it held Brent's phone/email and Jesse's email). Commercial keeps its own heading and form fields |
| 2026-12-15 | Removed the "Scroll" indicator from the Home hero too, and its CSS from `main.css` (no page uses it now) |
| 2026-12-16 | About: added the four principals' headshots (`images/team/`), color, cropped to consistent head placement. Crop anchored high on phones |
| 2026-12-17 | About: team section moved above Philosophy; principals reordered Jesse, Dan, Kirk, Brent; "Principal" replaced with job titles (cards and bio panels; "&" in the two long titles so they fit on one line at 1180px+); Jesse/Dan bio text swapped back to the right people; Brent's bio rewritten; Kirk's last name corrected to Bliesener |

> One line per session: what was built, what's done, what's pending.
