# Decision and cost articles (build vs buy, choosing a service, TCO guides)

These articles help a reader decide something rather than build something. There's no code to break
down and no steps to click through, but they should still sound like the author: plain, direct, and
explained simply. Learned from the "Build vs buy file upload infrastructure" post (December 2026). The
published post (`content/2026-12-07-build-vs-buy-file-upload/index.mdx` in the blog repo) shows every
rule below in practice.

## Voice

- **Keep the tutorial intro promise.** "In this guide, you'll learn how to estimate…" followed by
  "By the end, you'll have…" still works, because the reader still leaves with something (a worksheet,
  a checklist, a decision).
- **Explain simply, in full sentences.** Flowing "so" and "because" sentences, the way the
  `best-video-cdn-providers` post reads, beat clipped fragments and stacked colons.
- **Plain words over clever ones.** "Maintenance", not "upkeep". "Keep it running", not "operational
  burden". If a word makes the reader translate it, swap it.

## Define what readers don't know, not what they do

- **Define unfamiliar terms once, in plain words, where they first appear.** "An air-gapped
  deployment, where your system runs on a network with no connection to the internet" is right.
  "Egress, which is the fee your cloud provider charges when data leaves its network" is right.
- **Don't define terms the developer audience already knows.** Presigned URL, transcoding, CDN, and
  S3 need no explanation on this blog. Explaining them reads as padding and as AI-written.

## Keep it from reading like marketing

- **Vendor-neutral first, product second.** Describe what *any* managed service should cover, then use
  the host product as an example: "Uploadcare, for example, offers…", "a managed file platform like
  Uploadcare".
- **No competitor names.** Say "a platform like Uploadcare" or "other tools" instead of naming rivals,
  even when a case study names them.
- **Give the "build" side a fair hearing.** Include a section on when building is the right call, and
  hold the "buy" side to the same standard (usage pricing, integration and review time, exit cost).
- **No sales CTA.** Don't end with "book a demo" or "bring your worksheet to our team".
- **Don't claim the product is faster or cheaper than it is.** Timing and pricing claims must match the
  rest of the post and the case studies (for example, integration "a few hours to a day", not "hours to
  days", when the case studies say "a couple of hours" and "less than a day").

## Customer stories and quotes

- **Use a few, not one per section.** Customer names everywhere makes the post read like a brochure.
  One opening story, a short "what other teams reported" list, and two or three quotes is plenty.
- **Quotes go in blockquotes with an attribution line:**

  ```mdx
  > We can build internal tools, but the maintenance burden is just not worth it.
  >
  > — Maximillian Schwanekamp, CTO of Supervision Assist
  ```

  No "As X put it:" lead-in. The attribution line already says who spoke.
- **Check every quote and figure against the live case study** (`uploadcare.com/customers/<name>/`)
  before publishing. Quotes must be word for word, with the right name and title.
- **Label your own math.** "That's 12 to 24 engineer-weeks a year" makes it clear the number is
  worked out from the case study, not stated in it. Don't turn an inference into a claim the source
  doesn't make.
- **Unnamed anecdotes from sales calls** ("one team we spoke with…") can't be checked on the website.
  Keep them unnamed and flag them for the author to confirm.

## Numbers

- **Ranges, not point estimates.** "17 to 31 engineer-weeks" is honest. "24 engineer-weeks" pretends
  to a precision nobody has.
- **Show the inputs and the formula,** with sources for each input (for example, BLS wage data and the
  share of compensation that is wages), so the reader can swap in their own numbers.
- **Recompute every total** after any change, and check that counts match across sections (if the
  intro says six stages, the list and the diagram show six).
- **Don't double-count.** If a cost is already a worksheet row, don't add it again in the formula.

## Conclusion

Don't use the tutorial recap ("In this guide, you've learned…") or a next-steps list. Instead:

1. State what decides the choice, with the key number ("For a product that mostly handles images,
   that's 0.4 to 0.8 of an engineer every year").
2. Say when each option is the right one, in a sentence each.
3. End with a neutral next step the reader can take with their team ("fill in the worksheet with the
   engineers who would own the pipeline before you decide").
