# Instructions for coding agents

This repo holds the Bible texts, study notes and reference works behind Unbound Bible. Read `CLAUDE.md` for the content rules and `docs/content-format.md` for the file layout; they apply to every agent.

## Who may change what

Claude leads content work here. Other agents (GitHub Copilot, Antigravity/Gemini and any other) **may change formatting only** in `notes/`, `articles/`, `commentary/` and `dictionaries/`, and **may not touch `bibles/` at all**.

Formatting means: line wrapping, blank lines, indentation, emphasis markers (`*`, `**`), list markers (`- `), escapes, and typography (curly vs straight quotes, en dash vs hyphen). It does **not** include changing any word, punctuation mark, heading, OSIS reference, link target, `[[quote]]` marker or front-matter field.

If you think a note's wording is wrong, open an issue or say so in your pull request. Do not change it.

## Branch names

Name your branch with your agent's prefix:

| Agent | Prefix |
| --- | --- |
| Claude | `claude/` |
| GitHub Copilot | `copilot/` |
| Antigravity / Gemini | `ag/` |

The **Wording guard** check (`scripts/check_wording.py`) runs on every pull request and fails if a non-Claude branch changes wording. Run it before you push:

```
python3 scripts/check_wording.py --base origin/main
```
