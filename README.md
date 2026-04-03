# Laws of UX — Claude Code Plugin

A Claude Code plugin that reviews frontend code against **30 Laws of UX** from [lawsofux.com](https://lawsofux.com/) by Jon Yablonski.

## Install

### Option 1: As a Plugin (full features: commands, agent, hooks)

```bash
/plugin marketplace add ForgePlan/laws-of-ux
/plugin install laws-of-ux@forgeplan-plugins
```

### Option 2: As a Skill via skills.sh (knowledge base only)

```bash
npx skills add ForgePlan/laws-of-ux -g
```

## What you get

| Feature | Plugin | Skill |
|---|---|---|
| `/ux-review` — full UX code review | Yes | No |
| `/ux-law [name]` — law lookup | Yes | No |
| UX Reviewer Agent (auto-activates) | Yes | No |
| Auto-hints on Write/Edit | Yes | No |
| 30 UX Laws knowledge base | Yes | Yes |
| 9 Code Patterns with examples | Yes | Yes |

## Usage

```
> /ux-review                    # Review all frontend files
> /ux-law fitts                 # Look up Fitts's Law
> /ux-law                       # Show all 30 laws
```

The UX Reviewer agent automatically activates when you work on frontend tasks (HTML, CSS, React, Vue, etc.).

## Laws covered (30)

### Heuristics (4)
Aesthetic-Usability Effect, Choice Overload, Fitts's Law, Hick's Law

### Cognitive (10)
Chunking, Cognitive Bias, Cognitive Load, Flow, Miller's Law, Paradox of Active User, Selective Attention, Serial Position Effect, Von Restorff Effect, Working Memory

### Gestalt (6)
Law of Common Region, Law of Proximity, Law of Prägnanz, Law of Similarity, Law of Uniform Connectedness, Mental Model

### Principles (10)
Doherty Threshold, Goal-Gradient Effect, Jakob's Law, Occam's Razor, Pareto Principle, Parkinson's Law, Peak-End Rule, Postel's Law, Tesler's Law, Zeigarnik Effect

## Code Patterns (9 files)

| Pattern | What it checks |
|---|---|
| Touch Targets | Min 44x44px, spacing, click areas |
| Navigation & Choices | Max 7 nav items, progressive disclosure |
| Content Grouping | Proximity ratios, visual regions |
| Information Density | Form chunking, input masks |
| Response Time | 400ms threshold, skeletons |
| Visual Hierarchy | CTA contrast, typography |
| User Expectations | Standard patterns, Postel's Law |
| Motivation & Progress | Progress bars, Zeigarnik |
| Simplicity | Occam's Razor, smart defaults |

## Architecture

Built as **agentic RAG** — the agent navigates a section hierarchy, loading only relevant laws into context (~300 lines at a time).

## Credits

- **UX Laws**: [Jon Yablonski](https://jonyablonski.com/) — [lawsofux.com](https://lawsofux.com/)
- **Plugin**: [ForgePlan](https://github.com/ForgePlan)

## License

MIT
