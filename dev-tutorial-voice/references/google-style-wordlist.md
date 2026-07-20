# Google developer documentation style — word list and editorial rules

Source: Google developer documentation style guide (developers.google.com/style). This is the
authoritative lookup for word choice, inclusive language, timeless writing, and formatting. When the
author's voice and these rules conflict on *tone* (warmth, "let's", light celebration, a few familiar
figures of speech), keep the voice. Apply everything here for word choice, inclusive language, timeless
phrasing, and mechanics. When unsure about a term not listed here, default to Merriam-Webster's first
spelling.

## Table of contents
1. Word choice (use / avoid / replace)
2. Inclusive and bias-free language
3. Timeless documentation
4. UI, interaction, and procedures
5. Punctuation and mechanics
6. Abbreviations, capitalization, numbers
7. Spelling of common technical terms

---

## 1. Word choice

Prefer the simple, direct word. Replace the left with the right.

- **allows you to / enables you to** → **lets you**. ("The API lets you detect features," not "allows you to.")
- **abort, kill, terminate** (generic) → **stop, exit, cancel, end**.
- **leverage** → **use**, **build on**, **take advantage of**.
- **utilize / utilization** → **use** (keep *utilization* only for quantity of a resource used, e.g. CPU utilization).
- **via** → **with**, **through**, **by using**.
- **in order to** → **to**.
- **e.g.** → **for example**. **i.e.** → **that is**. **etc. / and so on** → rephrase ("such as…", "including…").
- **simple, simply, easy, easily, quick, quickly, just** → usually delete; they assume the reader's experience.
- **execute** (when you mean run) → **run**.
- **comprise** → **consist of**, **contain**, **include**.
- **impact** (verb) → **affect**. Use *impact* only as a noun.
- **since** (causal) → **because**. **as** (causal) → **because**. **while** (contrast) → **although**.
- **once** (meaning after) → **after**.
- **desire/desired, wish** → **want**, **need**.
- **performant** → a precise term (e.g. *fast*, *accurate*).
- **functionality** (often) → **features** or **capabilities**.
- **please** → omit in normal instructions. **please note / note that** → just state it, or use a **Note:** callout.
- **will / would** → present tense ("The process takes 30 minutes," not "will take").
- **currently, now, presently, as of this writing** → omit (implied); see Timeless docs.
- **and/or** → rephrase ("A, B, or both").
- **access** (verb) → **see**, **edit**, **find**, **use**, **view**.
- **actionable** → "that you can act on" or "useful".
- **agnostic** → **platform-independent** (or precise term).
- **spin up** → **create**, **start**. **dojo, guru, ninja, sherpa, rockstar** → **expert**, etc.
- **CLI** (generic) → name the specific tool. **regex** → **regular expression**. **repo** → **repository**. **config** (prose) → **configuration**.
- **Modal verbs**: *can* = ability/permission/possible outcome; *might* = possibility; *must* = requirement; avoid *should* (ambiguous), *may* (reserve for policy/legal), *could*, *would*.
- **for instance** → **for example** (avoids clash with "instance"). **such as / like / including** introduce non-exhaustive lists — don't add *etc.*

## 2. Inclusive and bias-free language

- **blacklist / whitelist / graylist** → **denylist / blocklist / excludelist**; **allowlist / safelist / trustlist**; **provisional list**. Don't use these as verbs — rewrite ("add it to the denylist", not "denylist it"). If code literally uses the word, quote it as code only.
- **master / slave** → **primary/replica, primary/secondary, controller/worker, leader/follower, main, original**. Never use *master* with *slave*.
- **sanity check** → **quick check**, **confidence check**, **validation**.
- **dummy** (placeholder) → **placeholder**. **dummy variable** → **indicator/Boolean variable**.
- **grandfathered** → **legacy**, **exempt**, **made an exception**.
- **first-class / first-class citizen** → a precise term (*higher-order*, *built-in*, *full access*).
- **man-hours** → **person-hours**; **manned** → **staffed/crewed**; **manmade** → **synthetic/manufactured**; **manpower** → **workforce/staff**.
- **guys / you guys** → **everyone**, **folks**.
- **he/she, (s)he** → singular **they/their**. Don't use gendered pronouns for a generic person.
- **crazy, insane, lame, crippled, gimp, dumb (down)** → precise non-figurative terms (*complex*, *unexpected*, *slowed*, *simplify*).
- **blind to / blind eye** → **ignore**, **unaware of**. People: "person who is blind", "screen reader user".
- **native** (people) → avoid; (software) → **built-in**.
- **male/female adapter** → **plug/socket**.
- **man-in-the-middle** → **on-path attacker** / **person-in-the-middle (PITM)**.
- **black hat / white hat / gray hat** → **illegal/unethical/in violation**, or **legal/ethical**.
- **black box / white box / gray box testing** → **opaque-box / clear-box / translucent-box** (or describe it).
- **war room** → **incident response / situation room**. **brown bag** → **lunch and learn / learning session**.
- **tribal knowledge** → **institutional knowledge**. **pets vs. cattle** → **persistent vs. dynamic**.
- Avoid **figurative/violent metaphors**: *blast radius* → *affected area*; *hang* → *stop responding*; *nuke* → *remove*. (Tone exception: a couple of mild, widely-understood idioms the author uses sparingly are fine — see SKILL.md conflict rule.)

## 3. Timeless documentation

Docs are read long after they're written. Cut words that age:

- **currently, now, presently, at present, as of this writing, soon, eventually, in the future, latest, new/newer** → omit, or anchor to a version number or date ("In version 2.2 and later…").
- **does not yet / not yet** → "doesn't support" (state the present fact).
- Don't pre-announce roadmap ("will soon support").

## 4. UI, interaction, and procedures

- **click** (mouse): "Click **OK**", not "click on". Hyphenate *right-click*, *double-click*. Touch device → **tap**. Mechanical key/button → **press**.
- **enter** text (not *type*, since users may paste or dictate); reserve *type* when typing specifically matters.
- **select** a checkbox / **clear** a checkbox (not check/uncheck/deselect/tick).
- **hold the pointer over** (not *hover* / *mouse over*).
- **see** for cross-references ("For more information, see…"). Use **about**, not **on** ("information about indexes").
- **enable / turn on**; **disable** only for features, not "broken". Avoid directional UI language (*above/below/left-nav*); write accessibly.
- **dialog** (not *dialog box / pop-up*). **menu / list** (drop *drop-down* unless needed). **box / field** (not *text box*).
- Don't use **click here** or other vague link text — link descriptive words.

## 5. Punctuation and mechanics

- **Em dash (—)** is not a hyphen (-). Use em dashes sparingly for appositives; don't lean on them as a default connector. No spaces around em dashes in Google style.
- **for example,** and **that is,** take a following comma.
- **Serial (Oxford) comma**: use it.
- **then** in if/then: keep the helper word in technical writing ("If X, then do Y").
- Avoid **&** for *and* in prose. Avoid **/** for *and/or* and for rates (use *per*, or *requests per second*).
- **data** is singular/mass ("the data is", "less data").
- Don't start a sentence with a lowercase code term if avoidable; otherwise keep code capitalization.

## 6. Abbreviations, capitalization, numbers

- Spell out an abbreviation on first use unless it's well known (API, CPU, HTTP, OS, AI, REST). Don't expand REST.
- Sentence case for headings and UI labels by default (also Google's preference). Match the publication if it uses Title Case.
- **US** (not U.S.). **email** (not e-mail). **internet, web** lowercase. **+** with numbers OK informally; spell out *and so on* avoidance applies.
- Numbers: follow the venue; Google spells out zero through nine in prose and uses numerals for 10+ (and always numerals with units).
- Articles before abbreviations follow sound: **an SQL**? No — Google says "a SQL" (pronounced "sequel"); "an SDK", "a URL". Use the spoken sound.

## 7. Spelling of common technical terms (close vs. hyphenate)

backend, frontend (not back-end/front-end) · codebase · datastore · data type (two words) · data center (two words) · filename · file system (two words) · hostname · namespace · runtime (noun) · timestamp · lifecycle · ecommerce · email · website, web server, web page · open source (noun) / open-source (adj.) · setup (noun) / set up (verb) · login (noun) / log in (verb) — but prefer **sign in** · on-premises (not on-premise) · read-only (hyphenate) · third party (noun) / third-party (adj.) · hardcode · plugin (noun) / plug in (verb) · Markdown (capital M) · Unicode · UTF-8.

When a term isn't here, check Merriam-Webster and use the first spelling.
