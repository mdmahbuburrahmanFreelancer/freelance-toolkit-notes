# Article SEO checklist (Freelance Toolkit Notes)

Use this for every new article and every update. Folders starting with `_` are not published by GitHub Pages, so this file stays private to the repo. The HTML skeleton is in `article-template.html`.

## Hard rules (never break)
- Only facts checked on the company's own page (pricing page, help centre, terms). Write the check date in the top note.
- No fake reviews, testimonials, star ratings, client stories, or "we tested it for months" claims. Say "we use it" only when it is true (today: GitHub Pages for hosting, Hostinger for the domain/DNS).
- No invented prices, limits, or results. If a number is not on the official page, leave it out or say it is not stated.
- Keep affiliate links exactly as issued, with `rel="sponsored nofollow"` and the words "(affiliate link)" or "(referral link)" next to them. Keep the disclosure note at the top.
  - Tidio: `https://affiliate.tidio.com/o1b6mox2kiqa`
  - Hostinger: `https://www.hostinger.com?REFERRALCODE=KGGMAHBUBI0N`
- English, natural tone, no emojis, no keyword stuffing.

## Title and meta
- [ ] `<h1>`: focus keyword first, 50-65 characters, one H1 only. A plain modifier is fine (Free Plan, Prices, What to Check), no clickbait.
- [ ] `<title>` = the H1 text. og:title matches.
- [ ] Meta description: 150-160 characters, includes the keyword and a short call to action (Read before you pay / See which one fits / Try it free).

## Intro (100-150 words)
- [ ] Keyword in the first sentence.
- [ ] Order: the reader's problem, where people get confused, what this guide answers, why it can be trusted (checked on the official page, date), soft CTA (affiliate link if the article has one, otherwise "try the setup below").
- [ ] Use `<p class="lede">` for the first one or two sentences.

## Structure
- [ ] H2 for main sections, H3 for sub-sections, no skipped levels.
- [ ] Paragraphs of 2-4 lines. Bullets or numbered steps for lists and processes.
- [ ] Include where it fits: what the tool is and who needs it, free plan, paid plans (table), limits, step-by-step setup, how a freelancer can earn with it, things to check, a short verdict.
- [ ] Soft CTA after major sections (affiliate link once every few sections at most, otherwise an internal link to the next useful guide).

## Keywords
- [ ] Focus term and close variants at roughly 1-1.5% of the words; read it aloud, and if it sounds repetitive, cut.
- [ ] Related terms used naturally (free plan, pricing, limits, upgrade, setup, alternatives, for clients, compare).

## FAQ
- [ ] `<h2>Frequently asked questions</h2>` with 4-6 `<h3>` questions that use keyword variations.
- [ ] Every answer is 1-3 sentences and uses only facts already in the article.
- [ ] The same Q&A is in the FAQPage JSON-LD.

## Links
- [ ] 3-6 internal links to related guides (pricing, proposals, invoices, onboarding, other tools).
- [ ] External links only to official sources, `rel="nofollow"`.

## Schema (in `<head>`)
- [ ] Article (headline, description, datePublished, dateModified, author Mahbubur Rahman, publisher logo).
- [ ] FAQPage (same questions as the page).
- [ ] BreadcrumbList (Guides > section > article).

## Images
- [ ] Only real images (own screenshots or own graphics). No stock photos dressed up as "our test".
- [ ] WebP, descriptive file name (`tidio-free-plan-limits.webp`), width and height set, `loading="lazy"`.
- [ ] Alt text describes the image and includes the keyword when it fits naturally.

## Length and upkeep
- [ ] 1,200-1,800 words of useful content (tables and FAQ count). Longer only if it helps the reader.
- [ ] Byline shows Published and Updated dates and read time (about 230 words per minute).
- [ ] Update `sitemap.xml` lastmod.
- [ ] Re-check prices and limits every 3-6 months and update the dates.
