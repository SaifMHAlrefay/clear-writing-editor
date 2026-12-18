# Clear Writing Editor

**Edit and structure emails, reports, proposals, notes and docs for real readers — plain language, editing passes, meaning preserved.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Writing). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

## What's inside

```
clear-writing-editor/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/change-log-format.md` | Reporting changes |
| `references/docs-types.md` | Documentation types (Diátaxis) |
| `references/editing-passes.md` | Editing passes (do them in this order) |
| `references/non-native-readers.md` | Writing for non-native and bilingual readers |
| `references/plain-language.md` | Plain language (ISO 24495-1:2023) |
| `references/sources.md` | Sources |
| `references/templates.md` | Templates |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/clear-writing-editor ~/.claude/skills/clear-writing-editor
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/clear-writing-editor .claude/skills/clear-writing-editor
```

**Claude.ai / Claude desktop app**: download [`dist/clear-writing-editor.skill`](dist/clear-writing-editor.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Make this email shorter and clearer.

> Turn these notes into a one-page report for my manager.

> Proofread my cover letter without changing my voice.

> Restructure this README; it mixes a tutorial with reference material.

> Rewrite this for readers whose first language isn't English.

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
