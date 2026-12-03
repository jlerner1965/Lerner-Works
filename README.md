# Lerner Works — freelance website

Site for **James Lerner · Lerner Works** — web design & marketing for small
businesses in Boulder County. Hand-written static HTML: no build step, no
framework, no JavaScript in the visitor's browser, and no third-party
requests at all.

```
index.html                            home
work/index.html                       /work/ — case study index
work/inside-the-towns/index.html      own project — the town-guide network (19 guides, one domain)
work/townofniwot/index.html           own project — community guide (now redirects)
work/aragocor-minerals/index.html     client project
work/aragocor-internal-system/index.html  client project — the operations system
work/lernerworks/index.html           this site, as a case study
services/index.html                   services, process, guarantee, FAQ
boulder-county-web-design/index.html  primary local-search service page
about/index.html                      who you're hiring, how I work, what I won't do
contact/index.html                    two ways to reach James
assets/site.css                       @font-face, tokens, nav, every component,
                                      the case-study template
assets/fonts/                         self-hosted woff2
assets/brand/                         the logo: lw-logo-source.jpg as supplied,
                                      lw-mark.svg traced from it (see "The logo")
assets/og/                            link-preview cards: card.html template,
                                      render.js, and the rendered PNGs; also
                                      icon.html, the touch icon's source
apple-touch-icon.png                  home-screen icon, rendered by render.js
case-studies/<slug>/                  screenshots used by that case study
case-studies/inside-the-towns/        hub capture + 24 town thumbnails (two now folded)
case-studies/aragocor-internal-system/  rendered launch mock-ups, demo data (see its README)
areas/<town>/index.html               service-area pages — SCAFFOLDED, noindex,
                                      unwritten; see "Service-area pages"
tools/check.js                        PRE-FLIGHT: every file-level check in
                                      one command — run it before a deploy
tools/audit.js                        the browser checks: axe at three widths
                                      and the content-security policy, per page
tools/chrome.js                       single source for the nav and footer
tools/contact.js                      single source for email and booking
tools/set-image-dims.py               writes real image sizes into the HTML
tools/measure.js                      requests / bytes / scripts per page,
                                      and --table emits the markup for them
tools/check-host.js                   proves the site names exactly one host
tools/optimize-images.js              screenshot → JPEG, card thumbnails
vercel.json                           redirects for retired URLs, and the
                                      security headers (see "Headers")
robots.txt · sitemap.xml
```

## Principles the site is built on

These are the things a change should not break, because the site's argument
depends on them.

- **No third-party requests.** No analytics, no font CDN, no embedded
  booking widget. Calendly is a plain link. `tools/measure.js` reports the
  "external" count per page; it must stay 0.
- **No JavaScript for visitors.** The mobile menu is a `<details>` element.
  The only `<script>` elements on the site are JSON-LD structured data — on
  the home page, the Boulder County page, the services page and the five
  case studies — which is
  data, not code. `measure.js` counts scripts; 0. `check.js` fails on any
  `<script>` that is not JSON-LD.
- **No inline styles, and a policy that enforces both.** Every rule is in
  `assets/site.css`; no page carries a `<style>` block or a `style=""`
  attribute (the network diagram's per-town colours are classes for exactly
  this reason). `vercel.json` sends a content-security policy that allows the
  site's own stylesheet, fonts and images and nothing else — no scripts from
  anywhere, no inline styles, no frames, no form posts — so "no third-party
  requests" is enforced by the browser, not just promised. `audit.js` serves
  the site with that policy on and fails on a single violation. See
  "Headers" below before changing it.
- **Prices are quoted, not posted.** Until October 14, 2026 the three tiers
  (Starter, Growth and a monthly Care plan) were posted in full on
  `/services/` and the home page, and this README called that the site's most
  load-bearing claim. James took them off that day. Each project is now quoted
  after the first call, as one fixed price in a one-page written scope, and
  nothing starts until it is agreed. What stays is everything that is true
  without a figure: "fixed price, agreed in writing" in the hero's terms, the
  scope step in the process, the refundable first design, and the Boulder
  County FAQ's answer to "How much does a small-business website cost?", which
  says how the price is set rather than naming one.
  Don't let a figure back in sideways. A "starting at", a `priceRange` in the
  structured data, or one number left on one page reads as *the* price, and
  would be the only one a visitor could find; the comment above the home
  page's JSON-LD says the same. If prices go back up, they go up in full, in a
  section of their own. The tier cards, their inclusions and the
  `.price`/`.tier` styles are in the history: `git log -S tier__fig`.
- **The service area is one list.** Niwot, Boulder, Longmont, Louisville,
  Lafayette, Erie, and the rest of Boulder County — in the footer of every
  page, the About page's prose, the `areaServed` in the structured data and
  the services FAQ. A grep for `Longmont` finds every copy; they all say the
  same five towns or none of them does.
- **No invented proof.** No testimonials, client counts or logo walls.
  Every project carries a label saying what kind of work it was, and unpaid
  work is never dressed as a commission. Outcomes in the "At a glance" strips
  are limited to things that can be counted. The "Counted, not claimed" strip
  under the home-page hero follows the same rule: every figure links to the
  case study that measures it, and none stands alone. "105 towns" is the
  count on Inside the Towns' own About page (19 guides plus 86 town pages) —
  if it changes, the number and the list on `/work/` change the same day.
  (It was "25 live sites" until December 3, 2026: the twenty-two guides, their
  hub, AragoCor and this site. In November the network moved onto one
  domain, insidethetowns.com, and the old guide domains became redirects.) The
  page weight in the strip is the home page's own: `measure.js --table`
  prints the line, so re-measure and paste it whenever the home page or
  anything it loads changes. (It replaced a Lighthouse score for
  TownofNiwot.com that came from a build sandbox, on a domain that now
  redirects, so no visitor could check it.)
- **Fresh figures carry their date.** The Inside the Towns study quotes counts
  from the network's repository and says which commit it read; the AragoCor
  and Niwot studies say when the live site was last checked. When a count
  moves (it did: 23 components became 28 in nine days, then 38, and seven
  guides became twenty-four in three weeks), change the number *and* the
  date, and re-read the "Result" paragraph that explains the difference. Count
  the way the last pass did so the figures stay comparable: places and events
  are the files in each live guide's `places/` and `events/` folders, staging
  excluded; tests are `npm test`'s own total; routes are the page patterns in
  `src/integrations/town-routes.ts` and `src/pages/`, feeds and icons not
  counted. Vercel Web Analytics is on every page of the towns network, but on
  September 29, 2026 it was not switched on in the dashboard for any of the
  original eight projects (the API answered "Web Analytics not found"), and the
  network's own notes say it still has to be enabled by hand on the newer
  ones — which is why that study says traffic is "Not yet measured". It is a
  dashboard click per project; then wait for a period worth quoting.
- **A client's withdrawn claim is withdrawn here too.** AragoCor keeps a
  register of claims it has retracted (`data/technical-values.json` in its
  repository) and its own validator fails on any of them. The October 11, 2026
  pass found this site still quoting two — "96–98% CaCO₃" and one 20–325 mesh
  range across every grade — plus a home-page grid and a five-stage sourcing
  story the client site had dropped on September 25. Re-read the case study
  against the client site, not against the last version of the study.
- **Nothing unfinished ships as a placeholder.** What the site does not have
  yet is said in a plain sentence — "Not yet measured: traffic and newsletter
  signups" on `/work/inside-the-towns/` — rather than shown as a dashed slot
  on a live page. The dashed `.cs-slot` treatment now lives only in the
  unwritten, noindex service-area scaffolds. `check.js` still lists any
  `PLACEHOLDER` mark it finds, so grep before launch.
- **Accessibility is checked, not assumed.** Every page passes axe-core at
  WCAG 2.2 AA at 1280, 860 and 390 px — `node tools/audit.js` is the check,
  and it also runs at 390 px with the mobile menu open, because that is the
  one state a visitor creates. The first run with the menu open caught a bug
  the closed-menu runs had never seen: `.menu__panel a` out-specified
  `.btn--go` and painted the panel's "Book a call" navy on green. It is the
  same trap `.nav__links a:not(.btn)` guards against, and the same fix.

  **An inline link inside a sentence needs a cue that is not colour** (WCAG 1.4.1) — the footer's service-area
  link inherited `.foot a{text-decoration:none}` from the link lists around
  it and put one violation on all ten pages at once. Undecorated is fine in
  a list, where every item is a link and there is nothing to tell apart;
  `.foot p a` is underlined for that reason. Check any new prose link the
  same way. One colour token failed that bar —
  `--slate-2` — and was darkened along its own hue to fix it; it carries a
  comment saying what it was and why it moved. Re-run axe after any colour
  change: that one token was worth 325 violations.
- **Screenshots of other sites** are taken from a local build of that
  site's repository, at 1600×1000 and 390×844 at 2×, and kept under
  `case-studies/<slug>/`. The Niwot shots came from
  `jlerner1965/townofniwot.com` at its launch-readiness commit and are kept as
  the record of the site as it launched — townofniwot.com now redirects
  permanently (308) to insideniwot.com, so they cannot be re-taken from the live domain. Inside the
  Towns screenshots come from a local build of `jlerner1965/insidethetowns`.
- **Numbers on `/work/lernerworks/` are measured.** If you change anything
  that affects page weight, re-run `tools/measure.js` and update the table.

## Shared furniture

`assets/site.css` is the single source of truth for colour, type and every
component. Pages carry no CSS of their own.

The nav and the footer grid are identical across every page except for the
relative prefix (`./`, `../`, `../../`) and the `aria-current` link, and
**`tools/chrome.js` owns them**. The two templates live in that file; it
renders them for each page's depth and section and either checks that every
page carries exactly that markup or rewrites it:

```sh
node tools/chrome.js            # check every page agrees; exits 1 if not
node tools/chrome.js --write    # rewrite the nav and footer grid to match
```

To change the nav or the footer grid: **edit the template in `chrome.js`,
run `--write`, commit.** Do not hand-edit fifteen copies. It found six
drifted footers the first time it ran. What it does not own is the "Next
step" heading and lede above the footer grid — those are written per page on
purpose — and anything inside `<main>`. It does own one line of the `<head>`:
the favicon, because it is drawn from the same logo as the nav (next section).

## The logo

The "LW." monogram — navy serif letters and a green square for the full stop
— was supplied as a 1254 px JPEG on October 11, 2026, kept as
`assets/brand/lw-logo-source.jpg`. `assets/brand/lw-mark.svg` is a trace of
it: one path for the letters, one rounded rect for the square, 1.6 KB, and a
pixel-for-pixel match to the source at 98.6% (the rest is edge
anti-aliasing). It keeps the logo's own colours, `#0D2C43` and `#019673`,
which sit close to `--navy` and `--ever` without being them; a logo keeps its
colours.

It appears in three places, all drawn from that one file:

- **The nav**, beside "Lerner Works", as inline SVG so it costs no request,
  coloured by class in `site.css` because the policy forbids inline styles.
  `chrome.js` reads the path from the SVG when it renders the nav. On a phone
  the tagline beside it breaks at its "·" instead of mid-phrase.
- **The favicon**, the same mark on a white rounded tile, as a `data:` URI in
  every page's `<head>`. `chrome.js` builds it and keeps it identical across
  pages; `check.js` still fails any page whose favicon differs.
- **`/apple-touch-icon.png`**, rendered from `assets/og/icon.html` (below).

To change the logo: replace `lw-mark.svg` with the same viewBox, one
`<path>` and one `<rect>`, then `node tools/chrome.js --write` and re-render
the touch icon. The trace was made with potrace from the source, the green
square removed first and the letters smoothed with a 1.6 px blur before
thresholding, so the curves come out as curves rather than a staircase. The
link-preview cards are on navy, where the navy mark would disappear, so they
keep the typographic "Lerner Works" until there is a reversed version of the
logo.

## Email and the booking link

These two appear throughout all ten public pages. There is no build
step and no includes, so there is no partial to edit — `tools/contact.js` is
the single source instead. The values live in one object at the top of it:

```sh
node tools/contact.js            # check every page agrees; exits 1 if not
node tools/contact.js --write    # rewrite every page to match
```

To change the address or the booking link: **edit `CONTACT` in that
file, run `--write`, commit.** One edit and one command. Do not hand-edit the
pages and hope a grep caught them all — that is the failure this replaces.
`chrome.js` reads the same object, so the nav and footer follow it.

The "Email a brief" button on `/contact/` is a `mailto:` link with a subject
and a five-line body already filled in — no form, no backend, no third-party
request. `contact.js` rewrites the address inside it like any other; the
query string after the address is left alone. Keep the prompts in the body in
step with the numbered list beside the button, which exists for mail clients
that ignore the body.

```sh
node tools/contact.js --check-live   # also confirms the booking link answers 200
```

The booking link is a plain `<a href>` to Calendly, never an embedded widget.
An embed would be a third-party request, and the site makes none.

**The button says "Book a call", with no length in it.** Until October 19,
2026 sixteen CTAs said "Book a 20-minute call" while the Calendly event was,
and is, 30 minutes. The label was brought into line with the booking rather
than the other way round, because the event is Calendly's to rename and the
site cannot wait on it. The prose still says the call takes about twenty
minutes, which is true inside a thirty-minute slot. `CONTACT.booking` points
at `/30min` because that is the URL that answers — `/20min` 404s, re-checked
October 19 — and a dead booking link loses the enquiry outright.

If the event is ever renamed: change that one line, `node tools/contact.js
--write`, `node tools/contact.js --check-live`, commit. It rewrites every
link. Do not put a length back into the button unless the event matches it.

## Before a deploy

Two commands. The first needs nothing installed; the second needs Playwright
and axe-core.

```sh
node tools/check.js                            # everything that can be checked from the files
NODE_PATH=/opt/node22/lib/node_modules node tools/audit.js   # the browser checks
```

`check.js` runs the existing checks (contact details, one host, shared chrome,
image dimensions) and then proves: every internal link and fragment resolves;
one `h1` per page and no skipped heading level; alt text and real dimensions
on every image; a title, description and canonical on every page, titles and
descriptions unique across the indexable pages; every JSON-LD block parses; no
`<script>` that is not JSON-LD and no inline style anywhere; noindex pages
out of the sitemap and every `lastmod` a real, past date. It lists every
`PLACEHOLDER` mark and unwritten scaffold so nothing unfinished ships
unnoticed, and warns on titles and descriptions long enough for a search
result to cut. Exit 1 on any failure.

`audit.js` serves the repository itself with the headers from `vercel.json`
and, for every page in the sitemap: loads it under the real content-security
policy and fails on any violation, console error or failed request; then runs
axe-core at WCAG 2.2 AA at 1280, 860 and 390 px, and once more at 390 with the
mobile menu open. axe is injected over the policy (`bypassCSP`), which is the
only way to run a script on a page that forbids them. It takes about a minute.

```sh
npm install -g playwright axe-core && npx playwright install chromium   # once
```

Both are dev-only. The site itself still has no build step and no packages.

## Open Graph images

Link previews for the five section pages are typographic cards built from
the site's own colour and type, rendered from one template:

```sh
python3 -m http.server 8765 &     # from the repo root
NODE_PATH=/opt/node22/lib/node_modules node assets/og/render.js
```

`assets/og/card.html` takes the eyebrow and title as query parameters;
`render.js` lists the five cards. **If a page's h1 changes, change its
entry in `render.js` and re-render** — a preview that contradicts the page
is worse than a plain one. `card.html` carries `noindex`.

The case studies use their own lead image as the OG image — a real
screenshot of the work beats a generated card.

The same run renders `/apple-touch-icon.png` (180×180) from
`assets/og/icon.html`: the "LW." mark from `assets/brand/lw-mark.svg`, on
white as the logo is supplied, full-bleed and opaque because iOS rounds the
corners itself. `check.js` fails any page whose favicon differs from the rest
or which lacks the touch-icon link. Re-rendering also rewrites the five card
PNGs; if their template has not changed, the new files differ only in text
anti-aliasing, so restore them rather than commit noise.

Playwright is the only thing any of the dev tooling needs (`npx playwright
install chromium`), and it is dev-only — the site itself still has no build
step and no packages.

## Measuring

```sh
python3 -m http.server 8765 &
node tools/measure.js             # table: requests, external, scripts, KB
node tools/measure.js --shots     # also re-takes the lernerworks screenshots
node tools/measure.js --table     # emits the exact markup the case study uses
```

**Use `--table`.** The figures on `/work/lernerworks/` are pasted from it, not
typed. They used to be typed in two places and drifted: the home page is
307.48 KB, which one hand rounded to 306 and the other to 307, and both
readings were defensible enough that the disagreement went unnoticed. One run,
one rounding rule, one paste.

It loads every public page in headless Chromium at 1600 px with a cold
cache and prints what a visitor's browser would fetch. The table on
`/work/lernerworks/` is copied from this output; keep them in step.

**It scrolls each page to the bottom before recording, and that is load
bearing.** Everything below a case study's lead image carries
`loading="lazy"`, and `set-image-dims.py` writes real heights in, so a
browser parked at the top never comes near those files. Nothing in the
markup has to change for this to bite — the pages only have to grow tall
enough — and when it did, four rows silently lost their screenshots and the
strip claiming "in full, images included" became a claim about the first
screen. Waiting on `networkidle` after the scroll is not enough either; it
fires while the lazy fetches are still in flight, which counted one of
AragoCor's two extra images and none of Niwot's three. The script waits for
every `document.images` entry to report `complete`.

A useful property of the result: the "This page" row measures the page the
table lives on, so pasting a new table changes that row. Paste, re-run, and
correct that one figure until it holds still.

## Images

Screenshots only, no stock photography. Two scripts keep them honest:

- `tools/optimize-images.js` re-encodes with the bundled Chromium, so
  nothing needs installing. Captures are converted to JPEG once and the PNGs
  deleted, so the committed JPEGs are the sources. It also regenerates the
  800 px `-thumb.jpg` files the cards use.
- `tools/set-image-dims.py --write` reads every image and writes the real
  pixel dimensions into the `<img>` tags and the `og:image` meta. Those
  attributes are what reserve space before the file downloads. Run it after
  adding or re-exporting any image.

## Fonts

Public Sans and Source Serif 4 are **self-hosted** in `assets/fonts/`. A page
therefore makes zero requests to any other origin — no DNS, no TLS handshake,
and no CSS-then-font request chain. Each page preloads the two latin files
it will certainly need.

Both are variable fonts, so one file covers the whole weight range — hence
one `@font-face` per subset rather than one per weight. Only **latin** and
**latin-ext** are shipped. The `unicode-range` descriptors mean a browser
downloads latin-ext only if a page actually contains one of those
characters, so English copy costs ~76 KB.

Two deliberate limits, both unchanged from what Google Fonts was serving:
no `opsz` axis on Source Serif 4, and no italic files. Neither is a
regression. To update a font, re-download the woff2 from Google Fonts, drop
it in `assets/fonts/` under the same filename, and check the
`unicode-range` in `assets/site.css` still matches Google's CSS.

## Preview locally

Paths between pages are relative, so a plain file open mostly works — but
use a server to get the directory URLs (`/work/`) right:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Adding the next case study

Copy `work/aragocor-minerals/index.html` to `work/<slug>/index.html`, then:

1. Replace the copy. The section order is the template: badge, title and
   one-line summary → "In short" box (`.cs-short`: the problem, what I built,
   what it means for you) → facts panel → lead image → "At a glance" outcomes →
   The situation → Constraints → What I built → Decisions and tradeoffs →
   Result → Where it stands → "What this means for your project" → next
   case study → CTA. The last of those is the `.cs-carry` panel: three things
   the reader's own project would inherit from the decisions above, and one
   link to `/services/`. It is the study's only sales copy; keep it specific
   to that study, never a generic "hire me". Paragraphs whose subject is
   implementation — commands, config, CI, the security policy, test suites —
   go in a `<details class="cs-built">` headed "How it's built" at the end of
   the section they belong to, with no headings inside it, so the story reads
   whole without them.
2. Pick the badge honestly: `badge badge--client` for commissioned work the
   client has approved for publication, plain `badge` with "Own project" for
   something you publish and run yourself. If a case study is ever unpaid work
   done without the business's involvement, it is an "Independent concept",
   says so everywhere it appears, and carries a disclosure `.note`.
3. Update `<title>`, `<meta name="description">`, `<link rel="canonical">`
   and the `og:` / `twitter:` tags. The OG image is the lead image, as an
   absolute URL. Keep the title under about 70 characters and the description
   under about 160; `check.js` warns past that. Update the JSON-LD block in
   the head too — the `Article` (headline, description, image, dates) and the
   last `BreadcrumbList` item — and give `datePublished` the day the study
   first went live.
4. Put images in `case-studies/<slug>/`. Add the lead image to
   `tools/optimize-images.js` to get a `-thumb.jpg` for the cards, run it,
   then `python3 tools/set-image-dims.py --write`. Add `loading="lazy"` to
   everything below the lead image by hand.
5. Add a card to `work/index.html` (a 2×2 grid, `work-grid--2`) and, if it
   belongs among the three on the home page, to the "Selected work" grid on
   `index.html`. Client work goes first. The order today is AragoCor Minerals,
   Inside the Towns, lernerworks.com, TownofNiwot.com, the same on the Work
   page, on the home page (the first three) and in the "Next case study"
   links, which run in a loop back to AragoCor. If the site is live, add its domain to the "All of it is
   live" list under the grid on `/work/` and correct the count in that
   paragraph and in the "10 live sites" figure on the home page.
6. Add a `<url>` entry to `sitemap.xml`. Its `<loc>` must match the page's
   own `<link rel="canonical">` character for character.
7. Re-run `tools/measure.js` and update the table on `/work/lernerworks/`
   if the home page weight changed.
8. `node tools/chrome.js` (the copied page already carries the chrome, so
   this only confirms it), then `node tools/check.js` and `node tools/audit.js`.

No page-specific CSS should be needed; the `.cs-*` classes cover it. The one
exception is `.cs-compare`, the side-by-side before/after pair, which was
removed with the H&M study that was its only user — it is in the history if a
before-and-after case study ever returns.

### Things worth not breaking

- **The measure.** `--measure` in `assets/site.css` holds body copy to
  ~65–75 characters a line. It is set in `ch`, which is the width of "0" —
  much narrower than the average glyph in Public Sans — so the value (54ch)
  was calibrated against rendered text, not derived.
- **Heading levels.** One `h1` per page, `h2` for sections, no skips. The
  bold lead-ins inside "What I built" are `<strong>` inside the paragraph on
  purpose — they read as headings but are not, so the outline stays clean.
- **The hero h1 and the OG card say the same thing.** See Open Graph above.

## How this is published

The site is live at **lernerworks.com** on **Vercel**, deploying from `main`.
Merging to `main` is the deploy; there is no build step, so Vercel serves the
files as they are in the repo. `www.lernerworks.com` is the canonical host and
the apex redirects to it.

The Vercel project itself is configured on Vercel, not in this repo. What is
here is `vercel.json`, which holds the redirects for retired URLs and the
response headers (next section). The redirects:

```
/work/hm-mechanical, /work/hm-mechanical/ and below  → /work/  (308)
/concepts/ and everything below it                   → /work/  (308)
/areas, /areas/<town>, /areas/<town>/ and below      → /boulder-county-web-design/  (307, temporary:
                                                        the scaffolds are unwritten; see "Service-area pages")
```

Those were live and the case study was in the sitemap, so removing them
without a redirect would have left 404s for anything already linking to them.
**Add a redirect here whenever a published URL goes away** — that is what the
file is for, and it is the same thing townofniwot.com does now that it points
at Inside Niwot.

One trap, learned by shipping it wrong: **a `:path*` source does not match the
bare trailing slash.** `/work/hm-mechanical/:path*` redirected
`/work/hm-mechanical` but left `/work/hm-mechanical/` returning 404 — and the
trailing-slash form is the one that was in the sitemap, so it was the only one
that actually mattered. List the trailing-slash path explicitly as its own
source. After changing this file, check both forms on the live site rather
than assuming.

### Headers

Every response carries five headers, set in `vercel.json` under
`"source": "/(.*)"`:

```
Content-Security-Policy: default-src 'none'; style-src 'self'; font-src 'self';
                         img-src 'self' data:; form-action 'none';
                         frame-ancestors 'none'; base-uri 'self'; object-src 'none'
X-Content-Type-Options:  nosniff
X-Frame-Options:         DENY
Referrer-Policy:         strict-origin-when-cross-origin
Permissions-Policy:      camera=(), microphone=(), geolocation=(), payment=(), usb=(), …
```

The policy is the site's constraints written as a rule the browser enforces:
no scripts from anywhere (there are none; JSON-LD blocks are data and are not
subject to `script-src`), no inline styles (there are none — see the
principle above), fonts, styles and images only from this host, plus `data:`
for the SVG favicon. `form-action 'none'` because there is no form; `mailto:`
links are not forms. It is not `'unsafe-inline'` anywhere, and it should not
become so: the day a page needs a `style=""` attribute, the answer is a class
in `site.css`, and `check.js` fails the build until it is one.

**Test it before you ship a change to it.** `node tools/audit.js` reads the
headers from `vercel.json`, serves the site with them, and fails on a single
`securitypolicyviolation`, so a policy that would blank the site cannot get
to `main` unnoticed. It also checks that the stylesheet actually applied,
because a page that fell back to browser defaults would still "load". HSTS
is deliberately not set here: Vercel manages TLS for the domain, and a wrong
`max-age` on a header the browser caches for a year is the one kind of
mistake a deploy cannot take back. Look at the live response headers before
adding one, so it is added rather than duplicated.

The dev-only `assets/og/card.html` carries an inline script for rendering the
link-preview cards. It is `noindex`, it is opened from a local server without
these headers, and the live host would refuse it — which is correct.

**The canonical host is `www.lernerworks.com`.** Every `canonical`, `og:url`,
`og:image`, `twitter:image`, every `<loc>` in `sitemap.xml` and the `Sitemap:`
line in `robots.txt` name it, and the apex 308s to it. They agree character
for character; `tools/check-host.js` proves it.

It went that way round rather than the other because the redirect direction is
**not in this repo**. `vercel.json` carries no host rule — the apex→www 308 is
a Vercel project domain setting. Overriding it here with a `has: host` rule
would fight the domain-level redirect and risk a loop, so the URLs moved to
match the host instead of the other way about. To flip it later, change the
primary domain in Vercel first, then re-run the rewrite.

Internal links are all relative and name no host at all, so the site still
works from a local `python3 -m http.server` and would survive the flip.

## Service-area pages

`areas/boulder/`, `areas/longmont/`, `areas/louisville/`, `areas/lafayette/`
and `areas/erie/` are **scaffolded and unwritten**. Each carries
`noindex,nofollow`, appears in no sitemap, no menu and no link, and shows four
visible `BRIEF SLOT` blocks instead of copy.

They exist because the local-search service sells "service-area pages for the
towns you actually serve".
They are empty because the obvious way to build five of them — one template
with the town name swapped — is a doorway-page pattern, which Google treats as
one, and which would contradict every other claim on this site. Each page has
to say something true about that town that is not true of the other four.

Until one is written, nobody can reach them: `vercel.json` redirects
`/areas`, `/areas/<town>`, `/areas/<town>/` and everything below to
`/boulder-county-web-design/`, temporarily (307), so a guessed URL lands on
the page that does the job today rather than on a page headed "unwritten".
The redirects are temporary on purpose: a 308 would be cached by browsers
and search engines for the day a real page ships at that address.

**To ship one:** fill all four slots with real local copy, delete the
`noindex`, write a real `<title>` and description, **take its redirects out
of `vercel.json`** (both the bare and the trailing-slash form — see the
`:path*` trap under "How this is published"), then add it to `sitemap.xml`,
to the footer's service-area line and to any internal links, and re-run
`node tools/check-host.js` and `node tools/measure.js --table`.
Ship them one at a time; four good pages and one empty one is fine, five
thin ones is not.

## Before launch

- [x] Email and booking link are real on every page.
- [x] No placeholder cards remain anywhere on the site. Inside the Towns
      traffic says "Not yet measured" in plain words until it is.
- [x] Screenshots of this site on `/work/lernerworks/` re-taken against the
      current site (`node tools/measure.js --shots`). Re-take them whenever a
      page they show changes, or the case study argues from a stale picture.
      (`--shots` scrolls back to the top instantly before capturing; the site's
      smooth scrolling once handed it a hero-less home page mid-animation.)
- [x] `node tools/check.js` and `node tools/audit.js` both pass.
- [ ] Confirm `james@lernerworks.com` actually receives mail.
- [x] The booking button and the Calendly event agree: every button says
      "Book a call" and the link points at the 30-minute event that answers.
      Renaming the event to 20 minutes is optional; see "Email and the
      booking link" for what to do if it happens.
- [ ] Every site in the "All of it is live" list on `/work/` re-checked
      December 3, 2026: insidethetowns.com and its nineteen guide sections
      answered 200, the twenty-four former guide domains and townofniwot.com
      answered with permanent redirects. **aragocorminerals.com did not
      answer** — its `www` host had no DNS record (the apex 308s to `www`).
      Kept listed on the owner's call (he is fixing the DNS); confirm it
      answers once that is done. Re-check and re-date whenever a study changes.
- [x] The unwritten `areas/` scaffolds cannot be reached on the live site:
      `vercel.json` sends `/areas`, `/areas/<town>/` and anything below them
      to `/boulder-county-web-design/` with a temporary (307) redirect. After
      the deploy, confirm `curl -I https://www.lernerworks.com/areas/boulder/`
      answers 307, not 200.
- [x] Titles and descriptions fit a search result: no title over 70
      characters, no description over 160. `node tools/check.js` warns on
      either.
- [x] Apex vs `www` settled: everything names `www.lernerworks.com`, the host
      that actually serves. `node tools/check-host.js` re-proves it.
- [x] Inside the Towns screenshots — hub capture and twenty-four town
      thumbnails, from local builds at the network's October 10 commit. See
      `case-studies/inside-the-towns/README.md`.
- [x] Every page passes axe-core at WCAG 2.2 AA, at three widths.
- [ ] Replace the Inside the Towns "Not published here" line with Buttondown
      subscribers and Search Console clicks, each with its date range and
      source. Needs a real reporting period; do not estimate. First enable Web
      Analytics on the network's one live domain in the Vercel dashboard (the
      network added Google Analytics on November 26, 2026; the guides'
      per-domain analytics stopped at their cutover).
- [ ] Run PageSpeed on https://www.lernerworks.com/ after this deploys and, if
      you quote it anywhere, quote it with the date.
