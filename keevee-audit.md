# keevee.ae audit — 2026-12-21

Scope: the live site checked from outside. That covers the homepage at desktop (1366px) and mobile (390px) sizes, the 22 sitemap URLs plus linked pages, robots.txt, sitemap.xml, HTTP headers and JSON-LD.

## What's working
- All 23 sitemap pages return 200, with a unique title and meta description on each.
- HTTP and www both redirect (301) to https://keevee.ae/. HSTS is on, and nosniff, X-Frame-Options, Referrer-Policy and Permissions-Policy are set.
- The homepage has no console errors and no failed requests, and loads to network-idle in about 2.9 s. There is no horizontal overflow on mobile.
- Every image has alt text, every link has a name, and every form field has a label. There's a skip link, and the canonical, OG tags and lang="en-AE" are all set.
- robots.txt allows crawling and points to the sitemap. The JSON-LD parses (Organization, LocalBusiness, Service, OfferCatalog, FAQPage).

## Issues (most important first)

1. **Broken social links on every page (high).** The footer has `href="{{INSTAGRAM}}"` and `href="{{LINKEDIN}}"`. These template placeholders were never filled in, so they resolve to `https://keevee.ae/%7B%7BINSTAGRAM%7D%7D`, which returns 404. There are two of each per page.
   *Fix:* put in the real Instagram and LinkedIn URLs, or remove the links until the accounts exist.

2. **The design QA page is public (medium).** The footer of every page links to `/focus-preview` ("Focus and hover states | Keevee design QA"). It is marked noindex and isn't in the sitemap, but real visitors can still reach it.
   *Fix:* remove it from the footer, and delete it or put it behind auth/preview mode.

3. **The Organization schema has no `sameAs` (medium, SEO/AEO).** The site pitches "get recommended on ChatGPT", but its own entity markup doesn't link to its social or business profiles.
   *Fix:* once #1 is fixed, add `"sameAs": [Instagram, LinkedIn, Google Business Profile URL]` to `#organization`.

4. **The H1 is read twice by screen readers (medium, a11y).** The DOM text of the H1 is "Keevee helps you answer every enquiry in under a minute. Keevee helps you …". The animated word-by-word copy and the full sentence both sit inside the `<h1>`.
   *Fix:* add `aria-hidden="true"` to the animated span, and keep a single sr-only or plain copy as the heading's accessible name.

5. **CSP is report-only (low).** `Content-Security-Policy-Report-Only` is set, but it isn't enforced and has no `report-uri`/`report-to`, so violations go nowhere. It also allows `'unsafe-eval'`.
   *Fix:* add a reporting endpoint, watch it for a week, then switch to an enforced `Content-Security-Policy`. Drop `'unsafe-eval'` if LeadConnector works without it.

6. **The homepage HTML contains 3 NUL bytes (low).** These are probably in an inline asset or script. Browsers tolerate them, but some validators and crawlers don't.
   *Fix:* find them with `grep -P '\x00'` in the build output.

7. **The OG image is hosted on a third party with an auto-generated name (low).** It's `files.leadconnectorhq.com/.../gemini-generated-image-8duiz78duiz78dui.jpeg`.
   *Fix:* host it on keevee.ae (e.g. `/og.jpg`) at 1200×630, so link previews don't depend on the CRM's CDN.

## Not checked
- Booking and WhatsApp flows end to end (I didn't submit any forms).
- Arabic (RTL) pages, Lighthouse or Core Web Vitals scores, and per-page content accuracy.
- Whether the pricing figures (from AED 927/month) and the license numbers are current. These need the owner to confirm.
