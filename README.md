<p align="center"><img src="katana.svg" width="384" alt="katana"></p>

# katana 🗡️

A **kata** is one form your project must hold — one perspective, one rule per line, one file in `.katana/`.
`/use-katana` tests the project against your katas and reports what broke, with `file:line`.

## Install

A skill for [Claude Code](https://claude.com/claude-code). From a clone of this repo:

```sh
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/use-katana" ~/.claude/skills/
# or, to pin this version: cp -r "$PWD/skills/use-katana" ~/.claude/skills/
```

## Katas

`.katana/security.md`:

```md
# security

Internal tool behind a VPN — judge accordingly.

- no secrets in the repo
- every SQL query is parameterized
- prefer short-lived tokens
```

- every `- ` line is a rule; `prefer …` or `avoid … where possible` makes it a preference (⚠️, not ❌)
- everything else is commentary: it guides the judging, it is never tested
- one perspective per file, ~one screen: `techstack.md`, `features.md`, `goals.md`…
- reuse: copy general katas between projects
- optional: copy [`kata.md`](.katana/kata.md), the spec your katas themselves are checked against

## Use

- `/use-katana` → test everything (several katas: one subagent each), report findings + one small improvement worth making
- `/use-katana security` → one kata
- `/use-katana --add "rule"` → test one new rule, then file it in the kata it fits
- `/use-katana new` → the same for every rule waiting in `.katana/new.md`
- `--fix` → also fix ❌, apply the improvement and sharpen vague rules; without it, your code is never touched
- `--verbose` → show ✅ rules too

Every run starts from scratch, and a ✅ needs cited evidence.

## Automate (optional)

Manual is the default — pick the cadence your token budget likes:

- periodic, while you work: `/loop 1h /use-katana`
- a nudge, no tokens — a Stop hook in `.claude/settings.json`, shown when changes are uncommitted:
  `{"hooks":{"Stop":[{"hooks":[{"type":"command","command":"test -z \"$(git status --porcelain)\" || echo '{\"systemMessage\":\"🗡️ uncommitted changes — consider /use-katana\"}'"}]}]}}`
- per PR: `claude -p "/use-katana"` in CI, with the skill committed to the project's `.claude/skills/` — it prints the report, it doesn't fail the build
