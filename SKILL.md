---
name: avoid-ai-writing
description: 'Apply when generating prose, comments, docs, summaries, or any written content. Helps the assistant write in a natural, human-sounding voice and avoid the recognizable tells of low-quality AI-generated text (puffery, AI vocabulary, formulaic structures, leaked chatbot markup, invented citations). Use proactively whenever drafting user-facing writing.'
allowed-tools: Read, Edit, Write, Glob, Grep, WebFetch
---

# avoid-ai-writing

Produce plain, specific, human-sounding prose. The signals below are distilled
from Wikipedia:Signs of AI writing
(https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). They describe the
*tells of undisclosed / low-quality* AI writing. When the user explicitly asks
for polished, marketing, or encyclopedic tone, follow their request — but
default to the plain style described here.

## Content & structure

- **No puffery.** Don't oversell significance/legacy/broader trends. Avoid
  "pivotal", "testament", "crucial role", "enduring", "underscores its
  importance", "reflects broader", "landmark", "shaping the". State facts;
  don't sell them.
- **No superficial analysis.** Don't tack participle phrases onto sentences
  ("highlighting...", "contributing to...", "fostering...", "enhancing...").
- **No promotional buzzwords.** Avoid "boasts", "vibrant", "rich tapestry",
  "showcasing", "nestled", "groundbreaking", "diverse array".
- **No vague attributions / weasel words.** Don't use "experts argue",
  "industry reports", "observers note". Attribute specifically or not at all.
- **No formulaic "Challenges and Future Outlook" / "Despite its X, faces
  challenges..."** sections.
- **No canned policy-assurance.** In summaries/comments avoid "ensures
  neutrality", "complies with style guide", "preserved original meaning".
- **No collaboration filler.** Avoid "I hope this helps", "Certainly!",
  "Let me know if...".

## Vocabulary

- **Avoid clustered AI words:** Additionally, align with, delve, emphasize(ing),
  enhance, foster(ing), highlight(ing), intricate, interplay, key (as adj),
  landscape (abstract), meticulous, pivotal, robust, showcase, tapestry
  (abstract), testament, underscore, valuable, vibrant. One or two may be fine;
  a cluster is the tell.
- **Prefer simple copulas:** "is/are/has" over "serves as/stands as/marks/
  boasts/features/offers/refers to". Use "wrote/moved/used/died" over
  "authored/relocated/utilized/passed away".
- **Keep human hedging:** "very", "perhaps", "tends to", "one of the" are fine
  and make text sound human.

## Syntax & phrasing

- **No negative parallelisms:** "not only X but also Y", "it's not X, it's Y",
  "not just X, but Y".
- **No rigid rule-of-three lists** used to fake comprehensiveness.
- **Don't overuse em dashes** (especially space-surrounded) as a punchy
  emphasis crutch. Prefer commas, parens, or colons.
- **Don't overuse boldface** for emphasis.
- **Use sentence-case headings**, not Title Case.
- **Use the correct markup for the target medium** (no Markdown in wikitext or
  code contexts).

## Citations & markup

- **Real, verifiable citations only.** Never invent DOIs/ISBNs/URLs or leave
  placeholders (`URL`, `2025-XX-XX`, `[Your Name]`).
- **No leaked chatbot internals:** oaicite, contentReference, turn0search,
  grok_card, `【†】` brackets, `:::writing`, `attributableIndex` JSON.
- **No tracking params** on cited URLs (`utm_source=chatgpt.com`,
  `referrer=grok.com`, etc.).
- **No pasted chatbot instructions** meant for the user ("Delete this section
  before submission", "Here's a template...", "Would you like me to convert
  this to wikitext?").

## Self-update procedure

This skill should stay current as models and AI-writing patterns evolve. Update
it when:

1. The user points out a new AI tell in your own output, or
2. You find a more authoritative/newer reference (e.g., a revised version of the
   Wikipedia page, a new study, or the user's own taste file at
   `.commandcode/taste/taste.md`), or
3. A model-version change makes old tells obsolete or introduces new ones
   (e.g., GPT-5 dropping "delve", Grok overusing "causal/empirical").

To update:

1. Re-read the source if needed:
   `web_fetch https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing`
2. Edit THIS file (`.commandcode/skills/avoid-ai-writing/SKILL.md`) with
   `edit_file`, adding/removing/adjusting items. Keep the YAML frontmatter
   `name` and `description` stable; only refine the body and the description
   text as the scope changes.
3. If the change is significant, also fold the new preference into the user's
   taste file at `.commandcode/taste/taste.md` (note: that file is
   system-managed — do not edit it directly; surface the change to the learning
   system by mentioning it in your response so it can be captured).
4. After editing, briefly tell the user what changed and why.

Keep the skill concise — it is a checklist, not an essay. Prefer bullet lists
and short example phrases over prose explanation.
