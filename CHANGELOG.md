# Changelog

Every release of this skill is a point where the reference set was re-verified against Google's
live Search Central docs. This file records, for each one, **what Google changed**, **what changed
in the skill as a result**, and any **corrections** to earlier mistakes — so the difference between
two versions can be read here without diffing the repo.

Newest release first. Dates are `YYYY-MM-DD`. Version tags match `git tag`.

## How to add an entry

Add one section per update pass, at the top, using this shape. Keep the **Highlights** to the three
to five things a user of the skill would actually act on; put the detail underneath. If a pass
finds nothing changed upstream, still add an entry that says so — it is the record that the check
ran.

```markdown
## vX.Y.Z — YYYY-MM-DD

Verified against Google's live docs on YYYY-MM-DD (previous pass: YYYY-MM-DD).

### Highlights
- The few changes that alter what the skill tells an agent to do.

### What Google changed
| Doc | Google's date | Change |
|---|---|---|

### New reference docs
### Changes to SKILL.md
### Corrections
### Checked and unchanged
### Watch list
```

Sources for "What Google changed": the word-level diff of each re-fetched doc against
`references/`, cross-checked against Google's
[Latest documentation updates](https://developers.google.com/search/updates) page, which gives the
date and Google's stated reason for each major change.

---

## v0.4.0 — 2026-12-18

Verified against Google's live docs on 2026-12-18 (previous pass: 2026-07-30). First
re-verification pass; it was due 2026-10-30. Reference docs: 23 → 26. Myths table: 15 → 16 rows.

### Highlights

- **Google now documents how to control generative-AI use of your content, and the controls are
  independent.** The Search generative AI control (Search Console) governs AI Overviews/AI Mode;
  `Google-Extended` governs training and grounding for Google's *other* AI products and has no
  effect on Search. Blocking `Google-Extended` to get out of AI Overviews does nothing — added to
  the myths table.
- **Measuring AI-search visibility got specific.** Beyond the Generative AI performance report
  (now with clicks and CTR), the Insights report shows AI query groups and *impression share*;
  social/video platform properties get the same reporting; UK clicks from AI features carry
  `googsrc=ai-uk`.
- **"Keep important information accurate and up to date"** is now an explicit content best
  practice in the AI optimization guide, tied to being represented accurately in AI responses.
- **Favicon: SVG is not a supported format.** Google now lists the formats explicitly (BMP, GIF,
  ICO, PNG, JPEG, PPM, TIFF). The skill previously recommended "ideally SVG/PNG" — corrected.
- **Three reference copies were not verbatim and have been replaced.** See Corrections.

### What Google changed

Changes to docs already archived here, with the date and reason from Google's updates page.

| Doc | Google's date | Change |
|---|---|---|
| `ai-optimization-guide.md` | 2026-12-01, 2026-12-02 | New content bullet "Keep important information accurate and up to date". "Measure visibility" section rewritten from one paragraph into five Search Console tips (high-CTR pages, consistently performing pages, trending query groups in the Insights report, impression share, verifying social/video channels) plus a pointer to identifying Search traffic in your own analytics. New section "Control how your content appears in generative AI features". New links to the attribution/factuality and controls docs. The caution about third-party tools claiming "internal" Google metrics was **removed** from this guide. The "Prioritize effective SEO strategies over AEO/GEO hacks" takeaway was folded into the first takeaway; the Insights report was added to the monitoring takeaway. Google also retired its separate "AI features and your website" page, which now redirects here. |
| `analyze-social-video-content.md` | 2026-12-01 | About 430 words added: platform properties only measure performance on Google (not in-app views); new properties need a few days to collect data; generative-AI reporting for platform properties; the Insights report now has two cards (All search results, Generative AI features) with impression share; new property-groups feature combining a brand's web and platform properties (rolling out gradually). |
| `control-what-you-share.md` | 2026-10-21 | Two methods added: robots `meta` tag / `data-nosnippet` / `X-Robots-Tag`, and the Search generative AI control. Title and wording rescoped from "Google" to "Google Search". |
| `favicon-in-search.md` | 2026-08-28 | Supported file formats now listed explicitly (BMP, GIF, ICO, PNG, JPEG, PPM, TIFF) in place of a link to an external list; Google states support itself did not change. Crawl requirement reworded: Googlebot must be able to crawl the home page and follow redirects to where the favicon is specified, and Googlebot-Image the file. |
| `sitemaps-overview.md` | 2026-11-27 | Added: omitting or removing a URL from a sitemap doesn't prevent crawling or indexing if Google finds it through links; use `noindex` to keep a page out. |
| `seo-starter-guide.md` | 2026-11-24 | PageRank link now points to `/search/docs/ranking/ranking-systems-guide` (Google added a Ranking section and moved the page). No guidance change. |

Also new in Google's export format since the last pass (handled in cleanup, not content changes):
each `.md.txt` now starts with a duplicated `# <page title> | Google Search Central` heading, and
internal doc links carry a `.md.txt` suffix.

### New reference docs

| File | Published by Google | Why it was added |
|---|---|---|
| `gen-ai-controls.md` | 2026-11-24 | The authoritative list of controls (Search generative AI control, `Google-Extended`, `GoogleOther`, snippet controls, `noindex`) and a which-to-use table. Linked from the AI optimization guide's new control section. |
| `gen-ai-attribution-factuality.md` | 2026-11-24 | How AI Overviews/AI Mode select and link sources, best practices for accurate attribution, and troubleshooting when a response misattributes content. |
| `identify-google-search-traffic.md` | 2026-11-12 (`googsrc=ai-uk` added 2026-12-01) | `Referer` values Google Search sends, the UK AI-features URL parameter, and why analytics won't match Search Console. |

### Changes to SKILL.md

- **Section 8 (generative AI search) rewritten.** Adds eligibility (indexed, snippet-eligible, site
  included via the Search generative AI control), accuracy and attribution, the four independent
  controls, measuring with the Generative AI performance and Insights reports, and identifying AI
  traffic in your own analytics. The third-party-tools warning stays but is now attributed to
  `do-i-need-seo.md`, where Google still states it.
- **Section 1:** control-what-you-share decision tree gains the two new methods; sitemaps bullet
  notes that leaving a URL out of a sitemap doesn't keep it out of the index.
- **Section 3:** "Keep it current" became "Keep it accurate and current", including Google's advice
  not to change a page's date unless the content substantially changed.
- **Section 5:** social/video bullet rewritten around platform properties and property groups.
- **Section 9:** cites `identify-google-search-traffic.md`.
- **Myths table:** new row for disallowing `Google-Extended` to escape AI Overviews/AI Mode.
- **Self-review checklist:** favicon item now mentions format; new item for factual accuracy.
- **Frontmatter description, intro, reference index:** updated for 26 docs and the new topics.

### Corrections

Problems that predate this pass, found while reviewing the project against its own references.

- **Reference copies that were not verbatim.** The README promised unreworded copies, but
  `ai-optimization-guide.md` and `seo-starter-guide.md` had been paraphrased at collection time —
  Google's first person changed to third ("As we upgrade Search" → "As Google upgrades Search";
  "Things we believe you shouldn't focus on" → "Things Google believes…"), sentences condensed,
  illustrations and video links dropped. Confirmed against web-archive snapshots of the July and
  August exports. `do-i-need-seo.md` had lighter rewording and was missing Google's quoted example
  spam email. All three were rebuilt from the 2026-12-18 export with only conversion artifacts
  fixed. `control-what-you-share.md` was rebuilt the same way, which also restores Google's
  heading structure and "Applicable:" labels. The other 19 existing copies were checked word by
  word against the live docs and differ only in table/list formatting.
- **Claims in SKILL.md that the cited reference doesn't support:**
  - Favicon "ideally SVG/PNG" and "shows next to your result on mobile" — SVG isn't a supported
    format and the doc doesn't mention mobile.
  - "FAQ/how-to layouts" as example rich results — neither is in Google's search gallery.
  - "`URL Parameters` handling" as a canonicalization method — not in the doc. Replaced with the
    methods it does list.
  - "Dynamic rendering" in the JavaScript SEO summary — not in the doc.
  - Lazy-loading pitfalls attributed to `google-images.md` — that guidance is in
    `javascript-seo-basics.md`.
  - "Tracking bug" and "SERP-feature layout change" as traffic-drop causes — replaced with the
    causes Google lists (algorithmic update, technical, security and spam issues, seasonality,
    site moves, reporting glitches).
  - "Sampling" as a reason Analytics and Search Console differ — replaced with the doc's list.
  - "Rich result badges" in the visual-elements summary — replaced with the doc's own terms.
  - The social-video doc described as being about embedded-clip discoverability — it is about
    Search Console platform properties.
- **Stale counts:** SKILL.md said "All 22 source documents" above a 23-row table; the README badge
  said 14 myths for a 15-row table.
- **README:** said Google has no changelog for these docs. It does —
  [Latest documentation updates](https://developers.google.com/search/updates) — and the update
  procedure now starts from it.

### Checked and unchanged

Re-fetched and diffed 2026-12-18 with no wording changes; `Source:` lines keep their original
fetch date: `301-redirects`, `ask-google-to-recrawl`, `consolidate-duplicate-urls`,
`debugging-search-traffic-drops`, `ecommerce`, `essentials`, `google-analytics-search-console`,
`google-images`, `international`, `javascript-seo-basics`, `robots-intro`, `snippet`,
`structured-data-search-gallery`, `title-link`, `video`, `visual-elements-gallery`.

### Watch list

Upstream changes to docs not archived here that may matter at the next pass:

- Google says it intends to support a shared machine-readable AI-training preference signal
  (`user-agent: __usage_ai-training`) in early 2027 — would change `gen-ai-controls.md`.
- Property groups in Search Console are still rolling out and "may change".
- Spam policies: site reputation abuse enforcement changed for the EEA (2026-08-28); back-button
  hijacking FAQ added (2026-11-23).
- "Using generative AI content" guide updated with Search Quality Rater guideline material
  (2026-10-01).
- URL structure guide clarified hyphens vs. underscores (2026-10-23).
- New Ranking section, including "Our principles for ranking results" (2026-11-24).
- `VideoObject` structured data gained `creator` and updated `interactionStatistic` (2026-09-24);
  the archived `video.md` best-practices page itself did not change.

---

## v0.3.0 — 2026-07-30

- Added `do-i-need-seo.md` (23rd reference doc).
- Added section 10, "Evaluating SEO help and third-party tools", to `SKILL.md`.

## v0.2.0 — 2026-07-30

- Expanded from 2 to 22 reference docs: crawling and indexing, appearance and rich results,
  redirects and canonicalization, ecommerce and international, monitoring and debugging.
- `SKILL.md` gained sections for specialty site types and for monitoring and debugging, and a
  reference index.

## v0.1.0 — 2026-07-30

- Initial release: `SKILL.md` plus two reference docs (SEO Starter Guide, generative AI
  optimization guide).
