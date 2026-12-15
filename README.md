# Pragma

Agent skills for pragmatic developers who care about quality and are mildly allergic to busywork.

Pragma helps Codex and Claude Code choose the simplest complete solution. Planning, testing, and review scale with the task to keep time and token overhead low.

Built on [Superpowers](https://github.com/obra/superpowers) and [Ponytail](https://github.com/DietrichGebert/ponytail), with a little inspiration from [Matt Pocock's skills](https://github.com/mattpocock/skills).

## Install

Requires Bash (Git Bash on native Windows). No Node.js or build step.

### Codex

```sh
codex plugin marketplace add ch1re/pragma
codex plugin add pragma@pragma
```

Open `/hooks` to review and trust the Pragma hook.

### Claude Code

```sh
claude plugin marketplace add ch1re/pragma
claude plugin install pragma@pragma
```

## Use

After installation, start a new session and describe your task as usual. Pragma selects relevant skills automatically, or you can request one by name.

A `SessionStart` hook loads `using-pragma`. Other skills and references load on demand. Your instructions and repository rules take precedence.

## Skills

| Skill | Purpose |
| --- | --- |
| [using-pragma](skills/using-pragma/SKILL.md) | Select and apply relevant skills. |
| [ponytail](skills/ponytail/SKILL.md) | Solve the whole problem with the least new code. |
| [design-grill](skills/design-grill/SKILL.md) | Clarify requirements and challenge design decisions. |
| [tests-first](skills/tests-first/SKILL.md) | Write meaningful tests and scale verification to risk. |
| [debugging](skills/debugging/SKILL.md) | Trace failures and regressions to their root causes. |
| [reviewing-code](skills/reviewing-code/SKILL.md) | Review changes, assess feedback, and audit repositories. |
| [delegating](skills/delegating/SKILL.md) | Decide when to delegate and coordinate subagents. |
| [research](skills/research/SKILL.md) | Answer questions using primary sources. |
| [prototype](skills/prototype/SKILL.md) | Test assumptions with focused experiments. |
| [agent-docs](skills/agent-docs/SKILL.md) | Write and audit skills, `AGENTS.md`, and related guidance. |
| [session-notes](skills/session-notes/SKILL.md) | Preserve task state for handoff and resumption. |
| [session-retro](skills/session-retro/SKILL.md) | Identify missed instructions, repeated work, and avoidable costs. |
| [pr-tickets](skills/pr-tickets/SKILL.md) | Draft concise titles and descriptions for PRs, MRs, and Jira tickets. |

MIT licensed. See [LICENSE](LICENSE) for terms and upstream attribution.
