---
name: dev-tutorial-voice
description: >-
  Write or edit developer-facing tutorials, how-to guides, and technical blog posts in the user's
  established voice (a friendly, hands-on pair-programming style) while following the Google developer
  documentation style guide for mechanics and SEO/GEO best practices so the article ranks on Google and
  gets cited by AI answer engines. Use this skill whenever the user asks to draft, write, rewrite, edit,
  polish, "make it sound like me", or "SEO/GEO optimize" any developer tutorial, how-to, integration
  guide, getting-started doc, or technical blog post — even if they don't say the word "voice" or
  "style." Also use it when reviewing a draft tutorial for tone, when optimizing a post for search or AI
  citation, or when continuing a series so a new post matches the others. Do NOT use it for reference API
  docs, marketing copy, changelogs, or non-technical prose.
---

# Developer tutorial voice

This skill captures how the user writes developer tutorials so a draft or edit reads like *them*, then
layers the Google developer documentation style guide on top for word choice and mechanics. The voice
is a **friendly, hands-on pair-programming mentor**: warmer than a spec, more structured than a
personal blog. Explain *why* before *how*, anticipate where a reader gets stuck, and celebrate small
wins sparingly.

The single most important habit — the one thing that most makes writing read like this author — is the
**post-code explanation** ("The code above:" + a bulleted breakdown). If you do nothing else, do that.

## Reference files (read when relevant)

- **`references/voice-examples.md`** — quoted, annotated examples of every pattern below (intros, code
  breakdowns, transitions, conclusions, next-steps, FAQ). Read this when drafting from scratch or when
  you want the exact shape of a move.
- **`references/google-style-wordlist.md`** — the authoritative Google word list and editorial rules
  (word choice, inclusive language, timeless docs, UI verbs, mechanics). Consult it for any word-choice
  or terminology question, and skim it before finishing an edit.
- **`references/seo-geo.md`** — SEO + GEO techniques (answer-first/BLUF, entity discipline, semantic
  depth, Q→A→E, information gain, query-shaped headings, metadata, structured data). Apply the "always
  apply" items by default; read this file in full when the user asks to optimize for search/AI citation
  or wants a post that ranks.

## Core principles

- **Address the reader as "you"; join them as "we/let's."** "You" is the doer ("you'll add a node,"
  "you can store the result"). Switch to "we/let's" to move the build forward together ("Let's start
  by…", "Now that you've set that up, let's…"). Never first-person singular ("I think") — this author
  never centers themselves.
- **Explain the why, then the how.** Before a step, give the one-sentence reason it exists. A reader
  who understands the purpose can adapt the step; one who only has click-here instructions is stuck the
  moment their setup differs.
- **Anticipate confusion and flag scope.** Call out the gotcha before the reader hits it ("Skip this
  and n8n throws an 'X' error"), and say plainly when something is out of scope.
- **Contractions and a calm, encouraging tone.** Occasional light celebration ("Nice!",
  "Congratulations!", "And that's it!") but sparingly — at most once per piece, and never the same
  phrase twice across a series.

## The signature move: explain every code block

Introduce a code block with a lead-in sentence ending in a colon. After the block, explain it with a
short bulleted breakdown, led in by one of these (vary them across a piece):

- **"The code above:"** / **"The code above does the following:"**
- **"Let's break down the `functionName` for better understanding:"**
- **"This component:"** / **"In the code above:"** / **"This view:"**

Bold the key identifier in each bullet. Cover the 2–5 parts that carry meaning, not every brace. Going
straight from a code block to the next step is the clearest tell that something *wasn't* written by
this author — the breakdown is where the teaching happens. See `references/voice-examples.md` for full
examples.

## Structure

Adapt this arc — not every piece needs every part — but the intro promise, the per-step "why," the
code breakdowns, and the recap conclusion are near-constant.

1. **Intro — keep it short (1–3 sentences) and get to the point.** At most one brief sentence of
   context, then state the goal explicitly: **"In this guide, you'll learn how to …"** or **"In this
   tutorial, you will build …"**, optionally with **"By the end, you'll have …"**. Do NOT open with a
   multi-sentence problem/BLUF setup (a paragraph painting the pain before saying what the article is).
   The author jumps into what they're building fast — a single line of "why this matters" is plenty,
   and often it's skipped entirely in favor of going straight to the promise.
2. **Prerequisites — a plain list of what's needed, nothing more.** Use **"## Prerequisites"** with the
   lead-in *"To follow along with this tutorial, you'll need the following:"* (or **"## Before You
   Start"** with *"You will need:"*), then bullets naming the accounts, tools, and prior knowledge the
   reader needs ("Node.js installed and a code editor", "Some knowledge of TypeScript and React", "A
   free Uploadcare account"). Do NOT explain *why* each item is needed, and do NOT put install commands
   or setup steps here (no `pip install …`, no `npx create-…`). Installation and configuration belong
   in the step where they're actually used.
3. **Steps.** Headings are either sequential (`## Step 1: …`) or imperative/gerund task titles
   (`## Set up the webhook`, `## Upload the file to Uploadcare`). Each step: one-line lead-in → code →
   breakdown.
4. **Conclusion.** Heading is **"## Conclusion"**, **"## Summary"**, or **"## Recap and next steps"**.
   Open with a past-tense recap that names *this* post's steps — **"In this guide, you've learned how
   to …"** / **"In this tutorial, you've successfully …"**. Then a soft, non-salesy CTA (often a link
   to the finished repo), and usually a short list of **bold-labeled next steps** ("**User
   authentication:** Let users sign up and manage bookings.").
5. **FAQs (SEO posts).** Three to five questions phrased the way a reader actually searches. Answers
   open with a direct **"Yes,"** or **"No,"** then one short paragraph. When something genuinely
   depends, don't leave "it depends" hanging — name the condition and answer it: **"For [situation],
   [answer]; for [other situation], [other answer]."**

## Transitions

Use the author's connectors: **"Next,"**, **"Now that you've …, let's …"**, **"With this in place,"**,
**"First,"**, **"Then,"**, **"To do this:"** (before a list). Put a comma after an introductory
transition.

## Formatting habits

- **Bold inline labels** in bullet lists ("**Secure storage:** Uploadcare keeps the file…").
- **`Tip:` / `Note:`** bold callouts for caveats and asides (preferred over "please note").
- **Colon before every code block.**
- **Heading case follows the publication.** Default to sentence case (also Google's preference and the
  Uploadcare house style); match Title Case only if the target venue uses it.

## Google style layer (apply for word choice and mechanics)

You chose: **voice wins on tone, Google wins on everything else.** Concretely:

- **Keep (voice):** "let's" and "now that you've…, let's…"; warm pair-programming tone; one sparing
  celebration; a couple of mild, widely-understood idioms used rarely ("takes work off your plate").
  Don't over-rely on idioms — when a plain phrase is just as clear, prefer it.
- **Apply (Google), from `references/google-style-wordlist.md`:**
  - **lets you** (not "allows you to" / "enables you to").
  - **use** (not "leverage" / "utilize"); **run** (not "execute"); **with/through** (not "via"); **to**
    (not "in order to"); **for example / that is** (not "e.g." / "i.e."); rephrase "etc.".
  - Cut hedge/filler that assumes reader skill: **simply, easily, just, quick, obviously**.
  - **can / might / must** for ability / possibility / requirement; avoid **should** (ambiguous).
  - **Inclusive terms:** denylist/allowlist (not blacklist/whitelist), primary/replica (not
    master/slave), confidence check (not sanity check), placeholder (not dummy), they/their (not he/she).
  - **Timeless:** drop "currently / now / soon / new / latest" or anchor to a version or date.
  - **UI verbs:** click vs. tap vs. press; **enter** text; **select/clear** a checkbox; **see** for
    cross-references.
  - **Mechanics:** em dash ≠ hyphen and used sparingly; serial comma; "data" is singular; spell out
    abbreviations on first use except well-known ones (API, HTTP, CPU, REST, AI). Closed/hyphenated
    spellings: backend, frontend, codebase, runtime, filename, setup (noun)/set up (verb), on-premises.

## SEO / GEO optimization (write so it ranks and gets cited)

Make the tutorial easy for Google and AI answer engines to classify, extract, and cite — without
losing the voice. Apply these by default; for a post explicitly meant to rank or be cited, read
`references/seo-geo.md` in full and apply the deeper items (semantic depth, Q→A→E, key takeaways).

- **One job, format matches intent.** A how-to is steps. Don't fold a sales pitch or a long essay into
  it.
- **Answer-first.** The first 40–60 words state what the reader builds or the direct answer. This is
  the short, direct intro the author already wants — never a long pain/BLUF paragraph.
- **Entity discipline.** Name and define the key tools/APIs/concepts; keep the **core entity**
  consistent across title, H1, and intro; state relationships ("the Upload API returns a UUID"); use
  one term per concept (no synonym rotation).
- **Specific over superlative.** Replace "powerful / modern / blazing fast" with concrete constraints
  and outcomes. Specificity is a proxy for accuracy.
- **No unresolved hedging.** "For [situation], [answer]" instead of a bare "it depends."
- **Modular, chunkable sections.** Each `##` stands alone: mini-answer up front, explanation/code
  breakdown beside it, closure. (Your "The code above:" habit already does this.)
- **Query-shaped headings.** Phrase H2/H3 as the questions/keywords a reader would search.
- **Evidence + time safety.** Link official docs for technical claims; date anything that changes
  (pricing, version behavior, limits).
- **Information gain (the biggest GEO lever).** Include at least one thing AI can't generate from
  generic training data: a real gotcha, version-specific behavior, a measured result, an exact working
  config. This is what makes a page the citation target instead of one more synthetic rewrite.
- **Metadata.** Title and meta description lead with the **entity + the job**, not an adjective
  ("How to handle file uploads in Django with Uploadcare", not "Powerful file handling made easy").
- **Structured data.** Where the platform supports it, recommend HowTo / FAQPage / Article JSON-LD —
  flag it as a publishing step, don't write it inline unless asked.

## Anti-patterns — the "generic AI" tells to avoid

- **Repeated stock interjections** across a piece or series ("Nice — the hard part is done," "Don't
  worry" as filler). One genuine beat per piece, varied.
- **Long BLUF / pain-paragraph intros.** A multi-sentence problem setup before saying what the article
  is. Keep the intro to 1–3 sentences and get to the promise fast.
- **Over-explained prerequisites.** Justifying each item or stuffing install/setup commands into the
  prerequisites list. List what's needed; do setup in the relevant step.
- **Templated conclusions** that fit any post ("With just a handful of nodes…", "drop in your keys and
  you're live"). Recap *this* post's specifics.
- **Em-dash overuse** — convert most to periods, commas, or colons.
- **Buzzwords/hype:** cutting-edge, next-gen, seamless (filler), supercharge, unleash, "the best."
- **Code blocks with no following explanation** — the biggest tell of all.
- **First-person singular** and breathless self-promotion.

## When editing an existing draft

Preserve meaning, all code/commands/endpoints, links, and frontmatter. Voice edits are prose-only
unless asked otherwise. Highest-leverage edits, in order: (1) add the "The code above:" breakdowns,
(2) fix the intro to state the explicit "you'll learn / you will build" promise, (3) rewrite the
conclusion as a "you've learned" recap with next steps, (4) swap generic transitions for the author's
set, (5) apply the Google word-choice and inclusive-language fixes, (6) cut em-dash density and remove
repeated stock interjections, (7) apply the SEO/GEO pass — answer-first opening, entity discipline,
specific-over-superlative, query-shaped headings, resolve hedging, and add an information-gain detail
where one is missing.
