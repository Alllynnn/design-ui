# design-ui

Agent skill for polished, non-generic UI: design tokens, typography, surfaces, motion, and anti-slop rules.

面向落地页、仪表盘、表单、导航和游戏 DOM overlay 的设计 skill。目标是做出有意图、克制、像产品而不是模板的界面。

## Install

Copy this repo into your agent's skills folder:

```bash
# Claude Code / compatible agents
git clone https://github.com/Alllynnn/design-ui.git ~/.claude/skills/design-ui

# Cursor
git clone https://github.com/Alllynnn/design-ui.git .cursor/skills/design-ui

# Codex / generic
git clone https://github.com/Alllynnn/design-ui.git .agents/skills/design-ui
```

Or clone once and symlink.

The agent should load `SKILL.md` and pull `references/` on demand.

## What's inside

| File | Role |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Entry: tokens, rubric, anti-slop, layout, motion, checklist |
| [`references/refined-ui.md`](references/refined-ui.md) | Full product-chrome system |
| [`references/typography.md`](references/typography.md) | Type wrapping, smoothing, tabular nums |
| [`references/surfaces.md`](references/surfaces.md) | Concentric radius, shadows, hit areas |
| [`references/animations.md`](references/animations.md) | Interruptible motion, enter/exit, press scale |
| [`references/performance.md`](references/performance.md) | Transition specificity, compositing |

## Stack it assumes

React + Tailwind v4 + [shadcn/ui](https://ui.shadcn.com/) / Radix. The visual rules still apply to plain HTML/CSS.

## License

MIT
