# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project Overview
Personal portfolio site built with **Astro 5** (static output). Content is local (no external CMS): MDX blog posts and JSON testimonials via Astro Content Collections. Interactivity is handled by four **Svelte 5** islands. Originally migrated from Next.js 14 + Sanity (see git history).

## Development Commands
```bash
pnpm dev          # Astro dev server at http://localhost:4321
pnpm build        # sync-exif.mjs → astro check → astro build → dist/
                  # ^ chained with &&: if astro check errors, astro build NEVER RUNS
                  #   and dist/ silently keeps the PREVIOUS build. Inspecting dist/
                  #   after a failed build shows you output that predates your change
                  #   — check the "N errors" line before trusting anything in dist/.
pnpm preview      # Preview production build
pnpm type-check   # astro check (covers .astro, .svelte, .ts)
pnpm lint         # ESLint over .js, .ts, .astro, .svelte
```

Package manager is **pnpm** (lockfile is committed).

## Tech Stack
- **Astro 5** with `output: 'static'` and View Transitions
- **Svelte 5** (runes API) — used for the four interactive islands only
- **`@astrojs/svelte@^7`** — note: `@astrojs/svelte@8+` requires Astro 6, do not upgrade until Astro itself is upgraded
- **Tailwind CSS 3** via `@astrojs/tailwind` with `@tailwindcss/typography` — single dark palette, **no `darkMode` setting and no `dark:` variants anywhere** (see the theme section below)
- **MDX** for blog posts (`@astrojs/mdx`)
- **Zod** for content-collection schemas
- **`clsx` + `tailwind-merge`** via `cn()` in `src/lib/utils.ts`
- **TypeScript** strict mode (extends `astro/tsconfigs/strict`)

## Directory Layout
```
src/
├── components/          # .astro server components + 4 .svelte islands
│   ├── *.astro          # Server components (zero JS shipped)
│   ├── LiveClock.svelte
│   ├── MobileMenuBtn.svelte
│   ├── ReachForm.svelte
│   └── ReticleCursor.svelte
├── content/             # Content Collections (defined in config.ts)
│   ├── config.ts        # Zod schemas for blog + testimonials
│   ├── blog/*.mdx       # Blog posts
│   └── testimonials/data.json
├── layouts/
│   ├── BaseLayout.astro      # <html>, ViewTransitions, JSON-LD, GoatCounter, PII decoder
│   └── BlogPostLayout.astro  # Per-post layout with Navbar
├── lib/
│   ├── content.ts       # 12 helpers — blog, projects, rolls (+rollPhotos), paints, testimonials
│   └── utils.ts         # cn(), getHostname()
├── pages/
│   ├── index.astro      # Single-page composition of all sections
│   └── blog/[slug].astro # Static-generated blog post routes
└── styles/globals.css
public/assets/           # Static images (PNG/JPG only — no SVG barrel)
```

## Architecture Notes

### Content Collections
- Defined in `src/content/config.ts` with Zod schemas — schema changes are validated at build time
- Read via helpers in `src/lib/content.ts` (drafts are filtered out in `PROD`, sorted by `publishedAt` desc)
- Add a post: create `src/content/blog/<slug>.mdx` with the required frontmatter — it appears automatically

### Component Pattern: server-first, islands rarely
- Default to `.astro` (zero JS shipped)
- Only use Svelte islands for state that actually needs the browser (localStorage, click handlers, form submission). Currently: `MobileMenuBtn.svelte`, `LiveClock.svelte`, `ReticleCursor.svelte`, `ReachForm.svelte`
- Wire islands in `.astro` files with the right `client:*` directive for their role:
  - `client:only="svelte"` — depends entirely on browser APIs (localStorage, document); SSR adds no value (e.g., `MobileMenuBtn`, `ReticleCursor`)
  - `client:visible` — content-bearing island below the fold; defer hydration until scrolled into view (e.g., `ReachForm`)
  - `client:idle` — non-critical interactivity that can wait until the main thread is idle (e.g., `LiveClock`)
- **`.svelte` imports require the explicit extension** in `.astro` frontmatter

### AppWrap (slot-based wrapper, not an HOC)
`src/components/AppWrap.astro` wraps each section with `SocialMedia` sidebar and `NavigationDots`. Usage:
```astro
<AppWrap id="about">
  <!-- section content -->
</AppWrap>
```

### Navigation (single source of truth)
`src/data/nav.ts` exports the canonical `navItems` array. Four files consume it:
- `Header.astro` — numbered hero nav on the homepage
- `Navbar.astro` — inline nav strip on subpages at `lg+`
- `MobileMenuBtn.svelte` — hamburger overlay (mobile/tablet)
- `404.astro` — recovery destinations

**To add or rename a nav item, edit `src/data/nav.ts` only.** Don't duplicate the array elsewhere.

Anchor hrefs are root-relative (`/#home`, `/#sheet`, etc.) so they work from any subpage — never use bare `#anchor`, it would scroll the current page instead of navigating home.

### Theme system: DARK-ONLY (no toggle, no localStorage)
- The darkroom redesign committed to a single dark theme. There is **no** `ThemeToggleBtn.svelte` and **no** theme boot script.
- **Client-side storage — say this precisely, it has been wrong twice.** No visitor-facing page uses `localStorage` or `sessionStorage`. But "none anywhere in `src/`" is **false**: the two operator-only tools each persist a GitHub PAT — Sveltia at `/photojockeysblog/`, and `src/pages/reblog/index.html` (lines ~203–214). Both are unlinked and `noindex`, and the only thing stored is the operator's own token on the operator's own device, so the visitor-facing claim in `/datenschutz` still holds — which is why that page is scoped to "publicly accessible pages" rather than making an absolute claim. (This section fed a false claim into a blog draft in July 2026, was "verified" 2026-07-21 while still overlooking both admin tools, and was corrected 2026-08-15. Check `grep -rn "localStorage" src` before restating it.)
- Light mode is out of scope, not deferred (see memory `project_dark_only`). Don't reintroduce a toggle.

### Tailwind config (`tailwind.config.ts`)
Verified against the file 2026-08-15 — the previous version of this section still
described the pre-darkroom theme (`darkMode: 'class'`, `primary`/`secondary`/`brown`/
`yavru` colours, a `slidein` keyframe). **None of that exists.** If you're about to
cite a token from here, it's cheap to re-check the file.

- **No `darkMode` key at all**, and no `dark:` variant anywhere in `src/` — the single dark palette IS the theme. See the theme section above.
- Colours (`theme.extend.colors`): `ink` `#0d0d0c` · `ink-2` `#18181a` · `ink-3` `#2a2a28` · `mute` `#6a6a66` · `mute-2` `#9a9a92` · `paper-2` `#c2bfb6` · `paper` `#e8e5dd` · `paper-hi` `#f4f1ea` · `safelight` `#ff3b30` (the darkroom red — used for `FRAME 36/36` and the footer's `+` separators) · `phosphor` `#d4ff3a` (the accent/hover green)
- Fonts: `font-mono` → JetBrains Mono, `font-display` → Space Grotesk (both self-hosted via `@fontsource`, see the legal section)
- Custom sizes: `text-display` 124px · `text-h2` 26px · `text-label` 13px · `text-micro` 10px, each with its own tracking
- **`borderRadius` is `0` for both `none` and `DEFAULT`** — square corners are a deliberate design choice; `rounded` does nothing
- **Named z-index scale**: `grid` 1 · `chrome` 10 · `reticle` 50 · `modal` 90. Worth knowing alongside the `CloudPhoto` overlay gotcha above — that overlay sits at `z-10`, i.e. `chrome` level
- Animation: one keyframe, `darkBlink` (opacity 1↔0, `steps(2)`, 1s infinite)
- Custom breakpoints: `xxs` 300px, `xs` 475px, then Tailwind's defaults spread in
- **Content glob includes `.svelte`** — if you add a new file extension that uses Tailwind classes, update the glob or styles get purged

## Gotchas

- **Date display convention (unified 2026-08-17, `c917198`): human-readable dates are `en-GB`** (day-first, "17 August 2026" on post pages, "17 Aug 2026" on lens); compact dates on cards/terminal feed are ISO (`toISOString().slice(0, 10)`). Never `en-US` — grep for it before adding a new date formatter.
- **A `{/* comment */}` placed inside `{cond && ( … )}` next to the element breaks `astro check`** ("Expected corresponding JSX closing tag", three errors pointing at the END of the file, not at the comment) — the parenthesised expression then has two siblings. Put the comment above the conditional. And because the build chain stops there, `dist/` and any `pnpm preview` screenshot still show the previous build (bit the journal-grid change 2026-11-16: the first "after" screenshot was the old layout).
- **The EXIF label/value block exists in TWO copies** — `ProjectCard.astro` (homepage + `/work` cards) and `ProjectPageLayout.astro` (case-study page). Each row is `flex justify-between`, which only looks right-aligned while the value fits on one line: a long value fills the row, butts against the label ("STACK·") and wraps back to the left edge. Rows need `gap-*` on the row and `text-right` on the `dd`. Fixed on the cards in `4528bb8` and, only after Ercan spotted it on the DigiScrape page, on the layout in `76af66b` (2026-11-16) — when you change one copy, open the other.
- **Do not import `react-icons` (or any React component) into `.astro` templates** — there is no React in this project, and even if there were, `react-icons` triggers SSR hook-call warnings. Inline SVGs instead (see how `SocialMedia.astro` does it).
- **Two unused leftovers were removed during the Astro migration**: any reference to `public/assets/index.js`, `next-themes`, or `react-magic-motion` is stale.
- **Tailwind arbitrary-value classes with CSS variables work** (e.g., `text-[var(--brand)]`). Used in `SocialMedia.astro` for per-icon hover colors.
- **`CloudPhoto.astro` lays a transparent anti-download overlay at `z-10`** over every image. ANY interactive element positioned over a `CloudPhoto` (lightbox close/copy/prev/next, detail-page arrows, caption-row links) MUST be `z-20+` or its clicks get eaten silently — the overlay wins the hit-test and nothing happens, no error. This bit **three times**: the lens lightbox, the paints detail page, and the lens detail page (`[slug]/[n].astro` arrows + copy-link shipped at `z-[3]` → dead mouse/touch clicks while keyboard arrows still worked, because `.click()` bypasses hit-testing). **The keyboard-works-but-mouse-doesn't split is the signature of this bug.** Non-interactive overlay children (caption rows) should carry `pointer-events-none` so they never block the arrows underneath.
- **JS-driven navigation must route through the View Transitions router.** `window.location.href = url` forces a full page load; call the target anchor's `.click()` (or `navigate()` from `astro:transitions/client`) instead. Bit the keyboard arrow nav on both lens photo pages and paints detail pages. The paints detail image frame carries `transition:name="painting-frame"` so prev/next morphs in place.
- **Cloudinary text overlays only support a fixed set of fonts** (Arial, Courier, Times, Verdana, Helvetica, Georgia, etc.). Custom fonts like "JetBrains Mono" return HTTP 400 with `x-cld-error: Unsupported font family ...` and a broken-image GIF. The watermark in `CloudPhoto.astro` uses `Courier`. To debug image issues fast: `curl -I` the Cloudinary URL and check headers.
- **Cloudinary transform ORDER decides whether the watermark survives — and getting it wrong fails silently with a 200.** `getCldImageUrl` emits `rawTransformations` first, then `overlays`, then any `width`/`height`/`crop` you pass. So a top-level `crop: 'fill', gravity: 'auto'` runs *after* the overlay: the © ATAK gets stamped bottom-right on the full 2000px original, then `g_auto` crops to the subject and discards that corner. The URL still contains `l_text`, the fetch still returns HTTP 200, the JPEG is still valid — **the only tell is that the bytes are identical to the unstamped version** (94069 vs 94753 on the roll used to find this, 2026-08-15). Put the crop in the raw list so it runs before the stamp; `src/lib/cloudinary.ts` `ogImageUrl()` does this and is the only place that should build a social card. **Verify this class of change by downloading the image and looking at it** — every automated check passes.
- **The watermark and metadata strip are defined ONCE** in `src/lib/cloudinary.ts` (`WATERMARK_OVERLAYS`, `STRIP_METADATA`), imported by `CloudPhoto.astro` and `ogImageUrl()`. They used to be inline in `CloudPhoto` only, which is exactly why og:images shipped unwatermarked for months — a second code path that nobody remembered was a second code path. Don't re-inline them.
- **Tailwind `object-*` classes never work on `CloudPhoto` images.** The underlying unpic `<Image>` writes `object-fit` as an INLINE style (default `cover`), which beats any class. Use CloudPhoto's `objectFit` prop instead (forwarded to unpic). Bit the paints lightbox: `object-contain` class silently ignored → paintings rendered crop-zoomed.
- **Sveltia commits straight to GitHub via API** — it never touches your local working tree. **Always `git pull` before editing files Sveltia might have edited** (`src/content/blog/*.mdx`, `src/content/rolls/*.json`, `src/content/paintings/*.json`) to avoid diverging streams. **The reverse bites too**: an entry form left open in Sveltia holds stale state — saving it commits that stale snapshot over anything pushed since the form loaded (bit the u-bahn roll: a Claude restructure landed, a pre-loaded Sveltia save 1 min later silently reverted it). After pushing a change to a content file, refresh the Sveltia entry before saving; when a deploy "misses" a change, diff the tip commit before blaming the pipeline.
- **If pushes stop triggering Vercel deployments, check https://www.githubstatus.com first.** GitHub API degradation silently drops Vercel's Git-integration deploys (no failed deployment, just nothing — bit us 2026-07-16, incident "Degraded REST API Availability"). Don't reconnect the integration during an incident; stopgap is `vercel deploy --prod` from a clean checkout, and it self-heals when GitHub recovers (verify with an empty-commit push).
- **Contact-sheet cells auto-resolve content links.** In `src/data/contactSheet.ts`: photo cells with `slug: 'my-roll'` resolve to that roll's cover + "see full roll →" lightbox CTA; paint cells with `album: '<album-slug>'` resolve to that album's cover + "view album →" CTA (or `painting: '<id>'` for a single work + "view painting →"; album wins if both); `link` cells show a static image and open the lightbox with an intro `note` + external CTA (`cta`, new tab) — they never tab-hijack on click (used for the website-museum tile). Cells without any of these keep their placeholder gradient. **On narrow screens (`max-width: 640px`) the lightbox is suppressed everywhere** (a cramped modal on a phone is worse than the alternative): contact-sheet cells **reveal an in-cell caption+CTA layer** (`.reveal-layer`, one tap shows / tap-again or tap-outside dismisses — wired by a capture-phase handler in `ContactSheet.astro` that `stopPropagation()`s so `EnlargedFrame`'s document handler never fires); lens/paints **album grids tap-navigate to the detail page** (the full-screen image view — an info overlay was rejected because it would hide the whole image). The width gate lives in `EnlargedFrame.astro`'s click handler (`(hover:none) and (pointer:coarse)` OR `(max-width:640px)`) — the pointer check alone misses narrow desktop windows and some tablets.

- **The footer's single row is at its width limit — adding a link wraps it, and you cannot see this by reading the markup.** `Footer.astro` is `lg:flex-row justify-between` with three spans; the right-hand one is `flex-wrap`, so a fourth link silently pushes it onto a second line **at every width**, including 1920. Adding `colophon` did exactly that. The fix is to shorten the middle stack label, and the only reliable way to check is to measure in a real browser: build, `pnpm preview`, then Playwright `getBoundingClientRect().height / lineHeight` on `footer span.flex.flex-wrap` across 1024→1920. Character-count estimates are useless here — the label is `font-mono` at different tracking from the row. Current label `// astro+svelte+tailwind` (no spaces, `+` in `text-safelight`) is the first variant that holds one line at *every* width down to 1024; `// built with astro + svelte + tailwind` wraps below 1152. Below `lg` the footer is `flex-col` and unaffected.
- **`/reblog` is a hand-written static `index.html`** dropped into `src/pages/reblog/`, not an Astro component — it carries its own inline copy of the darkroom CSS variables and is `noindex,nofollow,noarchive`. Astro copies it through untouched, which also means it gets none of `BaseLayout`'s chrome, analytics or JSON-LD, and its colour values are a **duplicate** of `tailwind.config.ts` that won't follow if the palette changes.
- **`/colophon`** (`src/pages/colophon.astro`) is the site's own "how it's built" page — indexed, in the sitemap, unlike the `noindex` legal pages. Reached two ways from `Footer.astro`: the `colophon` item in the legal row, and the stack label itself, which is an `<a>` to the same place. It deliberately **points at** the four blog posts that tell these stories at length (astro migration, GDPR-by-construction, photo pipeline, three darkrooms) rather than retelling them. **The portfolio site is intentionally NOT a `/work` case study** — that material is already published as those posts, and a self-referential entry would dilute the client-work ratio. If asked again, the answer is the colophon.
- **Any list a view augments (cover-merge, injected cells) MUST be derived in ONE shared helper that every consumer uses** — grids, detail-route `getStaticPaths`, `total`, and prev/next. `rollPhotos()` in `src/lib/content.ts` is the single source for lens roll frame order: it prepends a standalone cover as frame 1. When the grid merged the cover but `getAllPhotoEntries` numbered from the raw `photos`, every bosphorus grid cell opened the *next* photo (off-by-one) and the last cell 404'd. If you add per-view list augmentation, route ALL numbering through the same function or the grid and detail pages silently disagree.

## Common Tasks

### Add a blog post
Create `src/content/blog/<slug>.mdx` with frontmatter matching the schema in `src/content/config.ts` (`title`, `description`, `publishedAt`, `author`, `mainImage`, `categories`, `draft`). To schedule: set a future `publishedAt` and push — hidden in prod until the date, published by the daily rebuild cron (see "Scheduled posts" in the SEO section; never backdate a post).

### Rename a content slug (breaks live URLs — do all three steps)
The URL comes from the **filename** (`src/content/projects/coachly.mdx` → `/work/coachly`). To rename:
1. `git mv` the file, then `grep -rn "<old-slug>" src public` — internal links (contact sheet, blog posts, llms.txt) don't update themselves.
2. Add a redirect to the `redirects` array in `vercel.json`. **Two entries are required** — Vercel matches `source` literally, so `/work/old-slug` does NOT cover `/work/old-slug/`. Astro emits the trailing-slash form, so *that's the one already indexed*; miss it and every existing link 404s while the bare path looks fine. (Bit us on the crowd-coach → coachly rename, 2026-08-12.)
3. Verify BOTH forms after deploy: `curl -s -o /dev/null -w '%{http_code} %{redirect_url}' <url>` — expect 308 on each — and confirm the sitemap dropped the old URL.

### Write or refresh a case study (`src/content/projects/*.mdx`)
- **Fixed shape**: exactly four `##` sections — **Problem / Build / Architecture / Reflection** — in that order. Whole-file `wc -w` currently spans 389–1928 for the non-hero projects (dmk 389 · vibes 746 · coachly 1034 · revintage 1126 · digiscrape 1158 · okay 1928 after the Dec 2026 pass, which Ercan approved at that length; mahalle 3033). The range guards against padding, not against size: **Mahalle is the hero project and may run longer than its siblings** (Ercan's explicit call, Sept 2026) — don't trim it back toward the pack. The ~1,500 "ceiling" that stood here was **waived by Ercan on 2026-10-27** ("refresh the case study, but dont replace a story"): the mid-Oct pass had trimmed to 1,586 and the late-Oct pass added five stories on top (read-only demo, invite vouch, blog comments, browser uploads, the eight-week fail-safe) and landed at 2,141; the mid-Nov pass ("go, add", 2026-11-16) added the sign-up outage, bounce webhook, link check, visitor translation and blog-index stories and landed at 2,729; the Dec pass (2026-12-06) added likes without a who-liked list, the admin strike exemption and the toast-style story and landed at 3,033. Still split long stories out into blog posts and link them from the case study (the cold-start and Kiez-Brief paragraphs do) — but whether the hero file gets a cut is his decision, so ask before replacing anything. For the others, don't let one balloon into an outlier — measure the siblings before adding: `for f in src/content/projects/*.mdx; do echo "$(basename $f): $(wc -w < $f)"; done`. **Give a subagent a whole-file `wc -w` target, not a "body words" target** — body-vs-frontmatter arithmetic in a brief is a bug factory.
- **If the subagent writes body-only (because you're supplying frontmatter), you MUST hand it a body number — so derive it by measuring the frontmatter you will actually write, not by guessing.** Frontmatter is much heavier than it looks: descriptive `alt` + `caption` runs ~35 words per screenshot, so a cover + 5 shots + `exif` came to **317 words**, not the ~180 I estimated. On Re:Vintage that error survived my pre-dispatch audit and the first assembled draft projected 1,396 whole-file words — 51% over the then-largest sibling — forcing two full trim passes after the writing was already done. Write the frontmatter FIRST, `wc -w` it, then subtract.
- **The platform is spelled "Mahalle"**, as the app, its logo and its repo spell it (Ercan's decision, 2026-12-07; the portfolio wrote "MaHalle" until `41259eb`). The capital H appears only where the official title of the funded project is quoted, and funding stays off the portfolio. The profile README follows the same spelling.
- **Formatting is per-file, not global.** Most are pure prose, but `okay-uebersetzungen.mdx` uses a short bullet list inside Architecture. A refresh brief must say "keep this file's existing conventions" or the subagent will normalise it to whatever the other case studies do.
- **No `updatedAt` field** on the projects schema (unlike blog) — a refresh edits the body in place and leaves `publishedAt` alone.
- **`links` keys are `github`, `live` and `demo`** (schema in `config.ts`, three buttons in `ProjectPageLayout.astro`; `demo` added 2026-10-27 for Mahalle's read-only demo host). A new key needs both files, and the profile README table in `atakee72/atakee72` should carry the same link.
- **DigiScrape audits against a LOCAL clone, not `gh`** — the repo sits under the client's GitHub account, so the recon agent reads the clone in `~/projects/` (its directory name carries the client's first name: never publish it). Refreshed 2026-11-16 from that clone plus screenshots Ercan shot from a seeded demo tenant. Two standing limits for that page: it describes sources at the level of "public registry / business-data API / marketplaces" and **never the collection mechanics or any claim of legal compliance** (the repo's own notes treat that as open), and features Ercan mentions in conversation (chatbot, telephony) stay out until they exist in the clone.
- **A refresh ends with a grep of the profile README.** `gh api repos/atakee72/atakee72/contents/README.md --jq .content | base64 -d | grep -i <project>` — the Nov 2026 Okay refresh changed `links.live` to the production domain and the README row still pointed at the staging host until that grep. Also check which host actually serves the site before trusting `links.live` (`curl -s <url> | grep -o '<link rel="canonical"[^>]*>'`): the staging and production hosts both answered 200, only the canonical said which one is real.
- **Refresh workflow (proven eleven times — Jul 2026 case-study wave, Aug 2026 Vibes, Aug 2026 Coachly, Sept + mid-Oct + late-Oct + Nov + Dec 2026 Mahalle, Nov + Dec 2026 Okay)**: read-only recon agent surveys the GitHub repo via `gh` (commits since the case study's date, README, `package.json`, file tree, any repo-side CLAUDE.md/ROADMAP) and writes a report file; I then write from the report + my own spot-checks.
- **The audit must cover the STACK line, not only the feature claims.** The Oct 2026 Mahalle pass found two dependencies named in the case study (`exif.stack` *and* the Build paragraph) — Motion, and TanStack's localStorage persister — had been deleted a fortnight earlier in a dead-code sweep whose commit subject named neither. A "what shipped since" reading of the log never sees a removal; only a `package.json` diff between the baseline commit and HEAD does. Put that diff in every recon brief, and have the agent say how much of a named framework actually remains (React was down to two dialogs and the e-mail templates).
- **Cover re-shoot decision is a timestamp comparison, not a judgement call.** `git log -1 --format=%ci -- public/assets/projects/<cover>.webp` versus the recon's last landing-page commit: cover newer → keep; older → re-shoot. The Oct 2026 pass kept the Sept cover on that basis (committed 22:51, last landing commit 19:37 the same day). Ask the recon for the landing-page commit list explicitly; it can't know when the cover was shot. **A commit that touches the landing file is not necessarily a visible change**: the 2026-10-26 demo commit added start buttons to Mahalle's landing component, but production renders them behind a flag (`curl -s https://mahalle.digital/ | grep -o '"demo":\[0,[a-z]*\]'` → `false`), so the Sept cover stayed. Check the live HTML for the gate before re-shooting.
- **When counts have drifted, make the recon pin the baseline first**: find the past commit where the case study's published numbers all reproduce exactly (the Coachly recon did this — 18/21/14/7 all matched file counts at one commit). That one move validates the interpretation ("18 tests" = 18 *files*, not assertions) AND proves the old text was accurate when written, so the new counts can use the same counting rule instead of a guess. **Also search Fabric for that project's notes** — the repo tells you *what* shipped, the Fabric gotcha notes tell you *why* a decision was made, which is the material that actually makes a case study worth reading (e.g. Vibes' hand-built modals exist because `prompt()`/`alert()`/`confirm()` interrupt media playback).
- **Never cite a number the recon flagged uncertain** — a stale test count or metric reads as sloppy and there's no upside.
- **Write security passages with Write/Edit, not a Bash heredoc, and keep fixed vulnerabilities conceptual.** The Sept 2026 Mahalle refresh was denied by the auto-mode classifier ("Excess Sensitive Detail") because the heredoc carried a literal open-redirect payload; the denial covers the outcome, so don't split the command. Describing the class ("the parser normalises before it resolves, so a crafted path passed every check") reads better on a public page about a live platform anyway.
- **Read the subagent's DROP list, not just its output.** A word cap forces cuts, and the writer optimises for coverage while the best material is usually one specific story. On both the Mahalle and Okay refreshes (Aug 2026) the report's "facts dropped" section contained the strongest paragraph in the brief — restored by hand both times. Budget-driven cuts are a review item, not a footnote.
- **…and a clean DROP list does NOT mean a clean draft — check for what was ADDED.** Cuts are self-reported; **additions are invisible to the report by construction**, because a writer that invented something believes it. The mock-fidelity blog post (Aug 2026) came back with a one-item drop list — the thinnest yet — and still carried three unsourced claims that had crept *in*: "null for every real account **since launch**" (no timeline was ever given), a fabricated account of where the mock's data came from, and "the day the mock made **everyone** forget to check" on a **solo** project. Same class as the Mahalle draft's invented "no in-house time for it". Read the output against the brief's FACTS looking for sentences that assert more than you supplied — especially timelines, causes, and plural actors on solo work.
- **Client work: ask the recon agent for an explicit "DO NOT PUBLISH" section**, listing every client-identifying or business-sensitive string it found (client names, personal emails, project refs, org slugs, billing arrangements) — separately from the facts you'll write from. On Re:Vintage (Aug 2026) this surfaced that **the repo name and the production hostname both contain the client's first name**, which is what settled the `links` question: neither could be linked, so the frontmatter omits `links` entirely (the schema defaults it to `{}` and `ProjectPageLayout` renders the row conditionally, so nothing breaks). Then grep the built page for the redaction list before pushing — the sitewide JSON-LD and social sidebar legitimately contain `github.com`, so match on the specific strings, not on `github`.
- **Re-read every sentence that presents a fix as closure.** The Oct 2026 Mahalle text ended a story with "the middleware now answers 404"; that same gate then blocked the app's own sign-up routes for three days. The Nov pass told the second half right after the first. Ask the recon whether any fix the case study names has itself caused an incident since, and when a refresh makes a blog post's sentence false (the Kiez-Brief post's "no bounce webhooks"), correct the post in the same commit with an `updatedAt`.
- **Hand Ercan the hedges as questions — the project's own session can answer them.** On the Dec 2026 Okay pass I listed three things the repo couldn't settle (when the mail outage really began, what prompted the hardening, whether the voice fix was confirmed on a phone). He pasted them into that project's Claude session, which answered from its error tracker: all three hedges held and one answer became the best sentence in the paragraph. Also ask the recon which UI a commit **removed** from pages already screenshotted (the wizard shot still showed floating buttons the live page had hidden), and drop an old claim the repo cannot verify rather than keep it (Turnstile "invisible" is a dashboard setting).
- **A refresh is also an audit.** Check whether claims are still *true*, not only whether they're complete: the Okay case study listed a "testimonials marquee" among the Svelte islands after it had become a plain `.astro` component, and said `LocalBusiness` where the schema emits `ProfessionalService`. Ask the recon agent for an explicit claim-by-claim STILL TRUE / CHANGED / UNVERIFIABLE audit — it catches what a "what shipped since" diff never will.
- **Opinion posts get REQUIRED READING, not a fact list** (proven on the stack-rationale post, Aug 2026): the brief names Ercan's own published posts/pages as the only permitted opinion source ("an opinion he never published is an ADDITION") and the report contract gains a SOURCES MAP — one line per section naming its grounding. Two review heuristics from that round: **(1) writers bend facts toward narrative symmetry** — when a draft sorts items under a tidy rule, check every item against the source table (DigiScrape got misfiled onto the SvelteKit side because the rule read better that way; "six clean calls, one hybrid" was both true and stronger); **(2) recon hedges are load-bearing** — "apparently hit in practice" must stay a hedge in the brief; upgrading it to "I hit this" shipped a false personal claim on the Meta post that Ercan had to correct (fixed `3f087e0`). Verify lived-experience claims with him before publishing them under his name.

### Screenshot a live app for a case study
Same Playwright/sharp recipe as the blog (see SEO section), with three project-specific notes:
- **Viewport shots, not full-page.** `ImageStrip` renders every shot at a fixed 400px height with `object-contain`, so a tall full-page capture becomes an unreadable sliver. Capture at 1440×900 with `deviceScaleFactor: 2`, then sharp → WebP q70 @1600px (lands ~70–125 KB).
- **The `cover` is prepended into the strip** whenever `screenshots` is non-empty (`ProjectPageLayout.astro`) — so the cover image is shot #1 and the array is #2 onward. Don't duplicate the cover into the array.
- **Look at every capture before wiring it.** Screenshotting a live app surfaces whatever is actually in it: the Mahalle Forum and Markt shots came back full of keyboard-mash test posts (`hehjehej`, `dfjaksfas asdfasdf`), which reads as an unfinished product on a portfolio. Those two were held back and flagged rather than published. (Resolved Aug 2026: the junk was purged from prod by hand and a clean forum shot shipped — but note the purge was a manual DB action with no repo trace, so never describe it as shipped code in a case study.)
- **Pick the shots from the case study's own text, then open every capture — including the ones you don't plan to use.** On the Nov 2026 Okay refresh I chose pages from sitemap names, captured five, looked at four, and shipped a glossary shot while the order wizard (the thing the Build section is about) sat unopened in a file I had labelled "kontakt" and assumed was an address page. Ercan asked why the wizard was missing. List what the text describes first (wizard, assistant, dashboard), find where each lives on the site, and judge a capture by its pixels, not its URL.
- **Re-shoot the cover whenever the live front page changes.** Mahalle's landing was rebuilt twice in six weeks (Aug newspaper strip → Sept six-frame Schaufenster); the recon report's landing section is the tell. A cover that no longer matches the live site reads as neglect.
- **Login-gated surfaces can't be self-shot.** Mahalle's member pages (incl. `/forum`) sit behind a login gate since the Aug 2026 landing release — Ercan supplies those screenshots (1440×900, 2×); only public pages (`/`, marketplace, blog) can be captured headlessly.
- **The Mahalle demo host can be self-shot, within limits (Dec 2026).** `https://demo.mahalle.digital` → click "Als Mitglied ansehen" → member pages load without a login (the calendar is at `/calendar`). Dismiss the one-time welcome dialog ("Später vielleicht") before capturing. The demo banner is visible, so the caption must say it is the demo. **Not the forum**: it shows the fictional neighbours' names, which are on the never-publish list. Production captures from Ercan are still better (real events) and replaced the demo calendar shot the same night.
- **Real members' names in a supplied screenshot: solid bars, and say so.** Ercan chose redaction over a re-shoot for the Dec 2026 forum capture (2026-12-07). Cover the name, the avatar initial and any post body that repeats the name or a street, with solid rectangles in the card colour drawn by a sharp SVG composite (not a blur, which can be recovered), look at a crop for leftover glyph edges, and state in alt and caption that names are covered. The reason is the members-only promise more than identifiability. The auto-mode classifier refused the first commit of unredacted production captures ("Sensitive Information Leakage"); stop and tell Ercan, don't route around it.
- **Browser chrome leaks too, not just app content.** A Re:Vintage Settings capture had a **Chrome autofill dropdown** hanging open under a text field, showing the client's real business name — the one place in seven screenshots where the client was identifiable, and it wasn't rendered by the app at all. Dismiss autofill (Esc) or shoot in a clean profile. When the user supplies screenshots rather than you capturing them, inspect each one the same way and ask for a re-shoot rather than editing the image.
- **Separate "shows client data" from "identifies the client."** Unattributed metrics and post titles (follower counts, "the Cowboy Boot clip") are a normal anonymised product screenshot and need no sign-off; a name, handle or logo is what needs one. Conflating the two costs the user real screenshots for no privacy gain.

### Add a new section to the home page
1. Create `src/components/NewSection.astro` (wrap in `<AppWrap id="...">` if it should be a navigable section)
2. Import and render it in `src/pages/index.astro`
3. Add an entry to `navItems` in `src/data/nav.ts` — it flows to all four consumers (Header, Navbar, MobileMenuBtn, 404) automatically

### Modify theme colors
Edit `theme.extend.colors` in `tailwind.config.ts`.

### Favicon
Added 2026-12-24 (the site had none; every visit logged a 404). The source is `public/favicon.svg`: a viewfinder — four `paper` corner brackets and a `safelight` square on `ink`, square corners. `favicon.ico` (16/32/48) and `apple-touch-icon.png` (180) are rendered from it with sharp; the three `<link>` tags are in `BaseLayout.astro`. Its colours are a copy of the palette and won't follow `tailwind.config.ts`. If the SVG changes, re-render the other two.

### Update site URL (for sitemap/canonical)
Edit `site:` in `astro.config.mjs`.

### RSS feed
Combined feed at `/rss.xml` spans all four collections (blog, work, lens, paints), sorted by date desc. Generated at build time by `src/pages/rss.xml.ts` using `@astrojs/rss`. Summary-only — uses each collection's `description`/`subtitle`/equivalent, not full MDX body. Surfaced via `<link rel="alternate">` in `BaseLayout.astro` and a visible `rss` link in `Footer.astro`. To change scope or per-collection mapping, edit that one file.

### SEO & GEO layer
- **Per-page JSON-LD** rides on a `jsonLd?: object | object[]` prop on `BaseLayout.astro` (rendered alongside the sitewide `Person` graph). `BlogPostLayout.astro` passes `[BlogPosting, BreadcrumbList]`; linkposts (`externalUrl` set) reference the original via `sameAs` instead of claiming authorship. **All JSON-LD is injected through the `ldJson()` helper that escapes `<` → `<`** — a CMS title containing `</script>` would otherwise break out of the tag.
- **Canonical**: `BaseLayout` emits `<link rel="canonical">` (absolute, from `Astro.site` + pathname) on every non-`noindex` page.
- **`updatedAt`** is an optional blog field (schema in `config.ts` + Sveltia form in `config.yml` — **keep both in sync**) → visible "updated" date + `dateModified` in JSON-LD (the freshness signal GEO rewards).
- **Scheduled posts**: `getAllBlogPosts()` hides future-dated posts in prod (visible in dev, like drafts). `.github/workflows/rebuild-daily.yml` curls a Vercel Deploy Hook daily (cron slot 05:00 UTC; in practice GitHub fires it around 11–12 UTC — see below) so a post dated `YYYY-MM-DD` goes live that day without a push — any ordinary push also publishes due posts, since the filter runs at build time (edge: a push between 00:00 and 02:00 Berlin summer time won't publish a post dated that same day yet — it's not 00:00 UTC yet; the 05:00 UTC cron catches it the same morning). **GitHub cron is best-effort and now routinely 6–7 h late**: through August the 05:00 UTC slot fired ~05:20; since September it fires around 11–12 UTC every day (still `event: schedule`, still green) — a queued post goes live around lunchtime Berlin, not at breakfast. If a post must be live by a deadline, push any commit (or curl the deploy hook) that morning instead of trusting the cron slot. **The hook endpoint itself intermittently answers 429** (2026-10-10 and 10-12, one request each; GitHub's shared runner egress IPs are the likely reason) — since `736bc4e` the step retries transient codes 3× at 60 s, logs the HTTP status, and has a 6-minute job timeout; permanent errors like a deleted hook (404) are NOT retried and still go red immediately. A single red run with nothing date-gated that day is a non-event; check `gh run view <id> --log-failed` for the status code before touching anything. Date-only frontmatter = UTC midnight. The hook URL lives in the repo secret `DEPLOY_HOOK_URL` (Vercel dashboard → Settings → Git → Deploy Hooks, hook name `daily-scheduled-posts`, branch `main`). GitHub disables cron workflows after 60 quiet days — queueing a post resets the clock, but a post dated >60 days out needs a manual re-enable (Actions tab) near its date. Note: Vercel *preview* deployments are also production builds, so scheduled posts are hidden there too — preview a future post with `pnpm dev`. **Verifying a scheduled post before pushing (done 2026-10-21 Kiez-Brief post):** `pnpm build` proves only that it is hidden — assert 0 hits in `dist/blog/<slug>`, `dist/blog/index.html`, `dist/sitemap-0.xml`, `dist/rss.xml` — then render it through the dev server (`pnpm dev` in the background, poll `/` until 200, curl the post, grep for `<h2`, `<title>`, internal links and the never-publish strings) and stop it with `pkill -f '[a]stro dev'` — the plain `pkill -f 'astro dev'` matches the Bash tool's own command line and kills the shell (exit 144, no output). Its cover ships immediately (`public/assets/` doesn't know about dates): expect the image 200 and the page 404 on the live site. **Never start a heading with a straight quote** — `## "View in browser" …` rendered as `”View in browser”` (closing curly first) via smartypants; rephrase instead.
- **`public/llms.txt`** — static fact sheet for AI crawlers; facts already on the site only, don't invent bio details. Google explicitly doesn't use it — a near-zero-cost speculative bet, not an established channel.
- **`robots.txt` policy**: AI **training** bots blocked (GPTBot, ClaudeBot, CCBot, Google-Extended → `Disallow: /`); AI **citation/retrieval** bots allowed with the same private-path exclusions as `*` (OAI-SearchBot, ChatGPT-User, PerplexityBot). Googlebot (AI Overviews) already covered by `*`. `Sitemap:` directive points at `sitemap-index.xml`.
- **Those "private-path exclusions" are `/impressum` and `/datenschutz` only.** `/lens/` and `/paints/` are both fully crawlable. Until 2026-08-15 `robots.txt` also carried `Disallow: /lens/` — a line that arrived in the commit that scaffolded the photography section and was never a decision — which put 23 roll URLs in the sitemap that crawlers were forbidden to fetch (Search Console: "Blocked by robots.txt"). Fixed in `8a4dca6` by dropping the block; `/reblog/` was taken out of the sitemap `filter` in the same commit. **This section still described the conflict as unresolved two months after that commit and fed a stale "deferred item" back to Ercan on 2026-10-15** — the robots/sitemap pair is cheap to re-verify (`curl -s https://ercan-atak.de/robots.txt`; count `lens` in `sitemap-0.xml`), so do that before restating anything here.
- **GEO writing (per-post, not scaffolding)**: answer the query in the first ~200 words, add stats/quotes/cited sources (measurable +25–28% AI-citation lift), clean `<h2>` structure, "last updated" on refresh.
- **Google Search Console**: property `ercan-atak.de` (Domain type) verified 2026-08-08 via DNS TXT (`google-site-verification=…` on the apex, added through Cloudflare); sitemap-index.xml submitted same day. This is the instrument for SEO performance (impressions/queries/position) — GoatCounter only shows referrer clicks. Access: user's Google account at search.google.com/search-console.
- **Gotcha — `og:image` must be ABSOLUTE, and the bug lives per-LAYOUT.** Every layout that passes `ogImage` to `BaseLayout` must resolve it against `Astro.site` first — a root-relative path renders as `content="/assets/…"`, which OG scrapers (Slack/X/WhatsApp) silently ignore. Bit TWICE: the museum post 2026-08-09 (`BlogPostLayout`, fixed 48fbdb1) and then the SAME bug sat unfixed in `ProjectPageLayout` until 2026-08-21 (`d466293`) — all seven `/work` pages shipped broken link previews for two weeks after the blog fix was documented here. Both layouts now do `new URL(src, Astro.site).href`. If you add a layout that emits `ogImage`, absolutize there too — and verify from outside: `curl -s <live-url> | grep -o 'og:image" content="[^"]*'`. Note blog `mainImage` is not meta-only: it renders as a visible hero in the post AND on the blog-index featured card — don't repeat it inline in the body.
- **Blog screenshots recipe**: capture with the one-off Playwright pattern (scratchpad `npm i playwright --no-save`; if it demands a browser version the cache lacks, pass `executablePath` to a cached `~/.cache/ms-playwright/chromium-*/chrome-linux64/chrome`), then sharp → WebP q82 ≤1600px into `public/assets/blog/`, embed via plain markdown `![]()`.
- **Hand-drawn covers (used twice on 2026-10-19: `coldstart-modules.webp`, `kiezbrief-quota.webp` — same skeleton, different data block)**: when no screenshot is safe to publish (a dashboard would show the account), draw the cover as an SVG from a small generator script — 1600×900, palette tokens from `tailwind.config.ts`, mono labels at 13px / `letter-spacing 3`, Space Grotesk 700 for the big numbers, the `36/36` safelight wink in the corner — then render it through headless Chromium with the site's own fonts (`@font-face` rules pointing at `file:///…/node_modules/@fontsource/<family>/files/*-latin-{400,700}-normal.woff2`, `await document.fonts.ready`), screenshot the `<svg>` at 2×, sharp → WebP q82 at 1600px. **Ship the raster, not the SVG** — OG scrapers ignore SVG and the hero and social card share one `mainImage`. Look at a PNG preview before wiring it: the first version's "thousand files" field was a 4px-square strip that read as a line. **A cover shows on `/blog` ONLY on the featured card**: `Blog.astro` picks `posts.find(p => p.data.featured)`, not the newest post, and as of 2026-10-19 no post carries `featured: true` — so covers appear on the post page and in link previews only, until a post is flagged.
- **Posts about a live app leave out what fingerprints it** (Ercan's explicit ask on the cold-start post, 2026-10-19: "dont give too much info for hackers"). The mechanism and the measurements are the story; the deployment region, runtime and dependency versions, exact auth/JWT packages, env var names, API route paths, error-tracker project labels and monitoring vendors are not. Extend the pre-push grep of the built HTML to those strings (region ids, `Node NN`, `^N.` versions, `SENTRY_`, `MONGODB_URI`, route names) on top of the client-PII list, and ask the recon agent to put versions in DO NOT PUBLISH, not in the facts.
- **Gotcha — blog `[slug]` MUST prod-filter drafts.** `src/pages/blog/[slug].astro` `getStaticPaths` uses `getAllBlogPosts()` (prod-filters `draft: true`), NOT raw `getCollection('blog')` — the raw version built draft detail pages that were publicly reachable in prod (the index list already hid them, so it was invisible until a real draft existed). Same convention as `/work [slug]`.

## Cross-posting (dev.to)

First mirror platform went live 2026-08-19 (astro-migration post, article id `4429475`). Account username is **`atakee`** (not atakee72); API key in `.env.local` as `DEVTO_API_KEY` (never committed; becomes a GitHub secret only if the deferred scheduler extension is built).

- **Flow**: prepare a markdown variant of the post — dev.to frontmatter (`canonical_url` = the live post URL **with trailing slash, mandatory on every cross-post**; `published: false`; max 4 tags), internal links converted to absolute URLs, an "Originally published on…" line up top, one closing pointer back to the site. POST it as `body_markdown` to `https://dev.to/api/articles` (header `api-key`), review the draft in the dev.to dashboard, then publish.
- **Gotcha — frontmatter beats the API**: when `body_markdown` carries frontmatter, it overrides API attributes. `PUT {"article": {"published": true}}` silently does nothing while the document still says `published: false` — flip it in the body and PUT the whole body.
- **Curation is opt-in per post**: only technical pieces; personal/art posts stay home. Aggregators (HN, Reddit, daily.dev via RSS) are deliberately manual — automated submissions get accounts flagged.
- **Timing**: publish 14:00–16:00 CEST (Europe afternoon + US East morning) — dev.to weighs early engagement.
- **Scheduler verdict (2026-08-28, 9 days after the first post): stays unbuilt.** The astro-migration post did 14 views / 0 reactions on dev.to and ~zero referral traffic to the site — normal for a zero-follower account, but no case for automation. The manifest-driven design (`crossposts.json` of article id + date, second Actions cron at 12:30 UTC, key as repo secret) is kept here as the blueprint; revisit after 2–3 more technical cross-posts if views reach the hundreds. Stats pull: `GET https://dev.to/api/articles/me` with the `api-key` header — dev.to 403s Python-urllib's default UA ("Forbidden Bots"), set any custom `User-Agent`; curl passes as-is.

## Testing
No tests configured. The build pipeline runs `astro check` (covers type errors across `.astro`, `.svelte`, `.ts`) before producing output.

## Secret scanning (gitleaks)

Two layers, both run automatically:

- **Pre-commit hook** (`.husky/pre-commit`) — scans staged diffs via `gitleaks protect --staged`. Warns instead of blocking if gitleaks isn't installed locally, so collaborators without it can still commit (CI is the safety net).
- **GitHub Actions** (`.github/workflows/gitleaks.yml`) — runs `gitleaks-action@v2` on every push to `main` and every PR. Scans full history (`fetch-depth: 0`). Free for public repos.

`.gitleaksignore` (empty by default) accepts entries like `<commit-sha>:<file>:<rule-id>:<line>` for explicitly allowlisted historical findings.

Install gitleaks locally (WSL/Linux):
```bash
mkdir -p ~/.local/bin
curl -sSfL https://github.com/gitleaks/gitleaks/releases/latest/download/gitleaks_*_linux_x64.tar.gz \
  | tar -xz -C ~/.local/bin gitleaks
chmod +x ~/.local/bin/gitleaks
```

Or just download from https://github.com/gitleaks/gitleaks/releases/latest and drop into `~/.local/bin/`. The hook's lookup order is PATH → `~/.local/bin/` → `/usr/local/bin/` → `/opt/homebrew/bin/`.

If you ever need to bypass the hook (rare — usually means rotating the secret instead): `git commit --no-verify` skips pre-commit. **CI still catches it on push, so don't `--no-verify` without a follow-up plan.**

## Homepage composition (curated caps)

The homepage (`src/pages/index.astro`) deliberately caps each section to keep the page from growing unboundedly as content lands:

- **Contact sheet** (`ContactSheet.astro`) — **hardcoded 9 cells** in `src/data/contactSheet.ts`. Curated highlight area, not a feed. Current composition: 3 photo + 2 paint (both showing album covers) + 3 code + 1 link (website-museum tile). Photo cells take `slug: '<roll>'`, paint cells take `album: '<slug>'` (or `painting: '<id>'` for a single work) — all auto-resolve cover images and add lightbox CTAs.
- **Blog** — capped at **5 most recent** posts (`BLOG_HOME_CAP` in `index.astro`; lowered from 6 on 2026-11-16 to mirror the work section: the newest post is a wide lead card via `md:col-span-2` in `Blog.astro`, and the grid is `items-start` so cards keep their natural, uneven heights — descriptions are already `line-clamp-3`, which keeps the spread small. `/blog` itself is unchanged). Overflow goes to `/blog/index.astro`. Signpost link "see all entries →" appears in the section header only when there's actual overflow (`hasMore` prop).
- **Work** — capped at **5** projects (`HOME_CAP` in `ExifWork.astro`; lowered from 6 on 2026-11-16 — with the featured card spanning two columns the `lg` grid fills cleanly at 2, 5 or 8 cards, a sixth sat alone in its own row). Overflow goes to `/work/index.astro`. Same signpost pattern.

### Project order on the homepage and `/work`
Two independent frontmatter levers, both read by `getAllProjects()` in `src/lib/content.ts`:
- **`order`** (optional number, lowest first) — the curated position. Every project currently sets it: mahalle 1 · okay-uebersetzungen 2 · revintage 3 · coachly 4 · dmk-musician 5 · digiscrape 6 · vibes-music-player 7 (swapped 2026-11-16: client work ahead of the personal project). Anything *without* an `order` sorts behind everything that has one, then falls back to featured-first / `publishedAt` desc — so a newly added project lands at the back until you place it deliberately.
- **There are now 7 projects against a 5-card homepage cap, so two always overflow to `/work`** — currently digiscrape and vibes (Ercan chose to leave DigiScrape there rather than drop one of the top five).
- **Card-only short forms**: `cardTitle` and `exif.stackShort` (both optional, schema in `config.ts`, read only by `ProjectCard.astro`) keep one long title or stack line from making a card several lines taller than its neighbours; the case-study page still shows the full `title` and `exif.stack`. Ercan likes the uneven card heights — keep them within about a line of each other, don't equalise them. Inserting a project mid-list means renumbering everything below it (plain `sed -i 's/^order: N$/order: N+1/'`, highest first so numbers don't collide), and it silently pushes the last card off the homepage. Decide which project you're demoting; don't discover it after the fact.
- **`featured`** (boolean) — purely the *visual* flag: `ExifWork.astro` gives it `lg:col-span-2`, i.e. the wide hero card. It also still breaks ties among projects with no `order`. Exactly one project should carry it (currently mahalle).

**To reorder, edit `order` in the frontmatter — don't touch `publishedAt`.** Dates are facts; re-dating a case study to move a card is how a portfolio starts lying about its own timeline. (Added Aug 2026 — before it, `featured` + date was the only lever, which could promote a project to first but never demote one to last.)

`ProjectCard.astro` is shared between the homepage `<ExifWork>` and the `/work` overflow page so the card markup stays DRY.

## Photography & blog pipeline (Sveltia CMS + Cloudinary)

Content lives in `src/content/blog/*.mdx` and `src/content/rolls/*.json`, validated by Zod schemas in `src/content/config.ts`. Photos themselves are stored in Cloudinary. Publishing happens through Sveltia CMS at `/photojockeysblog/` — a static HTML page served from `public/`.

### Env vars
Copy `.env.example` to `.env.local` (gitignored):

- `PUBLIC_CLOUDINARY_CLOUD_NAME` — required for `<CldImage>` and the Sveltia media-library widget.
- `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` — used by `scripts/sync-exif.mjs` at build time to pull EXIF for each photo from Cloudinary's Admin API.

On Vercel, all three must be set on **Production, Preview, and Development** so the build pipeline can fetch EXIF.

### Publishing via Sveltia (primary workflow)

1. Open `https://<your-site>/photojockeysblog/` (also `/photojockeysblog/` in dev at `http://localhost:4321`).
2. First time: click "Sign In with Token". Sveltia opens a dialog linking to GitHub's fine-grained PAT page with the correct scopes pre-selected (repo `atakee72/portfolio-website-astro-v2`, **Contents: Read and write**). Paste the PAT. It's stored in browser localStorage. **Renew every 90 days.**
3. Pick a collection (Blog or Photography Rolls) → click "+ New".
4. Fill the form. For images (mainImage on blog, cover/photos on rolls), click the image field → Cloudinary media library opens inline. Drag-drop JPEGs (web-sized ≤ 2000 px). Sveltia stores just the Cloudinary public_id (e.g. `lens/<slug>/01`).
5. Click **Save & Publish**. Sveltia commits the JSON/MDX to GitHub. Vercel auto-rebuilds. Live in ~2 min.
6. EXIF appears automatically — `scripts/sync-exif.mjs` runs as part of the build, fetches metadata from Cloudinary for any new photos, caches it in `.astro/exif-cache.json` (gitignored), and the rolls helper merges it at render time.

Notes:
- You need to be **logged into cloudinary.com in the same browser session** for the media library to authenticate.
- The MDX body uses a Markdown editor (Sveltia has a WYSIWYG + raw toggle). For JSX components in posts, switch to raw mode.
- "Save (Draft)" commits with `draft: true`. Drafts are filtered out in production but visible in `pnpm dev`.

### Batch upload via script (for rolls > 5 photos)

Sveltia's drag-drop is fine for 1–3 photos but tedious at 20–40. The
`pnpm prep` script handles the bulk path:

```bash
pnpm prep <roll-slug> <folder-of-jpegs> [--force]
# e.g.
pnpm prep tempelhof "/mnt/c/Users/Ercan/Pictures/scans/2026-05"
```

What it does:
1. Reads every JPEG in the folder (top-level only, alphabetical).
2. Resizes each to 2000 px long edge, JPEG q=80, **keeps EXIF** (so
   `sync-exif.mjs` can fetch it from Cloudinary at build time).
3. Uploads to Cloudinary at `lens/<slug>/NN` (zero-padded).
4. Writes `src/content/rolls/<slug>.json` with `draft: true` and
   blank title/location/alts — for Sveltia to fill in.

**Not every roll went through this.** `u-bahn` was uploaded by hand through the Cloudinary widget from Instagram exports: its public IDs are `u-bahn/<instagram-id>_<hash>.webp|jpg` (bare `u-bahn/` folder, not `lens/u-bahn/`, mixed extensions), and sources run **640×427 to 1440×1800** instead of the 2000px `prep` produces. That broke the fixed-size watermark (see the Watermark section) and leaves the 640px frame soft in a full-screen lightbox. Re-running it through `pnpm prep` would fix resolution, naming and folder together — but public IDs change, so `src/content/rolls/u-bahn.json` has to be rewritten in the same pass. **Decided 2026-10-15: leave it.** Only the 640px sources exist, so a re-prep would fix the names but not the soft frame (and Instagram exports carry no EXIF, so captions gain nothing either). Revisit only with better originals; if naming alone ever matters, rename in place via the Cloudinary Admin API (bytes unchanged) and rewrite the JSON — don't re-upload. **Check `cldPath` shape before assuming a roll is prep-normalised.**

Roll `cover` is OPTIONAL (same as painting albums, since 2026-07-18):
cards fall back to the first photo, so the cover is always viewable
inside the roll. Only set `cover` to override. Lightbox images are
letterboxed everywhere (`fitContain` — lens rolls, paints, contact
sheet); keyboard arrow nav fires only in lightboxes that render nav
arrows (rolls/albums yes, contact sheet no — its frames are unrelated).

Then: `git commit && git push` the JSON → refresh Sveltia →
the draft roll appears in the Rolls collection → fill text fields →
Save & Publish.

The script requires `CLOUDINARY_API_KEY` + `CLOUDINARY_API_SECRET` in
`.env.local` (loaded via Node 22's `--env-file` flag). Re-running for
the same slug refuses unless `--force` is passed.

### Manual fallback workflow (still supported)

If Sveltia is unavailable or you prefer terminal:
1. Hand-edit `src/content/blog/<slug>.mdx` or `src/content/rolls/<slug>.json` directly.
2. Upload photos to Cloudinary via dashboard or `cld uploader upload <file> -o public_id=lens/<slug>/01`.
3. Optional: set `slug: '<roll-slug>'` on a matching `contactSheet.ts` photo entry so the homepage cell links to the roll.
4. `git commit && git push`. Vercel deploys.

### Schema sync — important when adding fields

The Sveltia form is defined by `public/photojockeysblog/config.yml`. The Astro validation schema is `src/content/config.ts` (Zod). **When you add or rename a field, you must update both files.** A field present in one but not the other causes either a hidden CMS form (YAML missing) or a build failure (Zod missing).

Why two schemas? `astro-decap-collection` (the codegen that'd remove the duplication) currently demands Astro 6 + Zod 4 and has a packaging bug (its `yaml` dep is listed as devDependency). When it stabilizes for Astro 5, this manual sync can be replaced by codegen. Until then, the duplication tax is ~5 min when a field changes (rare).

### Watermark
`l_text:` overlay defined **once** in `src/lib/cloudinary.ts` (`WATERMARK_OVERLAYS`) and imported by both `CloudPhoto.astro` and `ogImageUrl()` — © ATAK in **Courier** bold, white 70% opacity, bottom-right. **Courier (not JetBrains Mono)** — Cloudinary only supports a fixed set of fonts for text overlays; custom fonts return HTTP 400. To change it, edit that one constant.

- **Sized RELATIVE to the image** (`width: 0.1` + `flags: ['relative']`, offsets `x/y: 0.02`), not in absolute pixels. It was `fontSize: 40` with 32px padding until 2026-08-15, which was fine *only because* every roll went through `pnpm prep` and came out at 2000px — an invariant nobody had written down. The u-bahn roll was uploaded by hand instead (640–1440px sources), and on the 640×427 frame the same stamp covered **6.3% of the width instead of 2.0%** and looked enormous. Absolute units were correct only while the invariant held.
- **The overlay is applied to the ORIGINAL, before any resize**, which is why source size — not delivered size — is what governs its apparent scale.
- `flags: ['relative']` must be `as const` in TypeScript or `astro check` fails with `Type 'string[]' is not assignable to type 'ListableFlags'`.
- Changing it re-renders **every image on the site at once**, old uploads included — the watermark is a delivery-time transform, never baked into the stored file.

### EXIF stripping on delivery
`CloudPhoto.astro` passes `rawTransformations={['fl_strip_profile']}` so every served JPEG has its metadata block stripped — GPS, camera serial, software fingerprints, everything. Captions on the page still read full EXIF because `sync-exif.mjs` pulls it from Cloudinary's stored original via the Admin API (which `fl_strip_profile` doesn't affect). Best of both: rich captions, naked downloads.

This requires `scripts/prep-and-upload.mjs` to call sharp's `.keepMetadata()` during resize — otherwise EXIF is stripped at upload time and the Admin API returns nothing, leaving captions blank.

### Hot-link protection (Cloudinary console)
Setting menu drifts; current path is something like Settings → Security → "Restricted media types" / "Allowed strict referrals". Adding the Vercel domain restricts where image transforms render — but it also breaks Slack/Twitter og:image previews (their crawlers send their own referrer). Two options, decide per account:

- **Open hot-linking** (default for personal portfolios): leave the restriction off. Watermark + 2000 px ceiling are the real defenses.
- **Strict referrer**: add `developer-portefeuille…vercel.app` plus social-crawler referrers (`slackb.com`, `twitter.com`, `x.com`, `linkedin.com`) — list drifts.

### Anti-download chrome
`CloudPhoto.astro` enforces `oncontextmenu="return false"`, `draggable="false"`, and a transparent overlay so the inner `<img>` is never the click target. Theater, not protection — DevTools still wins. Real protection = watermark + web-sized ceiling.

### Sveltia CMS — operational notes
- Version pinned to `@sveltia/cms@0.170.9` in `public/photojockeysblog/index.html`. Bump deliberately after reviewing release notes. (0.160.1→0.170.9 on 2026-07-14: Cloudinary auth was broken upstream before 0.165.2 and 0.170.9 — sveltia-cms issues #781/#823 — plus an XSS fix in 0.167.3.)
- The `/photojockeysblog/` path is intentionally obscure (replaces conventional `/admin/`) to cut bot probes. **Not** listed in `robots.txt` — the page itself emits `<meta name="robots" content="noindex,nofollow,noarchive">` instead.
- Real security still comes from the PAT, not URL obscurity.
- Cloudinary `api_key` is exposed in `config.yml` by design — per Decap CMS docs it's safe to publish. Only `api_secret` (used by `sync-exif.mjs` server-side) must stay private.

## Paintings pipeline (albums)

**One JSON per album** — same shape as photography rolls: `src/content/paintings/<album-slug>.json` holds album metadata (title, years, dimensions, description; `cover` is an OPTIONAL override — the album card defaults to the first painting's image so the cover is always viewable inside the album; an explicit cover that ISN'T one of the catalogued paintings is prepended as a display-only cover cell on `/paints/<album>` — labelled `cover`, no detail page, opens the lightbox — so a Sveltia-picked standalone cover is never lost. Rolls behave the same way (`/lens/<slug>` merges a standalone cover into the photo grid).) plus a `paintings` array, one item per work (`id`, title, year, medium, subjects, image, tags). The array order IS the display and prev/next order — curated, reorder by dragging in Sveltia. Zod schema in `config.ts`, Sveltia form in `config.yml` — keep both in sync. Images are Cloudinary `paints/<painting-id>` public IDs, rendered through `CloudPhoto` (watermark + EXIF-strip apply). There is no separate registry file and no `series` field — the album file is the grouping (restructured 2026-07-14; before that, one JSON per painting + `src/data/paintAlbums.ts` registry keyed by `series`).

- **Routes**: `/paints` (album cards) → `/paints/<album>` (gallery + year/subject/medium filters + **in-page lightbox** like lens rolls: arrows swap paintings in the overlay, no navigation; mobile taps go to the detail page) → `/paints/<album>/<painting-id>` (detail permalink; prev/next cycles within the album; frame morphs via `transition:name="painting-frame"`). `<album>` = the JSON filename, `<painting-id>` = the item's `id` field — **never change an `id` after publishing** (breaks URLs, RSS, contact-sheet links).
- **The lightbox wiring script lives ONLY in `EnlargedFrame.astro`** (one delegated `document` handler, `__enlargeWired` guard). Pages must NOT ship their own copy — ContactSheet and lens/[slug] used to, and whichever page loaded first won (the ContactSheet variant had no arrow nav → dead arrows on roll pages after visiting the homepage). Triggers carry `data-enlarge-target` (modal id) + optional `data-permalink` (mobile tap target; external `https?://` permalinks open a new tab). Arrow nav cycles only *visible* triggers (`offsetParent !== null`), so filter strips constrain it. While open, the modal locks background scroll (`overflow:hidden` on `<html>`) — released on close AND on `astro:before-swap`, because CTA links navigate with the modal still open and `<html>` persists across View Transitions (the lock would leak onto the next page).
- **cldPath fields are normalized by a Zod transform** in `config.ts` (rolls + paintings): full Cloudinary delivery URLs and extension-suffixed values are stripped to bare public_ids, then percent-DECODED (folders with spaces arrive as `%20`; without decoding the URL builder double-encodes to `%2520` → Cloudinary 404 — bit the coffee album). Paired with `output_filename_only: false` in the Sveltia config so widget-picked images keep their folder path (filename-only mode silently drops `paints/`/`lens/` folders → 404s — bit us 2026-07-14).
- **Adding paintings — three paths**:
  1. **Sveltia** (Painting Albums collection) — open the album entry, add an item to the Paintings list, pick the image via the Cloudinary widget (works since the 0.170.9 bump; if it fails, suspect Firefox tracking protection). New album = "+ New" in the same collection. Fine for 1–3 works; tedious beyond (list-of-objects field — no bulk multi-select, upstream Sveltia/Decap limitation).
  2. **Bulk script** — `pnpm prep-paints <album-slug> <folder-of-jpegs> [--force]` (`scripts/prep-paints.mjs`, mirror of `pnpm prep`): resizes to 2000 px q=80, uploads to Cloudinary at `paints/<id>`, writes/APPENDS the album JSON (blank titles/years for Sveltia to fill). Painting ids — and their URLs — are **slugified from filenames**, so name files meaningfully before running (`boy with woodcock.jpg` → `paints/boy-with-woodcock`). Unlike `prep`, an existing album is appended to, not refused; `--force` overwrites Cloudinary assets and replaces same-id entries in place.
  3. **Direct** — upload images via Cloudinary console (or API), then edit the album JSON by hand/Claude. The Admin API creds in `.env.local` allow listing/renaming: rename Instagram-noise filenames to clean `paints/<id>` public IDs before writing entries (see git history: `rename-paints.mjs` pattern — signed POST to `/image/rename`).
- Two contact-sheet paint cells show album covers via `album: '<slug>'` (cover resolves with the same first-painting fallback); `painting: '<id>'` still works for single-work cells.

## GitHub profile (atakee72) — companion surface to this site

Overhauled 2026-08-16/17 to mirror the portfolio. Not part of this repo, but future sessions will be asked to keep it in sync.

- **Profile README lives in `atakee72/atakee72`** — edit via `gh api repos/atakee72/atakee72/contents/README.md --method PUT` (base64 + current `sha`). Its "Selected work" table mirrors the case studies here: **when a project ships, renames, or changes links in `src/content/projects/`, update that table too.** Client-work rows (Re:Vintage, DigiScrape, Mahir) link case study/live only — never the repo (private or client-identifying).
- **Platform limits, verified 2026-08-17 — don't re-attempt:** README links can NEVER open in a new tab (GitHub's sanitizer strips `target` from all anchors); profile **pins have no write API** (GraphQL read-only, manual "Customize your pins"); **avatar has no API** (manual upload); `PATCH /user` (bio/website) needs the `user` scope (`gh auth refresh -s user`).
- **State as of 2026-08-17**: pins = portfolio, Mahalle (`mahalle-digital` — renamed from `fullstack-community-webApp-astro---v.3` on 2026-09-09; old URL 301s), museum, vibes, rescue-kit; bootcamp-era repos + Mahalle v1/v2 ancestors + old portfolio + `translation-office-ai-assistant` made **private** (`movie-db`, `Firefox_Deepl_Extension` deliberately kept public for further development); `CODAC-monorepo` (fork, unprivatizable) **deleted 2026-08-19** after rescuing its two unique branches (`ercans-main-branch` — 18 commits ahead of upstream — and `lms-integrated`) into the private repo `codac-bootcamp-work`; lesson: audit ALL fork branches with `compare` `ahead_by` before calling a fork empty, the default branch was clean but the work sat on side branches. Bio + website set; avatar is the **1-bit cyanotype dither** of the headshot (all variants in `C:\Users\atakee\Pictures\avatar-variants\`).
- **Before ever flipping a repo public: gitleaks its FULL history** (`git clone --mirror` + `gitleaks git .`) — the flip exposes every commit, not the tip. Done for vibes (159 commits, clean) before publishing.
- **State as of 2026-10-28**: the Mahalle row's links read **demo · live · case study · code** (the demo is the only link a recruiter can use past the login gate), and the `mahalle-digital` repo's **website field** points at `https://demo.mahalle.digital` (its description already named the demo; the field is the clickable one in the About box). **Pins are repositories, not branches** — the `demo` branch can't be pinned and the repo already is. The Contact section now carries Ercan's positioning line from LinkedIn ("Independent, based in Berlin. I work with small teams and solo founders … deploy on your own infrastructure when data sovereignty matters.") instead of "Open to freelance projects"; the LinkedIn stack sentence was deliberately not mirrored (the intro already covers it in a form the table backs up). If the demo ever goes stale, move the website field back to the live site — a dead link on a pinned repo reads worse than none.
- **Mahalle repo rename: done** (2026-09-09, by Ercan, to `mahalle-digital`). Case-study `links.github`, the profile README table and the local clone's remote all follow it (synced 2026-09-29). If a repo behind a case study is renamed again, those three are the checklist.

## Domain & email

Production: **https://ercan-atak.de** (apex canonical; `www` 308-redirects to apex via `vercel.json`).

- **Registrar:** Porkbun. **DNS host:** Cloudflare (zone, DNS-only / gray cloud — never proxy records that point to Vercel; the two CDNs conflict on TLS). **Hosting:** Vercel (project `developer-portefeuille-of-ercan-atak`).
- **DNS records to know:** `CNAME @ → cname.vercel-dns.com` (Cloudflare flattens at apex), `CNAME www → cname.vercel-dns.com`. Both DNS-only.
- **Email hosting:** mailbox.org (Heinlein Support GmbH, Berlin) on the Standard plan (€3/mo). EU-hosted, no third-country transfer — chosen for DSGVO alignment. One inbox (`atakee@mailbox.org`) receives all domain mail via aliases:
  - `mail@ercan-atak.de` — **canonical public address** (surfaced in About / legal pages / JSON-LD)
  - `contact@ercan-atak.de` — reserved for ReachForm delivery target if switched
  - `info@ercan-atak.de` — backward-compat for old contacts
  - `ercan@`, `press@` — reserved identities
  - No catch-all (spam magnet). All aliases route to the same inbox.
- **Mail DNS records:** MX → `mxext1..4.mailbox.org` (priority 10, all equal); SPF → `v=spf1 include:mailbox.org ~all`; DKIM → 4× `MBO0001..4._domainkey` CNAMEs → `MBO000n._domainkey.mailbox.org.`; DMARC → `v=DMARC1; p=quarantine; rua=mailto:re+zdmsezyyiva@dmarc.postmarkapp.com` (tightened from `p=none` 2026-08-08 after two weeks of clean aggregate reports — all senders were mailbox.org IPs, SPF+DKIM pass; raw reports now go to Postmark's free DMARC digest service, weekly summary to mail@ every Monday).
- **Legacy Cloudflare Email Routing (retired 2026-07-12):** previously forwarded `info@` / `contact@` → `atakee+portfolio@gmail.com`. Retired because Yahoo `p=reject` senders bounced through the forward (Gmail refused the ARC-sealed forward). Rules are still saved in the Cloudflare dashboard but the whole service is *disabled* (`status: unconfigured`) — one-call rollback if ever needed. Do NOT re-enable while mailbox.org MX is live; the two conflict. Decided 2026-08-08: stays disabled indefinitely — a disabled config is harmless and keeps the rollback; the once-planned full deletion is dropped.
- **Form** (`<ReachForm>`) posts to Web3Forms with an inlined per-form `access_key` (see `src/components/ReachForm.svelte` — public by design per Web3Forms docs, gitleaks-ignored). The Web3Forms account still delivers to `atakee+portfolio@gmail.com` (unchanged by the mailbox.org migration). To route form submissions to the new inbox instead, change the delivery target in the Web3Forms dashboard to `contact@ercan-atak.de` — one Gmail filter no longer needed once done.

## Legal & compliance (DSGVO / DDG)

The site is operated from Germany under a real name → triggers Impressumspflicht (DDG, the 2024 successor to TMG) and Datenschutzerklärung (DSGVO). Both pages exist; both are surfaced from the footer alongside the rss link.

- **`/impressum`** — `src/pages/impressum.astro`. § 5 DDG required fields + § 18 (2) MStV + standard liability/copyright boilerplate. Bilingual (DE block, then `<hr>`, then EN block).
- **`/datenschutz`** — `src/pages/datenschutz.astro`. Bilingual, processor-specific (Vercel, Web3Forms, mailbox.org, Cloudinary, GoatCounter). Covers data flows, legal bases (Art. 6 DSGVO), DPF/SCC posture, data-subject rights (Art. 15–22), and right to complain (Art. 77 → BlnBDI Berlin). Section 4 was rewritten 2026-07-12 when the site moved from Cloudflare Email Routing (US) to mailbox.org (Berlin/EU) — the section now describes an EU processor with no Drittstaatentransfer.
- **Address on Impressum** is the user's full street + house number per strict § 5 DDG (`ladungsfähige Anschrift`). Privacy exposure is mitigated three ways: (1) read from `IMPRESSUM_STREET` env var at build time (set in `.env.local` for dev + Vercel dashboard for prod — **never** committed to the public repo); (2) char-code-encoded in `data-c` by `<ObfuscatedText>` so it's not in static HTML either; (3) the whole page is `noindex` + sitemap-excluded + `robots.txt`-disallowed. To change the address: update `IMPRESSUM_STREET` in Vercel dashboard (use UI, not CLI — see [[feedback_vercel_env_rebuild]]) and `.env.local`. Postal code + city (`12049 Berlin`) stay hardcoded in `src/pages/impressum.astro` (not sensitive; already in /datenschutz, DPA references, etc.).
- **Email + address obfuscation (scraper-safety pass)**: `src/components/ObfuscatedEmail.astro` (clickable `<a>` → `mailto:`) and `src/components/ObfuscatedText.astro` (`<span>` for multi-line text). Both encode the prop value as comma-joined char codes in data attributes; the decoder lives as an inline `<script is:inline>` in `BaseLayout.astro` that runs on `astro:page-load`. Defeats bulk regex/curl scrapers — the literal email + street never appear in static HTML. **Use these whenever you'd otherwise write a `mailto:` link or a PII string.** Do NOT add raw email strings back to JSON-LD, OG tags, or content collections. The inline `onclick="return this.dataset.done==='1'"` on `ObfuscatedEmail` is a race-condition guard that will need to migrate to an event listener when CSP is implemented (filed under deferred items).
- **Legal pages are noindex + sitemap-excluded + robots-disallowed** — `/impressum` and `/datenschutz` are `noindex,nofollow,noarchive` via the `BaseLayout` prop; `astro.config.mjs` `sitemap({ filter })` keeps them out of `sitemap-0.xml`; `public/robots.txt` has explicit `Disallow:` entries. Three layers of belt-and-suspenders against well-behaved crawlers.
- **Security headers via `vercel.json`** — sitewide HTTP headers live under the `headers` array in `vercel.json`, not in `BaseLayout` meta tags. Currently set: `Referrer-Policy: strict-origin-when-cross-origin` (strips path from referer sent to third parties like Cloudinary, GoatCounter), `X-Content-Type-Options: nosniff` (blocks MIME-sniffing attacks), `X-Frame-Options: DENY` (blocks all iframe embedding — clickjacking defense; the site never needs to be iframed). `Permissions-Policy` (added 2026-12-23) denies camera, microphone, geolocation, payment and the device-sensor group; **clipboard is deliberately not listed**, because the copy-link buttons on the lens and paints pages use it. When adding more (CSP, Permissions-Policy, etc.), append to the same `headers` block with the same `"source": "/(.*)"` matcher. CSP is deliberately deferred — see [[csp-deferred]] for why and the rough implementation shape when it's time.
- **No cookie banner** — the site is genuinely cookie-free. GoatCounter is the only telemetry, and its cookieless design falls outside § 25 TDDDG: per GoatCounter's own privacy page it holds site name + IP + User-Agent **in memory only, for at most 8 hours**, mapped to a random id, and never writes IP or UA to database or disk. **Do NOT describe this as a "daily-rotating salt"** — that wording (from a 2020 release note) stood on `/datenschutz`, in the GDPR blog post and here until a reader flagged it on 2026-10-19; all three were corrected that day. Source of truth: https://www.goatcounter.com/help/privacy and `/help/sessions`. No visitor-facing page uses LocalStorage or SessionStorage (see the storage note in the theme section — the operator-only CMS tools do, and `/datenschutz` is worded to match). Don't add a banner; it would hurt UX with zero legal upside.
- **Fonts are self-hosted** via `@fontsource/jetbrains-mono` + `@fontsource/space-grotesk` (weights 400 + 700). Imports live at the top of `src/styles/globals.css`. **Do NOT re-introduce `fonts.googleapis.com`** — LG München I 3 O 17493/20 (2022, still cited) treats Google-Fonts-via-CDN as an unconsented IP transfer to the US, and opportunistic claimants still send €100/pageview letters. If you need a new font weight, add another `@fontsource/<family>/<weight>.css` import — never the Google CDN link.
- **Updating the DSE when a processor changes**: edit only `src/pages/datenschutz.astro`. Sections are processor-aligned, so swapping (e.g.) Web3Forms for Resend is one section's edit + the matching EN block. **Describe each processor's mechanism in that processor's own current words** — `curl` its privacy/docs page in the same session and quote it; never from memory or a release note. Then `grep -rni <keyword> src CLAUDE.md README.md public/llms.txt`: the same sentence usually also lives in a blog post and here (the GoatCounter "daily salt" error was copied into all three and survived three months, 2026-07 → 2026-10-19).
- **CMS forms** for Impressum/DSE are not wired in Sveltia. These are rarely-edited code pages, not content; if you do want to manage them via Sveltia later, add a `legal` collection and matching `config.yml` form.

## Analytics

**Provider**: GoatCounter (hosted free tier — AGPL, EU-hosted by maintainer). Privacy-respecting, cookieless, no PII. Account: `atakee@goatcounter.com`, username `contact@ercan-atak.de`.

**Dashboard URLs** (both work, same data):
- `https://atakee.goatcounter.com` — canonical
- `https://stats.ercan-atak.de` — custom-domain alias (CNAME in Cloudflare DNS, gray cloud only)

**Tracking script** lives in `src/layouts/BaseLayout.astro` `<head>`. Two important quirks:

1. **View Transitions compatibility.** Standard GoatCounter snippet only counts on initial page load — Astro's View Transitions don't re-execute scripts on navigation. Solution: set `no_onload: true` on the script and add an `astro:page-load` listener that calls `window.goatcounter.count()`. The listener fires on initial load AND every subsequent navigation, so every page is counted exactly once.
2. **`count.js` is self-hosted at `public/count.js`** (since 2026-12-23; a copy of GoatCounter's current script, ISC licence, loaded as `src="/count.js"`). Before that it came from `gc.zgo.at`, the only place GoatCounter serves it (not from per-customer subdomains). Self-hosting removes the one third-party script on the site and the scanner's "no integrity hash" finding. The pinned `count.v5.js` with a published SRI hash was rejected: it is older and sends screen height and pixel ratio on top of the width. The script finds its endpoint from `data-goatcounter` (still `https://stats.ercan-atak.de/count`). Updates are manual: re-download `https://gc.zgo.at/count.js`, diff, replace.

**Custom domain truth**: per GoatCounter's own UI, the custom domain is **vanity only** — it does NOT bypass ad-blockers (modern blockers fingerprint `count.js` content, not just hostname). The benefit is cosmetic (page source references `stats.ercan-atak.de` instead of `atakee.goatcounter.com`).

**Localhost auto-ignored**: `pnpm dev` traffic doesn't pollute stats by default.

**To change provider or disable**: edit the two `<script>` blocks in `BaseLayout.astro`. No other code references analytics.

**Footer visitor counter** (`src/components/Footer.astro`): fetches `count_unique` from `https://stats.ercan-atak.de/counter/TOTAL.json` eagerly on `astro:page-load` (memoised across navigations), but the **cascade reveal only fires on viewport intersection** — the footer is below the fold on most pages, so animating on page-load would be wasted. The reveal sequence: 600ms dot-beat (`·······` placeholder) → split-flap cascade left-to-right across 7 per-digit slots. **Hover replays the cascade.** **Includes a deliberate `+1337` offset and 7-digit zero-padding** — a '90s hit-counter nostalgia wink, not a metrics bug.

The script uses `AbortController` aborted on `astro:before-swap` to release the IntersectionObserver + hover listener cleanly between View Transition navigations (prevents the listener-leak pattern Astro docs warn about). To change/tune/disable any of this, edit the inline `<script>` at the bottom of `Footer.astro`.

**Live copyright year**: `<span data-year>` is server-rendered with the build-time year as fallback, then overwritten client-side on each `astro:page-load`. Means the year ticks over without requiring a rebuild — Vercel doesn't have to redeploy on Jan 1 for the footer to update.
- **Where things live:**
  - DNS records → **Cloudflare dashboard** (not in source; can be edited via Cloudflare API too — I have MCP access)
  - Mailbox aliases / inbox settings → **mailbox.org admin** at `office.mailbox.org` (not in source; user-only, needs the mailbox.org login)
  - SSL + domain attachment → **Vercel dashboard** or `vercel domains` CLI
  - `www → apex` redirect → `vercel.json` `redirects` rule with `has: host` matcher (source-controlled)
  - Sitemap / canonical URLs / og:url → `astro.config.mjs` `site:` field
  - Surfaced `mail@` mailto in the UI → `About.astro` (under `$ reach`), `impressum.astro`, `datenschutz.astro`, and JSON-LD `Person` schema in `BaseLayout.astro` — always via `<ObfuscatedEmail user="mail" domain="ercan-atak.de" />`, never a raw string
