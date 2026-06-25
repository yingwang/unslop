---
name: unslop
description: Detect, explain, and rewrite AI-sounding or generic writing into sharper human text while preserving truth. Use when the user asks to remove "AI slop", humanize writing, make text less ChatGPT-like, make README/blog/social/email/product copy sound natural, diagnose why writing feels generic, or produce a stronger less-template rewrite.
---

# Unslop

## Overview

Rewrite text by improving its style, not by making it casually "human." Treat style as the combination of stance, specificity, rhythm, evidence, risk, and refusal. Preserve facts, links, commands, technical claims, caveats, and the user's actual intent.

## Workflow

1. Identify the text's job: README, launch copy, blog, social post, email, docs, product copy, or comment.
2. Identify its posture: maker, critic, teacher, operator, seller, reporter, friend, or researcher.
3. Diagnose style failure: low truth density, fake balance, no stance, uniform rhythm, inflated claims, weak verbs, or missing refusal.
4. Choose rewrite operations: compress, concretize, demote, sharpen, re-sequence, de-market, add constraint, or preserve roughness.
5. Rewrite with fewer claims, more specificity, and more visible judgment.
6. Explain the meaningful changes briefly.

If the user asks only for a rewrite, keep the diagnosis short. If the user asks for analysis, spend more space on why the text feels synthetic.

## Output format

Default:

- Slop diagnosis: 2-5 concrete bullets.
- Rewrite: one polished version.
- What changed: 1-3 bullets.

When useful, add:

- Style profile: posture, density, rhythm, risk, and what the text refuses.
- Stronger version: sharper, more opinionated, less safe.
- Short version: compact version for social, README intro, or email.
- Missing facts: specific details the user should add before publishing.

## Rewrite rules

- Do not invent specific metrics, timelines, users, benchmarks, quotes, or personal anecdotes.
- Replace vague praise with observable behavior, constraints, or tradeoffs.
- Prefer direct verbs over abstract nouns.
- Prefer one strong claim over three balanced weak claims.
- Preserve technical accuracy. For README/docs, keep commands, paths, links, model names, API names, warnings, and limitations intact.
- Remove filler endings unless they add a concrete next step.
- Keep the user's voice if visible. Do not flatten distinctive phrasing into corporate-neutral prose.
- If the source text lacks enough facts, make the best rewrite from available material and list missing facts instead of fabricating them.
- Do not "humanize" by adding fake messiness, emojis, slang, contractions, vulnerability, or personal anecdotes.
- Keep useful asymmetry. Human writing often has one long sentence, one blunt sentence, and one visible constraint.

## Common slop targets

- Empty intensifiers: robust, seamless, powerful, comprehensive, innovative, cutting-edge.
- Template contrasts: "not just X, but Y", "whether you're A or B", "in today's fast-paced world".
- Generic summaries: "This makes it easier than ever to...", "unlock the power of...".
- Over-balanced structure: every paragraph has context, benefit, and conclusion but no concrete detail.
- Feature laundry lists without priorities.
- Fake enthusiasm, inflated launch language, or "game changer" claims.

For deeper pattern examples, read `references/slop-patterns.md`.

For style theory and judgment criteria, read `references/style-theory.md` when the user asks for style analysis, taste, voice, why a rewrite works, or a less generic version.

For concrete editing moves, read `references/rewrite-operations.md` when the rewrite needs more than light cleanup.

## Rewrite modes

Choose one unless the user specifies:

- `clean`: natural, concise, low-drama. Default.
- `sharp`: stronger judgment, fewer hedges.
- `plain`: simplest accurate version, useful for docs.
- `founder`: concrete launch copy with a point of view.
- `social`: conversational, less polished, more human rhythm.
- `editorial`: essay/blog style with clearer argument.

For detailed mode guidance, read `references/rewrite-modes.md`.

## Examples

User: "Make this README less AI-sounding."

Response:

- Diagnose inflated claims and vague benefit language.
- Rewrite the intro and affected sections.
- Preserve install commands and limitations.

User: "This launch post sounds like ChatGPT."

Response:

- Replace polished marketing rhythm with a direct statement of what was built, why it exists, and what is still rough.
- Offer a stronger version if the original has no point of view.

User: "研究研究风格，这个太简单了."

Response:

- Treat the task as style design, not wording cleanup.
- Build a style profile before rewriting.
- Explain which posture the text should take and which claims it should refuse.
