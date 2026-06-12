---
name: use-katana
description: Test the project against its katas (.katana/*.md) — report violations per kata, optionally fix them. Use when the user wants to check, audit, or verify the project against its katas, or runs /use-katana [kata-name] [--fix] [--verbose].
---

# use-katana

1. Read `.katana/*.md`. No dir → say so and offer to create a starter kata. If an argument names a kata (e.g. `security`), test only that one.
2. Rules are the `- ` bullet lines only; headings, prose, blank lines are commentary — context for reading rules, never tested. Index rules by bullet position: `security#3` = 3rd bullet of `security.md`. Derived at report time, never written to files. If a rule carries a user-written ID like `[S1]`, use that instead.
3. Blade check first: test each kata against `kata.md` if present (else the canonical form: one perspective, checkable `- ` rules, prose as commentary). Report malformed rules — never guess at them.
4. Test the codebase against every rule of every kata — except `kata.md`, the spec for katas, not the code: holds = ✅, violated = ❌; a violated preference rule (`prefer …`, `avoid … where possible`) = ⚠️, satisfied = ✅. Rule references something no longer in the project = 👻 (stale). With several katas, launch one subagent per kata, all in one parallel batch — never sequentially; one perspective per context.
5. Report one table per kata — rule (`kata#n` + quoted text) | verdict ✅/⚠️/❌/👻 | finding (`file:line` + one-line why). Default: only ⚠️/❌/👻 rows; a clean kata gets no table. With `--verbose`: every rule. A kata holds when it has no ❌. After all katas, one summary table — kata | ✅/⚠️/❌/👻 counts | holds 🗡️ or ❌. End with: `🗡️ tameshigiri: N/M katas hold`.
6. Only with `--fix`: fix the ❌ findings, re-test, report again. Never fix without it.
