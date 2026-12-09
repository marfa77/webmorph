# webmorp.art storefront Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn webmorp.art into a three-shelf storefront: Landing $100/24h, Telegram channel site $200/24h + care, Custom work (individual pricing, support-bot and alumni-network as examples).

**Architecture:** Static HTML at repo root (`index.html`, `channel/`, `support-bot/`, `alumni-network/`, new `landing/`) is copied into `ogkit/public` by `ogkit/scripts/copy-webmorph-assets.mjs` at prebuild and served via rewrites in `ogkit/vercel.json`. No new framework code; edit HTML, routing config, sitemap list and the AEO check.

**Tech Stack:** Static HTML + Tailwind classes already in pages, Vercel config, Node check scripts.

**Spec:** `docs/superpowers/specs/2026-12-09-storefront-design.md`

## Global Constraints

- Prices: Landing **$100 · 24 hours**; Channel → Site **$200 · 24 hours** (RU **~20 000 ₽**), care **~$25–30/mo (~2 500–3 000 ₽/мес)**; Custom — **individual pricing**.
- Keep current visual style: reuse existing section markup/classes; no new fonts, colors, libraries.
- No SVG / code-drawn illustrations, no AI images (existing screenshots/photos only).
- No personal context beyond the existing "I'm Pavel" block.
- Old niche URLs must 301 to `/landing`, never 404.
- Work on branch `storefront-redesign`. No deploy and no push to `main` without Pavel's explicit "да".

## Review Focus

- `/freelancer/` with trailing slash and `/freelancer` both → 301 `/landing` (rewrites for these must be removed, or they win). Test: Task 2 Step 1 config assertion.
- Stray `$280` / `28 000` left in channel guides (`channel/guides/*.html`) or JSON-LD `"price": "280"`. Test: Task 3 Step 1 grep returns nothing.
- Homepage form preselect from `/support-bot` CTA (`/#contact?product=custom` style link) must still work with JS off — field defaults to "Not sure". Test: Task 1 Step 4 manual check.
- Mobile width 375px: three offer cards stack, no horizontal scroll. Test: Task 1 Step 4 browser check.
- AEO check money-page list must not reference deleted niche files, or `check:aeo` fails. Test: Task 4 Step 2.

---

### Task 1: Homepage storefront

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Nav.** Replace items with: `Landing` → `/landing`, `Telegram → Site` → `/channel`, `Custom` → `#custom`, `Work` → `#portfolio`, `Get started` → `#contact`. Remove Support Bot / Alumni Network / How It Works / Reviews / FAQ from top nav (sections stay).
- [ ] **Step 2: Hero + three cards.** H1: "Websites and Telegram tools, done fast." Under it three cards (reuse existing pricing-card markup):
  - Landing — `$100` · `Live in 24 hours` · one-page static site on your domain → `/landing`
  - Telegram channel → Site — `$200` · `Live in 24 hours` · `+ care ~$25–30/mo` · indexed site that syncs from your channel → `/channel`
  - Custom — `Individual pricing` · Telegram bots and services built to your task → `#custom`
- [ ] **Step 3: Sections.** Add `<section id="custom">` after hero: heading "Custom work, any scope", two example cards: Support bot (AI support in Telegram with human escalation; "live on climaporto.pt" link to https://climaporto.pt/; → `/support-bot`) and Alumni network (→ `/alumni-network`). Delete "Built on Tailwind Plus Templates" section, the standalone "One-page business card sites — $100, 24h" and "Telegram channel → website" sections (now covered by cards). Keep Portfolio, Three Steps, Reviews, Care (move under Landing card copy only if it duplicates), I'm Pavel, FAQ. Contact form: add `<select name="product">` with options `Landing $100`, `Telegram → Site $200`, `Custom`, `Not sure` (default). Footer: keep OGKit link; remove it elsewhere. Update JSON-LD `Offer`s to three offers with prices 100, 200 and no price for custom; update `data-llm` sr-only facts accordingly.
- [ ] **Step 4: Verify.** Serve repo root (`npx serve .` via preview) and check at 1280px and 375px: three cards visible above the fold on desktop, stacked on mobile, no horizontal scroll, all nav anchors resolve, `?product=custom` not required for form to submit. `grep -c "Tailwind Plus" index.html` → `0`.
- [ ] **Step 5: Commit** `git add index.html && git commit -m "Homepage: three-shelf storefront (landing, channel site, custom)."`

### Task 2: `/landing` page and niche redirects

**Files:**
- Create: `landing/index.html`
- Delete: `freelancer/`, `small-business/`, `restaurant/`, `startup/`
- Modify: `ogkit/vercel.json` (rewrites ~L79-86, redirects ~L10), `ogkit/scripts/copy-webmorph-assets.mjs:50,76-79`

- [ ] **Step 1: Assertion (fails first).** Run:
  `node -e "const c=require('./ogkit/vercel.json');for(const n of ['freelancer','small-business','restaurant','startup'])for(const s of ['/'+n,'/'+n+'/']){const r=c.redirects.find(x=>x.source===s);if(!r||r.destination!=='/landing'||!r.permanent)throw s;if((c.rewrites||[]).some(x=>x.source===s))throw 'rewrite '+s}console.log('ok')"`
  Expected now: throws `/freelancer`.
- [ ] **Step 2: Build `landing/index.html`** from `small-business/index.html` as base (same head/SEO pattern, canonical `https://www.webmorp.art/landing`): offer "$100 · live in 24 hours · one revision", "Examples by niche" block with four tiles (Freelancer, Small business, Restaurant, Startup) each pointing to a portfolio site from the spec list, Site Care from $100/year as optional add-on, CTA → `/#contact`.
- [ ] **Step 3: Routing.** In `ogkit/vercel.json` remove the 8 niche rewrites, add rewrites `/landing` and `/landing/` → `/ogkit/landing/index.html`, add 8 permanent redirects to `/landing`. In `copy-webmorph-assets.mjs` replace the four niche names with `landing` in the copy list and sitemap routes (`/landing`, priority `0.9`). Delete the four niche folders.
- [ ] **Step 4: Run Step 1 command.** Expected: `ok`.
- [ ] **Step 5: Commit** `git commit -am "Add /landing; redirect niche pages to it." ` (plus `git add landing` and `git rm -r` of niche dirs).

### Task 3: Channel price $200 / 24h

**Files:**
- Modify: `channel/index.html`, `channel/ru/index.html`, `channel/guides/kak-sdelat-sait-iz-telegram-kanala.html`, `channel/guides/sait-iz-telegram-vs-bot.html`, any other match of the grep below

- [ ] **Step 1: Check (fails first).** `grep -rnE '\$280|"280"|28[  ]000' channel index.html llms.txt README.md` → currently many lines.
- [ ] **Step 2: Replace** `$280` → `$200`, `"price": "280"` → `"price": "200"`, `~28 000 ₽` → `~20 000 ₽`. Where launch timing is stated, set "live in 24 hours" / "запуск за 24 часа". Keep care wording ~$25–30/mo.
- [ ] **Step 3: Run Step 1 grep.** Expected: no output.
- [ ] **Step 4: Commit** `git commit -am "Channel → Site: $200, live in 24 hours."`

### Task 4: Custom-work framing on example pages + machine-readable files

**Files:**
- Modify: `support-bot/index.html`, `support-bot/ru/index.html`, `alumni-network/index.html`, `llms.txt`, `README.md`, `scripts/check-aeo-parity.mjs:42-49`

- [ ] **Step 1: Example banner.** At top of each example page: EN "Example of custom work — we build it around your task. Pricing is individual." RU "Пример решения под заказ — соберём под вашу задачу. Цена индивидуальная." On support-bot pages add "Live example: climaporto.pt" link. Replace any fixed price in these pages with individual pricing; CTA → `/#contact`.
- [ ] **Step 2: AEO check.** In `MONEY_PAGES` replace four niche entries with `landing/index.html`. Run `npm run check:aeo` → expected all `OK`, exit 0.
- [ ] **Step 3: llms.txt + README.** Rewrite offer sections to three shelves with the Global Constraints prices; canonical pages table: `/`, `/landing`, `/channel`, `/channel/ru`, `/support-bot`, `/alumni-network` (as custom examples); drop niche rows; OGKit stays as "separate product" line. Rerun `npm run check:aeo` → exit 0.
- [ ] **Step 4: Full checks.** `cd ogkit && npm run prebuild && npm run seo:check` → exit 0; `grep -c landing public/website-sitemap.xml` ≥ 1 and `grep -c freelancer public/website-sitemap.xml` = 0.
- [ ] **Step 5: Commit** `git commit -am "Frame support-bot and alumni as custom examples; update llms.txt, README, AEO check."`

### Task 5: Review and hand-off (no deploy)

- [ ] Preview all pages locally, screenshot homepage desktop + mobile for Pavel.
- [ ] Stop. Ask Pavel for "да" before push/deploy.
