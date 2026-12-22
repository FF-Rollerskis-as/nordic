# nordic

Version-controlled home for FF Rollerskis Claude Code skills.

Each top-level folder is a Claude Code plugin containing one skill:

| Plugin | Purpose |
| --- | --- |
| `blog-producer` | Publish-ready blog posts for ffskis.com / ffskis.no |
| `keynote-builder` | Keynote-presentasjoner og manus for Henrik |
| `gmail-summary` | Filter, prioritize, and draft replies for recent Gmail |
| `ai-fomo-summarizer` | Score AI product announcements for personal relevance |

## Layout

```
<plugin>/
├── .claude-plugin/plugin.json   # plugin manifest
└── skills/<plugin>/SKILL.md     # skill content (YAML frontmatter + body)
```

## Edit a skill

Edit the `SKILL.md`. The YAML frontmatter at the top controls the name and trigger description. Keep the `name` field in sync with the folder name and `plugin.json`.

## Branches

- `main` — released skills
- `claude/*` — in-progress edits from Claude Code sessions
