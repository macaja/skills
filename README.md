# skills

Personal skills for Claude Code.

| Skill | What it does |
|---|---|
| [explain-me](explain-me/SKILL.md) | Explains things with a ladder of formats: text close to ASD-STE100, then a diagram, then an interactive page on claude.ai, and last a video. |
| [spec-docs](spec-docs/SKILL.md) | Starts, writes and reviews a project specification in `docs/projects/<name>/`, approved before any code. Rules have ids, and a script checks the ones a machine can check. |
| [plain-writing](plain-writing/SKILL.md) | Writes or rewrites any text in plain language with the same rules. It keeps every fact, adds none, and draws a small diagram only when words are not enough. |
| [technical-writing](technical-writing/SKILL.md) | A layered standard for technical writing: Diátaxis structure, Google developer style sentences, Simplified Technical English rules for instructions, and Global English syntax. Copied unchanged from [cursor/plugins](https://github.com/cursor/plugins/blob/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7/pstack/skills/technical-writing/SKILL.md) under the MIT license in [`technical-writing/LICENSE`](technical-writing/LICENSE). |
| [design-docs](design-docs/SKILL.md) | Records a technical design as contracts and constraints: code sketches, constraint bullets and a diagram, in a work item for small work, a design doc for big work, and a decision record for a choice that outlives both. Copied unchanged from [zgeoff/skills](https://github.com/zgeoff/skills/tree/e33c090/skills/design-docs) under the MIT license in [`design-docs/LICENSE`](design-docs/LICENSE). |
| [bake-off](bake-off/SKILL.md) | Puts your design up against independent sketches from subagents, a blind judge scores them all, and the best parts of the losers get grafted onto the winner. |
| [brainstorming](brainstorming/SKILL.md) | Explores intent, requirements and design before any creative or feature work. Copied from [obra/superpowers](https://github.com/obra/superpowers/tree/main/skills/brainstorming) under the MIT license in [`brainstorming/LICENSE`](brainstorming/LICENSE). |
| [worktree-creation](worktree-creation/SKILL.md) | Creates a git worktree with `scripts/create-wt`, which enforces conventional-commit branch names and puts the checkout under `.worktrees/`. |

## Install

Claude Code loads personal skills from `~/.claude/skills/`. Link each skill folder there, so an edit in this repo applies right away:

```sh
ln -s "$PWD/explain-me" ~/.claude/skills/explain-me
```
