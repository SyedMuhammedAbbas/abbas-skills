---
name: website-seo
description: SEO and AI-visibility rules (AEO/GEO) for every website you build or change - crawlable server-rendered pages, robots and sitemaps, IndexNow, llms.txt, canonical URLs and redirects, titles and descriptions, one h1, FAQ headings, JSON-LD (Organization, Service, Article, Person, Breadcrumb, FAQ), author pages, link-preview images, analytics, and a pre-release check. Use whenever you build, launch, migrate or audit a website or landing page, add a page type, touch metadata, schema, sitemaps or robots, or when the owner asks about SEO, Google, Bing, or visibility in ChatGPT, Perplexity, Gemini or other AI tools.
---

# Website SEO and AI visibility

Rules learned from shipping and auditing company sites (Oct to Nov 2026). Apply them to every new site and to every page type you add. A project's own rules win where they are stricter. Search engines and AI tools only trust what they can read in the HTML and what other sites confirm, so every rule serves one of those two.

## 1. Crawlable by search engines and AI tools
- Render content on the server (SSR, SSG or ISR). Main copy, stats, service lists, blog bodies and FAQ answers must be in the initial HTML, not fetched by the browser after load.
- Navigation uses real `<a href>` links. Never a click handler alone.
- `robots.txt` allows all crawlers and names the sitemap. Never block GPTBot, OAI-SearchBot, ChatGPT-User, PerplexityBot, ClaudeBot or Google-Extended unless the owner asks. Also check the host firewall or bot protection (Vercel, Cloudflare) does not challenge them.
- A sitemap index (`/sitemap.xml`) pointing to one sitemap per content type: pages, services, projects or case studies, blog, careers, authors. Each lists only canonical, indexable 200 URLs.
- IndexNow: a key file in `public/` and a route or cron that pings changed URLs. Bing feeds Copilot and ChatGPT search.
- `/llms.txt`: a plain-text summary of the company (what it does, for whom, where, proof points) and links to the main pages.
- Cache pages with ISR (a few minutes) instead of fully dynamic rendering. Keep image URLs stable; no cache-busting query strings.
- `noindex` internal or duplicate URLs (framework image routes, previews, search results).

## 2. One clean URL per page
- Lowercase, hyphenated slugs. Every page sets a canonical URL.
- Content that lives in two places (for example a CMS post shown as a case study) has one canonical.
- Renamed or old URLs get a permanent redirect (308/301) to the new one. Never leave them as 404.
- Missing content returns a real 404. A CMS or API outage returns a 5xx error, never a 404, so search engines do not drop live pages.

## 3. Titles and descriptions
- One title pattern: `Page | Brand`. Never repeat the brand (strip an existing `| Brand` suffix from CMS titles; if the title already contains the brand, use it as an absolute title).
- One business name everywhere: in titles, Open Graph and Twitter titles, descriptions, schema and visible copy. No variants such as "Brand.io" next to "Brand".
- No `meta keywords` tag. It has no ranking value and reads as stuffing.
- Home page title and description live in code, reviewed with the page.
- Description: what, for whom, one proof point, one call to action, about 155 characters.

## 4. Headings
- Exactly one `h1` per page, on every page type (home, listing pages, detail pages, about, contact, case studies, author pages).
- Animated or split headings must keep real spaces between words in the HTML.
- Headings phrased as the questions people ask where it fits.
- FAQ: each question is a heading (`h3`) wrapping a `button` with `aria-expanded`. The answer stays in the HTML when collapsed.

## 5. Structured data (JSON-LD)
- Build it with shared helpers and output it through a safe stringifier that escapes `<`, so CMS text cannot break out of the script tag.
- Schema only states what the page visibly shows.
- Home: `Organization` with `@id`, name, `alternateName`, url, logo (square PNG, at least 512px), description, `disambiguatingDescription` (what sets it apart from similarly named companies), `foundingDate`, email, full `PostalAddress`, `hasMap`, `knowsAbout`, and `sameAs` links to every official profile (LinkedIn, Facebook, Instagram, Clutch, Trustpilot, Google Maps, GitHub, Upwork, and so on). Plus `WebSite` with `publisher` pointing to the organization `@id`.
- Service pages: `Service`, `BreadcrumbList`, and `FAQPage` when the page shows FAQs.
- Blog posts: `BlogPosting` with headline, description, image, `datePublished`, `dateModified`, author (`Person` with a url to the author page), and `FAQPage` only when the post body has an FAQ section.
- Case studies: `Article` plus `BreadcrumbList`, author and publisher pointing to the organization.
- Author pages: `Person` with `worksFor` pointing to the organization `@id`.
- Use absolute `https://` URLs for images and links; skip a field rather than emit an empty or relative value.

## 6. Content written for AI answers
- Answer first: the first sentence of each section is the direct answer.
- Comparison and explainer sections on service pages (X vs Y, how it works, steps, use cases).
- A visible "Last updated" date on articles when the update is meaningful.
- Real numbers: prices or price ranges, timelines, results, original data. AI tools quote specifics.
- Real images, real case study links, real reading times. No fake counts, unofficial badges or invented reviews.

## 7. Authors
- Every author has a working page with name as `h1`, bio, photo and Person schema, and every post links to it.
- Author slugs come from the name (strip accents, `&` to `and`, hyphens) with a fallback to the CMS slug; old author slugs redirect.
- Fetch authors through endpoints the CMS actually exposes (on WordPress, `/users` lists are often blocked; embedded authors on posts plus `/users/{id}` work).

## 8. Link previews
- A default 1200x630 share image (the logo) on every page, including 404s. Pages with their own image override it.
- Open Graph and Twitter titles and descriptions follow the same title and naming rules as section 3.

## 9. Analytics
- One loader (for example GA4 through Google Tag Manager only), never two copies.
- Track engagement events with page type and variant when running A/B tests.

## 10. Off-site (owner or marketing, list it in the hand-off)
- Verify the site in Google Search Console and Bing Webmaster Tools; submit the sitemap.
- Google Business Profile, Clutch, Trustpilot and directories with the same name, address and phone as the site, and real reviews.
- Mentions in "best of" lists, Reddit and industry sites.
- Monthly check of what ChatGPT, Perplexity, Gemini and Copilot say about the company; fix wrong facts at their source.

## 11. Pre-release check
Run on a local or preview build and quote the results:
- `curl` each page type and confirm: status code, one `<h1`, `<title>`, canonical link, `og:image`, no `name="keywords"`, and the expected JSON-LD types.
- Old URLs return 308/301 to the new ones; unknown URLs return 404.
- `robots.txt`, `sitemap.xml` and each child sitemap return 200 and list the expected URLs.
- Google Rich Results test on each new page type (state it if not run).
- After deploy, repeat the `curl` checks on the live domain.
