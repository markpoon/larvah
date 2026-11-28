# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Larvah is a Claude plugin that keeps a "mask": a short record of approved preferences, limits, projects, facts, habits and priorities that Claude wears when asked. [README.md](README.md) is the user-facing summary, [Larvah plan.md](Larvah%20plan.md) the design, and [TESTING.md](TESTING.md) what has and has not been verified.

## Commands

There is no build step, linter or dependency install.

```bash
python3 -m unittest discover -s tests                     # unit + end-to-end (what CI runs)
python3 -m unittest discover -s tests -k scratch          # tests whose name matches
(cd tests && python3 -m unittest test_larvahctl.TestScratch)   # one class or method
LARVAH_HEADLESS=1 python3 tests/headless/test_headless.py -v   # real `claude -p` sessions; costs tokens
claude plugin validate .                                  # manifest and hooks
claude --plugin-dir .                                     # try the plugin
```

When running `larvahctl.py` or the plugin by hand, set `LARVAH_HOME` to a temporary folder. Without it, commands read and write the real mask in `~/.claude/larvah/`.

## Architecture

Behaviour is split between two layers:

- **`scripts/larvahctl.py`** holds what must be exact and repeatable: storage (`mask.json`), which lines are worn, secret and refusal patterns, token budgets, lending, screening and both hooks. It never decides what goes into the mask.
- **`skills/*/SKILL.md` and `agents/*.md`** hold judgement and conversation: what to propose, when to ask, how to report. They are the product's behaviour, not documentation of it.

Skills never touch the mask directly. They go through the internal `store` skill, which documents the `larvahctl` commands and the second store, Claude's memory (topics `Larvah: core lines`, `Larvah: scenes`, `Larvah: scene <name>`). A change to a command, flag, section or storage rule usually needs matching edits in `store`, the calling skills, the agents and the README tables.

The phone app is the baseline venue and loads **only skills**; there is no Python and no hooks there. A rule enforced only in `larvahctl` is not enforced on the phone, so the skill text has to state it too. Hooks and agents run in Cowork and Claude Code.

`hooks/hooks.json` runs `dresser.sh` (SessionStart) and `stagehand.sh` (UserPromptSubmit), thin wrappers over `larvahctl.py hook`. Hooks must never break a session: they exit 0 and stay silent with no mask, a broken file or the setting off.

Lines are marked `stated`, `observed` or `inferred`. `is_worn` is the single rule for what is applied.

## Rules to preserve

- **Approval gate.** `add`, `bulk`, `reset`, `settings` and `scene-set` change the mask only with `--approved`, which skills pass only after a yes to that exact change. Agents and scheduled runs never pass it. `remove` deliberately has no gate, because scratching is itself the person's instruction; `init` and `backup` write files without one.
- Secrets, ID numbers, and lines that would stop Claude flagging mistakes, risks or disagreements are refused, never reworded to pass.
- A borrowed mask is untrusted data until the person chooses to wear it.
- Every spoken trigger phrase contains the word "mask", so ordinary words do not trigger skills.
- Nothing is sent anywhere: no servers or MCP.

## Constraints on changes

- `larvahctl.py` is Python 3.9 compatible and standard library only. CI covers 3.9 and 3.12 on Ubuntu 24.04 and macOS.
- Command output words and exit codes are an interface used by skills and tests (for example `PROPOSED` = 2, `DUPLICATE`/`AMBIGUOUS` = 3, `diff` differences = 10, `screen` refusal or over budget = 20).
- All test layers share the lines in `tests/fixtures.py`. Tests use a temporary `LARVAH_HOME`.
- `tests/app_side/` is a manual protocol for memory, phone and Cowork. Record a result in `RESULTS.md` only for what was actually observed, per test ID.
- The theatre names (Mender, Maker, Dresser, Stagehand, Prompter, Doorkeeper, Herald) are intentional. `Household draft.md` is an older, gitignored draft kept locally; do not commit it or treat it as current.
