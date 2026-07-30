# 🔍 google-seo-fundamentals — an Agent Skill for Google-aligned SEO & AI-search optimization

<!-- Static badges (work anywhere, no repo required) -->
![Skill Format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-8A2BE2)
![Source](https://img.shields.io/badge/source-Google%20Search%20Central-4285F4?logo=google&logoColor=white)
![Docs Covered](https://img.shields.io/badge/guides%20covered-2-blue)
![Scope](https://img.shields.io/badge/scope-SEO%20%2B%20AEO%2FGEO-informational)
![Verified](https://img.shields.io/badge/last%20verified-2026--07--30-brightgreen)
![Maintenance](https://img.shields.io/badge/maintenance-re--check%20quarterly-yellow)
![No Myths](https://img.shields.io/badge/myths%20debunked-13-critical)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-ff69b4)

<!-- Dynamic GitHub badges -->
![License](https://img.shields.io/badge/license-CC_BY_4.0-lightgrey)
![Last Commit](https://img.shields.io/github/last-commit/mikezupper/google-seo-skill)
![Commit Activity](https://img.shields.io/github/commit-activity/m/mikezupper/google-seo-skill)
![Issues](https://img.shields.io/github/issues/mikezupper/google-seo-skill)
![Contributors](https://img.shields.io/github/contributors/mikezupper/google-seo-skill)
![Repo Size](https://img.shields.io/github/repo-size/mikezupper/google-seo-skill)
![Stars](https://img.shields.io/github/stars/mikezupper/google-seo-skill?style=social)

A portable, harness-agnostic **Agent Skill** that teaches an AI coding/writing agent to apply
Google's own official SEO and generative-AI-search guidance when drafting or reviewing web
content — instead of the third-party "AEO/GEO hacks" folklore (llms.txt files, content
"chunking", keyword-stuffed titles) that Google explicitly says don't work.

---

## Table of contents

- [Motivation](#motivation)
- [What's in this repo](#whats-in-this-repo)
- [How the data was collected](#how-the-data-was-collected)
- [Approach](#approach)
- [Using the skill](#using-the-skill)
- [Keeping this updated](#keeping-this-updated)
- [Resources](#resources)
- [License](#license)

---

## Motivation

Search advice online is mostly recycled folklore — half of it obsolete (meta keywords, exact
word-count targets), half of it invented wholesale for the AI-search era ("AEO", "GEO",
`llms.txt`, "chunk your content for the AI"). Meanwhile Google publishes its own official
guidance directly, and states plainly that generative AI search (AI Overviews, AI Mode) is
**not a separate discipline** — it's grounded in the same core ranking and quality systems as
classic Search, via retrieval-augmented generation and query fan-out. There is one set of rules,
not two.

This skill exists so that when an agent is asked to write or review content "for SEO," it reaches
for Google's actual stated position instead of pattern-matching on outdated SEO blog posts from
its training data — including explicitly *refusing* to do things Google says don't work.

## What's in this repo

| File | What it is |
|---|---|
| [`SKILL.md`](SKILL.md) | The agent skill: an actionable checklist derived from both source guides — crawlability, site structure, content quality, titles/snippets, images/video, promotion, structured data, generative-AI-search specifics, a table of myths to actively refuse, and a self-review checklist. |
| [`references/seo-starter-guide.md`](references/seo-starter-guide.md) | Full cleaned copy of Google's *SEO Starter Guide*. |
| [`references/ai-optimization-guide.md`](references/ai-optimization-guide.md) | Full cleaned copy of Google's *Optimizing your website for generative AI features on Google Search* guide. |
| `README.md` | You are here. |

## How the data was collected

Both source documents were pulled directly from Google Search Central's own machine-readable
export endpoint — the `.md.txt` variant of each doc page, which Google publishes specifically
for LLM/agent consumption (append `.md.txt` to a `developers.google.com/search/docs/...` URL):

```bash
curl -sL "https://developers.google.com/search/docs/fundamentals/seo-starter-guide.md.txt?hl=en"
curl -sL "https://developers.google.com/search/docs/fundamentals/ai-optimization-guide.md.txt?hl=en"
```

Both were fetched **2026-07-30**. The raw export has a few artifacts from Google's HTML→Markdown
conversion (a couple of inline-code spans that got swapped for bare URLs, and two broken pipe
tables in the "myths"/"stay informed" sections). Those were manually corrected in
`references/` for readability — the substantive content, wording, and structure are otherwise
preserved as published, not summarized or paraphrased through a model. `SKILL.md` is the only
layer that condenses/reorganizes the source material into an actionable form.

## Approach

1. **Fetch verbatim** — raw `.md.txt` pull, not a WebFetch-summarized version, to avoid any
   lossy compression of Google's actual wording before it's used as ground truth.
2. **Preserve the source in full** under `references/`, fixing only markdown-conversion
   artifacts (never rewording Google's guidance).
3. **Distill into `SKILL.md`** as the layer an agent actually reads during a task: organized by
   what to *do* (numbered, action-oriented sections) and what to explicitly *refuse to do* (the
   myths table), plus a pre-flight self-review checklist.
4. **Keep SEO and AI-search as one skill, not two** — mirroring Google's own position that AEO/GEO
   is just SEO applied to a newer surface, rather than splitting this into separate skills that
   would imply otherwise.

## Using the skill

Drop this repo's contents (or symlink `SKILL.md` + `references/`) into an agent's skills
directory — for Claude Code, typically `~/.claude/skills/google-seo-fundamentals/`. The skill
description is written to trigger automatically when a task involves drafting, editing, or
auditing content meant to be found via search (blog posts, landing pages, product pages) or when
someone suggests an SEO "trick" worth checking against the myths table first.

## Keeping this updated

Google revises these guides periodically (new sections, updated policy links, terminology
shifts as AI Search features evolve) without an RSS feed or changelog dedicated to the docs
themselves. This skill is built for cheap re-verification: **re-run the two `curl` commands
above and diff against `references/`.**

### Cadence

| When | What |
|---|---|
| **Quarterly** (next due: **~2026-10-30**) | Re-fetch both `.md.txt` sources, diff against `references/`, fold substantive changes into `SKILL.md`. |
| Opportunistic | Google Search Central blog posts announcing new ranking systems, spam policy updates, or new generative-AI-search features. |
| Opportunistic | Any time a new AI-search surface ships (Google names things like "AI Mode" fairly often) — check whether Search Central has published a dedicated guide worth adding to `references/`. |

### Update procedure

1. Re-fetch both sources:
   ```bash
   curl -sL "https://developers.google.com/search/docs/fundamentals/seo-starter-guide.md.txt?hl=en"
   curl -sL "https://developers.google.com/search/docs/fundamentals/ai-optimization-guide.md.txt?hl=en"
   ```
2. Diff against the corresponding file in `references/` (only fixing the same class of
   markdown-conversion artifacts described above — don't paraphrase Google's wording).
3. If the diff is substantive (not just link/copy tweaks), update the relevant section(s) of
   `SKILL.md` — especially the myths table, which is the part most likely to go stale as Google
   clarifies its position on new "hacks."
4. Check the [Google Search Central blog](https://developers.google.com/search/blog) for any
   new fundamentals-tier guide worth adding as a third reference doc.
5. Bump the "last verified" date in this README's badge and the source-attribution line at the
   top of each `references/*.md` file; note the change in the commit message.
6. Fastest path: ask your agent to do it —
   > "Run the update procedure in google-seo-skill/README.md: re-fetch both source guides,
   > diff against references/, fold any substantive changes into SKILL.md, and bump the
   > last-verified dates."

## Resources

**Primary sources (this skill's content)**
- [SEO Starter Guide: The Basics](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) — Google Search Central
- [Optimizing your website for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) — Google Search Central

**Broader Google Search Central hub (candidates for future reference docs)**
- [Search Essentials](https://developers.google.com/search/docs/essentials)
- [Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Spam policies](https://developers.google.com/search/docs/essentials/spam-policies)
- [How Search Works](https://developers.google.com/search/docs/fundamentals/how-search-works)
- [Evaluating third-party SEO advice](https://developers.google.com/search/docs/fundamentals/third-party-seo)
- [Google Search Central blog](https://developers.google.com/search/blog) — the canonical place to catch policy/feature changes between update passes

## License

The reference documents under `references/` reproduce Google's own published documentation,
which Google licenses under [CC BY 4.0](https://developers.google.com/readme/policies) — this
repo carries that license forward for consistency. `SKILL.md`, as an original distillation, is
released under the same terms.

Text and markup in this repository licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

---

*Built 2026-07-30 · sources verified against Google Search Central as of that date · re-verify by 2026-10-30.*
