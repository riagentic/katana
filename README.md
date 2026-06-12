<p align="center"><img src="katana.svg" width="384" alt="katana"></p>

# katana 🗡️

A **kata** is one form your project must hold — one perspective, one rule per line, one file in `.katana/`.
`/use-katana` tests the code against your katas (`kata.md` is the spec for the katas themselves).

## Katas

- e.g. `.katana/security.md`, `.katana/techstack.md`, `.katana/features.md` — one perspective each, ~one screen
- every `- ` line is a rule — write `prefer …` when it's a preference; prose and headings are commentary
- `.katana/goals.md` — goals are rules like any kata: hard ones plain, directional ones `prefer …`
- reuse: copy general katas between projects

## Use

- `/use-katana` → findings
- `/use-katana security` → one kata
- `/use-katana --fix` → fix ❌
- `/use-katana --verbose` → every rule

## Install

Copy `skills/use-katana/` into `~/.claude/skills/`.

## Automate (optional)

Manual is the default — pick the cadence your token budget likes:

- periodic, while you work: `/loop 1h /use-katana`
- nudge, ~0 tokens — Stop hook in `.claude/settings.json` reminds you when changes are uncommitted:
  `{"hooks":{"Stop":[{"hooks":[{"type":"command","command":"git diff --quiet HEAD || echo '🗡️ uncommitted changes — consider /use-katana'"}]}]}}`
- per PR, off your session: `claude -p "/use-katana"` in CI
