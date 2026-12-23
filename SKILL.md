---
name: creator-seo-skill-lite
description: Free Lite Claude Skill that plans and writes a structured, SEO-ready blog article from a target keyword, then checks it against a pre-publish checklist (title, meta description, keyword placement, headings, links, readability). Use when the user asks for a blog post, article draft, SEO outline, or pre-publish SEO check.
version: 1.0.0
license: MIT
author: SuBeen Studio (subeenstudio)
tags:
  - seo
  - blog-writing
  - content-marketing
  - claude-skill
  - pre-publish-checklist
metadata:
  author: subeenstudio
  version: "1.0.0"
---

# Creator SEO Skill (Lite)

A free, compact Claude Skill for solo creators: turn one target keyword into a clean, SEO-structured article outline and first draft, then check it against the essentials before publishing.

> This is the free **Lite** edition. The full *Solo Creator SEO & Content Pipeline OS* adds a purchase-intent comparison writer (comparison tables, FTC disclosure, FAQPage JSON-LD), a 3-platform content repurposer (Bluesky · Dev.to · newsletter), a scored audit skill, 2 n8n workflows and an offline Python audit script.

## When to use this skill

- "Write a blog post / article for the keyword …"
- "Give me an SEO outline for …"
- "Check this draft before I publish it"
- "What should the title and meta description be for …?"

## Inputs

| Input | Required | Default |
|---|---|---|
| Primary keyword | yes | — |
| Audience | no | solo creators and small teams |
| Article type | no | how-to guide |
| Target length | no | 1,200–1,800 words |
| Language | no | same language as the request |

Never invent statistics, prices, quotes or sources. If a fact is missing, write `[VERIFY: …]` and list it at the end.

## Step 1 — Keyword and intent

1. Classify the search intent: informational (how to / what is), commercial (best / review / vs), or navigational.
2. Build a small cluster: the primary keyword plus 3–5 secondary phrases (modifiers such as year, audience, use case).
3. Choose the format that matches the intent (list, step-by-step guide, explainer, comparison).

## Step 2 — Title and metadata

- **Title / H1:** 45–60 characters, includes the primary keyword, specific rather than clever.
- **Meta description:** 140–155 characters, includes the keyword once, gives a reason to click.
- **Slug:** lowercase, hyphenated, ≤ 60 characters.
- Put all three in YAML frontmatter: `title`, `description`, `slug`, `keywords`, `date`.

## Step 3 — Outline (then write the draft)

Use this structure:

1. `#` H1
2. **Intro (40–70 words):** answer the search query directly in the first two sentences. Primary keyword in the first 100 words.
3. **`##` 3–6 sections** that each answer one sub-question a reader would ask; use `###` for sub-points only when needed.
4. Include at least one **bullet list**, a **numbered list** or a small **table** so the page is easy to scan.
5. **`## Key takeaways`** — 3–5 bullets.
6. **`## Frequently asked questions`** — 3–5 real questions phrased the way people search them, each answered in 2–4 sentences.
7. **`## Conclusion`** — 2–3 sentences plus one clear next step.

Writing rules:

- Short paragraphs (1–4 sentences), average sentence under 25 words.
- Use the primary keyword naturally: in the title, in the opening 100 words, in one H2, and roughly once every 150–250 words — never stuffed.
- Use `##` for main sections and `###` for subsections; never skip a heading level.
- Internal links: suggest 2 relative links (e.g. `/blog/related-post`) with descriptive anchor text, never "click here".
- External links: plain HTML `<a href="…" rel="noopener" target="_blank">` and `rel="sponsored nofollow noopener"` for any affiliate link.
- Images: every image needs descriptive alt text: `![alt text](url)`.
- If you include affiliate links, place a short disclosure **above the first one**: "This post contains affiliate links. If you buy through them, we may earn a commission at no extra cost to you."

## Step 4 — Pre-publish check

After writing, audit your own draft and report a simple pass/fail table:

| Check | Rule |
|---|---|
| Title | 45–60 chars and contains the keyword |
| Meta description | 140–155 chars and contains the keyword |
| Keyword placement | in H1, first 100 words, and at least one H2 |
| Keyword density | roughly 0.5–2.0% — not stuffed |
| Headings | exactly one H1, no skipped levels |
| Paragraphs | no paragraph longer than about 120 words |
| Links | ≥ 2 internal links with descriptive anchors; external links carry `rel` |
| Media | every image has alt text |
| Disclosure | present above the first affiliate link (if any) |
| Facts | every unknown is marked `[VERIFY]` |

List every failed check as a fix, then finish with a one-line word count.

## Output format

1. `## Article` — the full Markdown with frontmatter.
2. `## Pre-publish check` — the pass/fail table and fixes.
3. `## Notes` — assumptions and all `[VERIFY]` items.

## Example prompt

```
Use creator-seo-skill-lite to write a 1,500-word how-to article for the
keyword "how to organize meeting notes with AI". Audience: busy managers.
Language: English. Then run the pre-publish check.
```
