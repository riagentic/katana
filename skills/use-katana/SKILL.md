---
name: use-katana
description: Test the project against its katas (.katana/*.md) — report violations per kata, optionally fix them. Use when the user wants to check, audit, or verify the project against its katas, add a rule to them, or runs /use-katana [kata-name | new] [--add "rule"] [--fix] [--verbose].
metadata:
  version: "0.1.0"
---

# use-katana

Every run is a fresh tameshigiri: earlier verdicts, conversation memory and "checked recently" are void. Re-earn every verdict from the current files.

Without `--fix`, change nothing — the one exception is filing rules (step 7).

1. **Scope.** Read `.katana/*.md`.
   - no argument → every kata, `new.md` included
   - a kata name (`security`) → that kata only; no such file → say so, list the katas, stop
   - `new` → the rules in `new.md`, the intake tray, then file them (step 7)
   - `--add "rule"` → that one rule, then file it (step 7)

   No `.katana/` → say so and offer a starter kata; with `--add`, just carry on.
2. **Rules** are the `- ` lines only. Headings, prose and blank lines are context for judging, never tested. Number them by position: `security#3` = 3rd bullet of `security.md`; a user-written ID like `[S1]` wins. Never write numbers into files.
3. **Blade check.** Check each kata in scope against `kata.md`, or if absent: one perspective, one checkable rule per line. Malformed rule → 🔧 + reason, not tested, never guessed at. `kata.md` is the spec for katas: never itself tested, never counted. A kata without rules is skipped and not counted.
4. **Test** the project against every remaining rule. Several katas → one fresh subagent per kata, all in one parallel batch, told to report and edit nothing; retry a failed one once.
   - ✅ holds — only after opening the files the rule governs, citing what was seen
   - ❌ hard rule violated · ⚠️ preference (`prefer …`, `avoid … where possible`) violated
   - can't verify → ❌ or ⚠️ likewise, marked `unverified` with the doubt; never ✅
   - 👻 stale — the rule is about something no longer in the project

   Many locations → the main `file:line` + `(+N others)`.
5. **Report.**
   - per kata, a table: rule (`kata#n` + quoted text) | verdict | `file:line` + one-line why. Skip ✅ rows, and tables left empty, unless `--verbose`
   - several katas → a summary table: kata | count per verdict | 🗡️ or ❌. A kata holds when it was tested and has no ❌; one whose subagent failed twice is `untested` and does not hold
   - ⚔️ two katas demanding opposite things in the same place
   - dull blades, if any: rules too vague to judge, with a sharper wording
   - the hone: the one smallest improvement worth making now, `file:line` + what changes — even when all katas hold; omit only if nothing would help
   - last line: `🗡️ tameshigiri: N/M katas hold`
6. **Fix** — only with `--fix`: fix every confirmed ❌, apply the hone and the sharper wordings, then re-test the same scope once and report again. Minimal diff, keep intent. Leave `unverified` and ⚔️ to the user. Delete code only once shown to be unused.
7. **File** — only for `new` and `--add`, last. Append each rule to the existing kata whose perspective fits (never `kata.md` or `new.md`); none fits → create `.katana/<perspective>.md` with a `# <perspective>` heading. A violated rule is still filed: it's the code that fails, not the rule. Don't file 🔧, 👻 or duplicates of an existing rule; say why. Remove filed and duplicate rules from `new.md`, keep the rest. Say where each rule went.
