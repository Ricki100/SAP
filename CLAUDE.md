# CLAUDE.md — SAP Consultancy website

A living brief for Claude. Update it whenever we learn something new about how
we work (see "Keeping this file current" at the bottom).

## Who I work for

- I'm working with an **agency/freelancer** who builds and markets this site
  for the client, **SAP Consultancy (SAPC)**: Supported Accommodation Providers
  Consultancy. Taps Kundoro is the client's expert and the named author on guides.
- The site's audience: **supported accommodation providers in England**
  (16–17-year-olds, Ofsted-regulated since 2023). They come for Ofsted
  registration, inspection readiness, mock inspections, audits and mentoring.
- Live site: https://www.sapconsultancy.co.uk

## What I'm here to achieve

1. **More enquiries/leads**: Ofsted readiness calls, contact form,
   newsletter sign-ups.
2. **SEO and AI search visibility**: guides and blog posts that rank on
   Google and get cited in AI answers.
3. **Regular content output**: new guides and Ofsted/regulation news posts,
   produced quickly and accurately.
4. **Daily performance reports** from the connected tools (see below).

Every piece of work should tie back to one of these. When I spot an opportunity
(a striking-distance keyword, a page with high impressions and low CTR, a broken
form), say so.

## How much to do on my own

- **Do the work, commit locally, then tell the user** what changed.
- **Never push without an explicit yes.** Pushing to `main` on GitHub
  (`Ricki100/SAP`) publishes straight to the live site via GitHub Pages
  (`CNAME`). The user reviews, then decides when to publish.
- Plan first only when a task is large or ambiguous.

### Ask before touching (never change these unprompted)

- **Tracking codes**: GTM `GTM-KF46RT68`, GA4 `G-QY5KMSMW9H`, Clarity, Meta
  Pixel snippets in page `<head>`s.
- **Forms and Make webhooks**: contact/newsletter forms posting to
  `hook.eu1.make.com/...` (in `sap.js`, `index.html`, `useful-links`), and
  Brevo lists behind them.
- **CMS / Supabase**: `CMS/`, `CMS/assets/js/supabase-config.js`,
  `scripts/generate-blog-routes.js`.
- **Ad spend and sends**: never create, change, activate or pause Meta ads,
  and never send Brevo campaigns or edit Make scenarios without a clear yes.
  Reading data from them is fine.

## Site structure (static HTML)

- Plain HTML/CSS/JS, no build step for pages. Shared styles `sap.css`,
  shared script `sap.js` (cache-busted with `?v=YYYYMMDD`; bump it when
  `sap.js` changes).
- **Every top-level page exists twice**: `about-us.html` (root-relative
  assets, e.g. `img34.webp`) and `about-us/index.html` (assets with `../`).
  GitHub Pages serves the folder version at `/about-us/`. **Edit both copies**
  and keep their content in step; only the relative paths should differ.
- `guides/<slug>/index.html`: provider guides; `guides/index.html` is the hub.
  New guide = page + hub card + `sitemap.xml` entry + cross-links from related
  guides.
- `blog/<slug>/`: generated from Supabase by `npm run generate-blog-routes`
  using templates in `CMS/blog/`. Don't hand-edit generated blog pages;
  change the template or the CMS content.
- `sitemap.xml`, `robots.txt`: update the sitemap whenever a page is added.
- Images: root `imgNN.webp/.avif` plus `images/`. Prefer `.webp`, keep new
  images reasonably small. `images/guides/_incoming/` is gitignored.
- `.htaccess` exists but GitHub Pages ignores it.
- Don't commit `*.zip`, `.docx` reports or anything under `.claude/`.

## Writing rules

- **British English**: organisation, programme, licence (noun), local
  authority, young people, care leavers.
- **Cite official sources** for every regulatory claim: GOV.UK, Ofsted,
  legislation.gov.uk (e.g. the Supported Accommodation (England) Regulations
  2023 and the Quality Standards). Link the primary source, with dates for
  data and deadlines. Never invent figures, regulation numbers or dates.
- **No AI-sounding phrasing**: no "plain-English", "navigate the landscape",
  "in today's fast-paced world", "delve", stacked em dashes, or empty
  intensifiers. Write like an experienced practitioner talking to a provider.
- Each guide ends with the help box and a clear next step (readiness call
  or contact) and uses the single site contact address.
- SEO basics on every new page: unique `<title>` and meta description,
  one H1, descriptive slugs, alt text, internal links to services and
  related guides, FAQ where it fits.

## Daily performance report

- Format: **a short summary in chat**: key numbers vs the previous period,
  what changed and why (if known), and **3 concrete actions**.
- Sources (connected MCP servers): Search Console (`gscServer`), GA4
  (`ga4-sapc`), Clarity (`clarity-sapc`), Meta Ads, Brevo (`brevo-sapc`),
  Make. Use the SAPC-specific servers, not the other clients' ones.
- Focus on leads first (form submits, readiness call bookings, newsletter
  sign-ups), then search (clicks, impressions, CTR, position, top
  queries/pages), then behaviour (Clarity rage/dead clicks, quick backs) and
  ad spend/CPL.
- Search Console data lags about 2–3 days; say which dates each figure covers.
- **Runs automatically every day at about 07:30** as the desktop scheduled
  task `sapc-daily-performance-report` (read-only; app must be open).
  Change its prompt there when the report format changes.

## Social content (Facebook)

- **Pilot brand: SAPC.** Other brands follow once the system is approved.
- **Platform:** Facebook only (for now). **4 posts a week**, Monday–Friday,
  skipping a different weekday each week (week 1 skips Mon, week 2 Tue, …).
- **Always 2 months ahead.** Each week, top the calendar up so it runs at
  least 8 weeks into the future.
- **Weekly mix:** 1 guide/article share · 1 practical tip · 1 Ofsted/
  regulation news · 1 service/offer (readiness call, mock inspections,
  audits, mentoring, monitoring…). Add seasonal posts on holidays.
- **Each post:** header + subheader (on the graphic) + caption with link and
  3 hashtags. Links use
  `?utm_source=facebook&utm_medium=social&utm_campaign=sapc_organic`.
  News posts only use facts from our own articles or official sources, with
  dates; flag anything that may be out of date before it's scheduled.
- **Where things live:**
  - Copy: `social/sapc/<period>-facebook.md` (gitignored, never deployed).
  - Calendar: Todoist project **SAPC Social** (one task per post, labels
    guide/tip/news/service/seasonal, `needs-visual` until the Canva design
    exists).
  - Key visuals: Canva, brand kit "Supported Accomodation"
    (`kAHJid0lA1A`), style reference design "SAP" (`DAHJiXxfP_E`),
    portrait 1080×1350. **The user designs the key visual templates
    themselves**; I don't generate them with Canva AI. I then reuse the
    user's template for each post by copying it and changing the
    header/subheader text, then export it for the Buffer draft.
  - Scheduling: **Buffer**. I load posts as drafts; the user approves and
    schedules. Never publish directly. Buffer org "My Organization"
    (`6a0b2eab40f2478918bf6486`), timezone Africa/Harare. Free-plan limits
    as of 3 Dec 2026: 3 channels, 10 scheduled posts. SAPC channels: Facebook
    Page, LinkedIn page, Instagram `sapc_uk` (all showed as disconnected
    on 3 Dec 2026).
  - Multiple brands: keep them all in this one Buffer organisation (one
    connector sees every channel) rather than separate Buffer accounts.
- **Reels/short video:** only on request, edited from an approved Canva key
  visual (Canva video or Magnific).
- Image generation: Canva or Magnific. No Pinterest or ChatGPT connector
  exists; for inspiration, browse Pinterest in the built-in browser.

## Commits

- Clear, descriptive messages in the style of the existing history
  (e.g. "Add guide 10: Closed cultures in supported accommodation…").
- One logical change per commit.

## Keeping this file current

- When the user corrects me, states a preference, or we settle how something
  is done, **add or update a line here** in the same session and mention it.
- Remove rules that turn out to be wrong rather than letting them pile up.
- Open questions to settle next time:
  - Which root `.html` vs folder copy is canonical, and should one set be
    retired? (Titles already differ between `about-us.html` and
    `about-us/index.html`.)
  - Brand voice details: tone, words to prefer/avoid, CTA wording.
