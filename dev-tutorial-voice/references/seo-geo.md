# SEO + GEO optimization for tutorials

Distilled from the SEO team's SEO & GEO Content Playbook and grounded in the peer-reviewed Princeton
GEO study (Aggarwal et al., KDD 2024). GEO = Generative Engine Optimization (being retrieved and cited
by AI answer engines). These techniques make a tutorial easy for Google and AI systems to classify,
extract, and cite — without changing the author's warm voice. Apply the *principles*, not the
playbook's clinical product-page tone; the writing should still sound like the author.

The study tested content modifications across ~10,000 queries and found a clear hierarchy: adding
**statistics**, **quotations from credible sources**, and **citations to authoritative external
sources** produced the largest citation gains (~30–41%), and improving fluency/readability added
another 15–30%. Keyword stuffing did nothing. The "Evidence levers" section below operationalizes that
finding; everything else supports it.

## The core idea

Google and AI don't read pages, they **classify, extract, and compare** them at speed. The easier it
is for a system to answer "what is this page, what job does it do, and which sentence answers the
query," the more likely the page is retrieved and cited. Structure and specificity are the levers.

**Redundancy with the official docs loses.** When an AI has both your post and the product's own docs
supporting the same claim, the docs usually win the citation because they read as primary. To get
cited, be the *unique or most specific* source for at least one claim — a proprietary number, a code
pattern, a gotcha, a benchmark. Comprehensiveness is for retrieval and authority; **unique value** is
what earns the citation. Make each page carry at least one thing that exists nowhere else.

## Evidence levers — statistics, citations, quotations (highest yield)

These three modifications drove the largest gains in the Princeton study. Apply in priority order:

1. **Statistics — and prefer first-party data.** Open with or weave in a quantified, sourced stake
   instead of generic framing; hard numbers beat vague generalizations, and engines cite them. Not all
   stats are equal:
   - **Best: a proprietary number the company owns** — usage stats, failure rates, median file sizes,
     format-adoption trends. Simultaneously the strongest statistic *and* the most defensible content,
     because no competitor or docs page can reproduce or out-cite it. Always try for this first.
   - **Acceptable: a sourced third-party number** (industry data, benchmarks, package stats) when no
     first-party figure fits. Useful, but anyone can cite it, so it doesn't differentiate you.
   - The common failure mode is treating a third-party stat as "done" — that uses the lever at half
     strength. Reach for the proprietary number first; fall back to third-party only when none applies.
   - **NEVER invent first-party data.** Mark it as a `[VERIFY: …]` placeholder for the author to fill
     from real analytics, and flag it explicitly.
2. **Citations to authoritative external sources.** Link the canonical primary sources (specs, MDN,
   RFCs, OWASP, peer-reviewed papers), not only the company's own pages. This matters most when
   competing against higher-authority docs (see "Redundancy with the official docs loses" above).
3. **One credible quotation.** A single short direct quote (under 15 words), attributed, from an
   authoritative source — one per source; paraphrase everything else (copyright). Don't overdo it; one
   is enough. Keep it in the author's warm voice — it shouldn't read like a press release.

## Always apply (high-leverage, low-cost)

1. **One job per page; format matches intent.** A how-to is steps. Don't fold a sales pitch or a long
   conceptual essay into a tutorial. Decide the page's single primary job before drafting.
2. **Answer-first (BLUF) — first 40–60 words.** Open by stating directly what the reader will build or
   the direct answer, then support it. This is the *short, direct* intro the author already favors — it
   is NOT a multi-sentence pain/narrative setup. Lead with the answer, not the wind-up.
3. **Entity discipline.** Name and define the key "things" (tools, APIs, formats, concepts) explicitly.
   - Keep the **core entity consistent** across the title, H1, and intro (e.g. "Uploadcare", "BullMQ").
   - **Define supporting entities** in 1–3 plain sentences the first time they appear.
   - **State relationships** explicitly: "the Upload API returns a UUID", "BullMQ runs on Redis".
   - **Consistent terminology** — pick one term per concept and stick to it (no synonym rotation like
     "directory" then "folder" then "dir" for the same thing).
4. **Specificity over superlatives.** Vague claims ("powerful", "modern", "best-in-class", "blazing
   fast") are unverifiable and get ignored by AI. Replace with concrete constraints and outcomes:
   "uploads files up to 5 TB", "returns a CDN URL with no server storage". Specificity is a proxy for
   accuracy.
5. **No unresolved hedging.** "It depends" is only a problem when left hanging. Name the condition and
   answer it: **"For [situation], [answer]; for [other situation], [other answer]."** Replace "maybe /
   it's possible / some users might" with direct statements.
6. **Modular, chunkable sections.** Each `##` section does one job and stands on its own: a direct
   mini-answer up front, the supporting explanation (and code breakdown) next to it, then closure. A
   reader — or an AI — should be able to lift one section and have it make sense without the rest. (The
   author's "The code above:" breakdown already supports this.)
7. **Query-shaped headings.** Phrase H2/H3 the way a reader would search: real questions or keyword
   phrases ("How to upload a file to Uploadcare", "Why is `request.FILES` empty?") rather than cute or
   vague labels.
8. **Evidence anchors + time safety.** Link the official docs/spec when you make a technical claim.
   Put dates on anything that changes (pricing, version behavior, limits) so the page reads as current
   and verifiable. Prefer "as of <version/date>" over "currently".

## Apply for posts meant to rank or be cited (most published tutorials)

9. **Semantic depth — cover the full query set.** Depth, not length, is the visibility driver. Beyond
   the main task, answer the predictable follow-ups in their own sections: common errors, alternatives,
   when-to-use, limits. A page that only covers the happy path lacks depth.
10. **Q → A → E (semantic triple) for key sections and every FAQ.** Question (the sub-query) → direct
    extractable Answer → Expansion (context, constraints, use cases). This gives AI three clean things
    to quote.
11. **FAQ module — 3–5 real questions.** Use actual "People Also Ask"-style queries. Open each answer
    with the direct word ("Yes," / "No,") or the "For [situation], [answer]" pattern — then one short
    paragraph. (This is the author's existing FAQ habit, tightened.)
12. **A liftable definition — for unfamiliar entities, NOT the host brand.** Somewhere early, define a
    core entity the reader may not know in 1–3 sentences that stand alone as a citable answer. BUT do
    not define the product whose own blog you're writing for — its audience already knows it. On the
    Uploadcare blog, never write "Uploadcare is a file-handling platform that …"; just use Uploadcare in
    context. Define the *third-party* or less-obvious entities instead (a specific API, an n8n node, a
    third-party service), and explain the host product's relevant *feature mechanics* where they carry
    real information (e.g. how a transformation URL or an async add-on works) rather than defining the
    brand itself.
13. **Key takeaways (optional but strong).** A scannable 3–5 bullet summary that works as a standalone
    answer object — good near the top or in the conclusion.
14. **Information gain — the biggest GEO lever.** Include at least one thing an AI *cannot* generate
    from generic training data: a real gotcha you hit, version-specific behavior, a concrete benchmark
    or measured result, an exact config that works, a screenshot of real output. Original, first-hand,
    verifiable detail is what makes a page the citation target rather than one more synthetic rewrite.

## Metadata (frontmatter / title / description)

The title, meta description, H1, and first heading are the fastest classification signals. Writers
control them.
- **Title/H1:** lead with the **entity and the job**, not an adjective. Good: "How to handle file
  uploads in a Django view with Uploadcare". Bad: "Powerful, modern file handling made easy".
- **Meta description (~150–160 chars):** name the entity and the specific capabilities/outcome, matching
  query intent — not "easy and powerful…". Specific features communicate recency better than adjectives.
- Match the heading/format to the query type (how-to → steps; "X vs Y" → comparison table).

## Structured data (when the platform supports it)

Schema.org JSON-LD makes content type explicit to machines. Where the publishing platform allows it,
suggest **HowTo** (step tutorials), **FAQPage** (the FAQ section), or **Article** markup. This is a
publishing/tech step, not prose — flag it as a recommendation rather than writing it inline unless asked.

## Freshness (for updates, not new posts)

AI strongly prefers recent content — most cited pages were updated within ~12 months, and per-engine
windows are tighter and differ (ChatGPT leans toward very recent content; Claude favors roughly the
last ~10 weeks). Treat these as priors, not promises — don't claim universal results. When updating an
existing tutorial, add real new information (new data, corrected claims, new sub-topics) and bump the
visible "last updated" date — don't just paraphrase, which AI detects as a superficial rewrite.

## Honest caveats (keep these so they're never lost)

- **Never fabricate data.** Statistics — especially first-party numbers — must be real and verified. A
  confident invented number is worse than none. Use `[VERIFY: …]` placeholders and flag them to the author.
- **Per-engine behavior differs.** Optimization that helps in one assistant may not transfer to another;
  engines draw on different source ecosystems and define recency differently.
- **It's correlational and non-deterministic.** The same prompt yields different answers across runs.
  Treat these levers as priors, then measure actual citation share with a tracking tool over a 30–90 day
  window rather than asserting success.

## What NOT to do (conflicts with the author's voice — resolve toward voice)

- The playbook's example product copy is clinical and marketing-flavored. Keep the author's warm,
  pair-programming tone; apply only the *structural and specificity* principles.
- "Answer-first" never means a long BLUF pain paragraph. Keep the intro short (1–3 sentences).
- Don't strip the teaching warmth to sound like a spec. Specific + friendly is the target.
