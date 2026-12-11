# dev-tutorial-voice

A Claude Skill for writing and editing developer-facing tutorials, how-to guides, and technical blog posts in a consistent, friendly, hands-on pair-programming voice — with the [Google developer documentation style guide](https://developers.google.com/style) layered on for mechanics, and SEO/GEO practices baked in so posts rank on Google and get cited by AI answer engines.

## What it does

The skill triggers whenever you ask Claude to draft, rewrite, edit, polish, "make it sound like me," or "SEO/GEO optimize" a developer tutorial, how-to, integration guide, getting-started doc, or technical blog post — even without the words "voice" or "style." It also covers developer-facing decision and cost articles (build vs buy, choosing a service, TCO guides). It does **not** apply to reference API docs, marketing copy, changelogs, or non-technical prose.

The signature habit it enforces is the **post-code explanation**: introduce a code block with a lead-in ending in a colon, then break it down in a short bulleted list ("The code above:").

## What's in here

```
dev-tutorial-voice.skill          # packaged skill (zip); the shareable artifact
dev-tutorial-voice/
├── SKILL.md                      # core principles + the signature moves
└── references/
    ├── voice-examples.md         # annotated examples of every pattern
    ├── google-style-wordlist.md  # Google word list + editorial rules
    ├── seo-geo.md                # answer-first / entity / information-gain techniques
    └── decision-articles.md      # build vs buy, comparison, and cost articles
```

The unpacked folder is committed so the skill is readable, diffable, and reviewable via pull request directly on GitHub. The `.skill` file is the same content zipped, for one-step installs.

## Install

The easiest way to install is double-click the `dev-tutorial-voice.skill` file and this will open the skill in your default Claude app to install it.

You can also install it manually:

**Claude Code**

```bash
# from the repo root, copy the skill folder into your skills directory
mkdir -p ~/.claude/skills
cp -R dev-tutorial-voice ~/.claude/skills/
```

Or scope it to a single project by copying into that project's `.claude/skills/` folder instead.

**Claude apps (desktop / web)**

Upload `dev-tutorial-voice.skill` through the skill-upload flow in settings. (If the uploader expects a `.zip`, rename the file's extension from `.skill` to `.zip` first.)

## Updating

Edit the files under `dev-tutorial-voice/`, then re-zip to refresh the packaged artifact:

```bash
cd dev-tutorial-voice-skill        # repo root
rm -f dev-tutorial-voice.skill
( cd . && zip -r -q dev-tutorial-voice.skill dev-tutorial-voice )
```

## Contributing

Open a PR against the files in `dev-tutorial-voice/`. Keep `SKILL.md` lean and push detail into `references/` so it only loads when relevant.
