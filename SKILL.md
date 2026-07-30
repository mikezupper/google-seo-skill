---
name: google-seo-fundamentals
description: Apply Google's official SEO and generative-AI-search (AEO/GEO) guidance when writing, reviewing, or auditing blog posts, articles, or web pages. Covers crawlability and indexing, site/URL structure, content quality and helpfulness, title tags and meta descriptions, image/video optimization, promotion, structured data, and what NOT to bother with (myths and outdated tactics — meta keywords, keyword stuffing, llms.txt, content "chunking"). Use whenever the task involves creating new content intended to rank in Google Search or AI Overviews/AI Mode, or auditing existing content/pages for SEO.
---

# Google SEO Fundamentals

This skill packages Google Search Central's official guidance — the [SEO Starter Guide](references/seo-starter-guide.md) and the [generative AI (AEO/GEO) optimization guide](references/ai-optimization-guide.md) — into an actionable checklist for writing and reviewing content. It reflects Google's own stated position, not third-party SEO folklore: **AEO/GEO is not a separate discipline from SEO.** Google's AI features (AI Overviews, AI Mode) are grounded in the same core ranking and quality systems as classic Search via retrieval-augmented generation (RAG) and query fan-out. Everything below applies to both.

**One core principle underlies all of it:** would a real visitor find this page satisfying, helpful, and trustworthy? If yes, the mechanics below just remove friction between that content and the people searching for it.

## When to apply this skill

- Drafting a new blog post, article, product page, or landing page intended to be discovered via search.
- Reviewing/auditing existing content or a whole site for SEO gaps.
- Choosing a title, meta description, URL slug, or heading structure.
- Deciding whether to invest time in a specific "SEO trick" someone suggested.

## 1. Make sure Google can find and see the content

- Don't assume you need to do anything — check first: search `site:yourdomain.com` (or the target URL) to see if it's already indexed.
- The page must be **crawlable**: don't hide the main content or its supporting CSS/JS from crawlers. Google should see what a real visitor's browser sees. Use Search Console's URL Inspection Tool to verify.
- Google finds new pages mostly through **links** from already-crawled pages. A sitemap helps but isn't a substitute for having something worth linking to.
- If a page should be excluded from search results (drafts, thank-you pages, internal tools), use the appropriate `noindex`/robots mechanism rather than relying on obscurity.
- For JavaScript-rendered sites/frameworks (Astro islands, SPAs, etc.), verify rendered output matches what's server-sent — don't ship content that only appears after client-side JS that a crawler might not execute.

## 2. Structure URLs and site organization sensibly

- **Descriptive URLs** beat opaque IDs: `/blog/sourdough-starter-guide` not `/blog/p?id=48213`. Parts of the URL can render as breadcrumbs in results.
- Group topically related content under shared directories/paths (`/blog/`, `/recipes/`, `/docs/`) — this matters more as a site grows past a few thousand URLs, but it's cheap to do from day one.
- **Avoid duplicate content** — each piece of content should live at one canonical URL. If the same content is reachable at multiple URLs, redirect the non-preferred ones or set `<link rel="canonical">`. Don't panic about this; it's a UX nit, not a spam penalty.

## 3. Write content that's actually worth finding

This is the highest-leverage section — it affects ranking more than any technical fix.

- **Unique point of view, not commodity summary.** A generic "7 tips for X" restates common knowledge anyone (or any LLM) could produce. Google explicitly names this as low-value in the AI-search era. Write from direct experience, testing, or expertise — the "why we did X and what happened" angle beats the "here's a listicle of X" angle.
- **Readable and well organized**: clear paragraphs, logical headings, no filler, no grammar errors.
- **Genuinely your own work** — don't rehash or lightly reword others' content, and if using generative AI to help draft, the output still has to clear the same helpfulness/spam bar as human-written content.
- **Keep it current.** Revisit and update or retire old posts rather than leaving stale info live.
- **Write for how real readers search**, including readers newer to the topic who'd use different words than an expert would — but don't obsess over covering every keyword variant; Google's language matching handles synonyms and related phrasing on its own.
- **Don't let ads/interstitials get in the way** of the content someone came to read.
- **Link out when it adds value**, with descriptive anchor text (never "click here"). Add `nofollow`/`ugc`/`sponsored` on links you don't want to vouch for, especially user-submitted links (comments, forum posts).

## 4. Control how the page appears in results

- **Title tag** (`<title>`): unique per page, clear, concise, accurately describes the page — this is the biggest input to the search-result headline.
- **Meta description**: short, unique per page, one or two sentences hitting the most relevant points — this is what typically becomes the result snippet.
- Both should read like they were written for a human deciding whether to click, not stuffed with keywords.

## 5. Optimize images and video

- Place high-quality, sharp images **near the text they relate to** — proximity is a context signal.
- Write **descriptive `alt` text** on every meaningful image (relationship between image and content, not a keyword dump); use empty `alt=""` for purely decorative images.
- For video: host on a standalone page near relevant text, with descriptive title/description fields (same title-writing rules as pages apply to videos too).

## 6. Promote it (this is still part of SEO)

- Social sharing, community engagement, offline promotion (URL on business cards/materials), newsletters — all legitimate ways to accelerate discovery, which in turn helps crawling via inbound links.
- Word of mouth compounds but takes time and usually follows from genuine community engagement first.
- Don't overdo it — excessive/inauthentic promotion reads as [manipulation of search results](https://developers.google.com/search/docs/essentials/spam-policies) and can backfire.

## 7. Structured data (bonus, not required)

- Valid JSON-LD structured data (`Article`, `BreadcrumbList`, `FAQPage`, `Product`, etc.) makes a page eligible for rich result types (review stars, carousels) — good ROI once the fundamentals above are handled, but it's an enhancement, not a prerequisite for ranking.

## 8. Generative AI search (AI Overviews / AI Mode) specifics

Everything in sections 1–7 already applies — Google is explicit that this is not a separate optimization target. A few additions specific to how RAG/query-fan-out systems consume pages:

- Local business / ecommerce data surfaces in AI answers too — keep Merchant Center feeds and Google Business Profile details current if applicable.
- Track AI-specific visibility via Search Console's **Generative AI performance report**, not third-party tools claiming access to "internal" Google signals (no such tool exists legitimately).
- If relevant to the business, review [agent-friendly site UX](https://web.dev/articles/ai-agent-site-ux) for browser/shopping agents that read the DOM/accessibility tree directly — this is a distinct, smaller concern from ranking in AI Overviews.

## Things to explicitly NOT do (per Google, not "just don't bother")

These are myths/wastes of effort called out directly in the source guides — actively push back if asked to do these:

| Don't bother with | Why |
|---|---|
| Meta keywords tag | Google doesn't use it at all |
| Keyword stuffing | Against spam policies, and reads badly to humans |
| Optimizing keywords in domain/URL path | Near-zero ranking effect beyond breadcrumb display |
| Hitting a minimum/maximum word count | No such ranking factor exists |
| Choosing subdomains vs. subdirectories "for SEO" | Purely a business/maintenance decision, not a ranking one |
| Worrying about heading order/count "for SEO" | Matters for accessibility, not Google ranking |
| Treating E-E-A-T as a ranking factor | It explicitly is not one |
| Creating `llms.txt` or other "AI text files" for Google | Google Search ignores them entirely (harmless to keep for other tools, but does nothing for Google) |
| "Chunking" content into tiny AI-optimized pieces | No such requirement; write for the audience, not the model |
| Rewriting content "for AI systems" specifically | Language understanding already handles synonyms/phrasing variance |
| Chasing inauthentic brand "mentions" across the web | Ranking depends on content quality + spam systems, not mention-farming |
| Adding structured data because "AI needs it" | Not required for AI features; still fine to use for classic rich results |
| Trusting third-party tools that claim "internal Google metrics" | No third party has access to Google's internal ranking/AI systems |

## Self-review checklist (run before calling content "SEO-ready")

- [ ] Content offers a genuine point of view / first-hand experience, not a commodity summary of what's already out there.
- [ ] Title tag: unique, descriptive, human-readable, not keyword-stuffed.
- [ ] Meta description: unique per page, 1–2 sentences, sells the actual content.
- [ ] URL is descriptive (words, not opaque IDs) and lives under a sensible directory.
- [ ] No duplicate/near-duplicate content at a different URL without a canonical or redirect.
- [ ] Headings and paragraphs make the page easy to scan; no walls of text.
- [ ] Every meaningful image has descriptive `alt` text and sits near its relevant text.
- [ ] Internal/external links use descriptive anchor text; untrusted outbound links are annotated (`nofollow`/`ugc`/`sponsored`).
- [ ] Page is crawlable — no critical content hidden behind unexecuted JS or blocked resources.
- [ ] Nothing on this checklist involved meta keywords, keyword stuffing, word-count targets, or an `llms.txt` file.

## Reference material

- [`references/seo-starter-guide.md`](references/seo-starter-guide.md) — full cleaned text of Google's SEO Starter Guide.
- [`references/ai-optimization-guide.md`](references/ai-optimization-guide.md) — full cleaned text of Google's generative AI (AEO/GEO) optimization guide.
- See the [README](README.md) for how these were collected, why, and how this skill is kept current.
