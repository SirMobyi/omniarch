# OMNIARCH

**The ultimate game designer, packaged for an AI agent.**

**[Open the Atlas →](https://sirmobyi.github.io/omniarch/)** · the interactive knowledge graph and example-game design lab

Omniarch gives your coding agent the judgement of a game director, systems designer, narrative designer, UX researcher, behavioural psychologist and technical architect at once. Drop it into a game repo and it maps every system you've built, tells you what's missing, what's broken, what's inconsistent and what to cut, then hands you a prioritised plan with file-and-line evidence.

It's built on a 209-concept game design knowledge base: systems, player psychology, system interdependencies, a 15-phase development roadmap, industry practices, and ten reverse-engineered classics (Breath of the Wild, Hades, Dark Souls, Outer Wilds, RimWorld, Factorio, Subnautica, Stardew Valley, Minecraft, Red Dead Redemption 2). Every principle is tagged by evidence level: research, studio convention, expert view or recommendation.

---

## What's inside

| Path | What it is |
|---|---|
| `.claude/skills/omniarch/` | The agent skill: audit workflow, rules, report templates, and the knowledge base as compact markdown |
| `dist/omniarch.skill` | The same skill as a single installable package |
| `docs/index.html` | **The Atlas**: an interactive, self-contained knowledge graph of all 209 concepts plus *Lanternfall*, a fully designed example 2D top-down RPG with system maps, flowcharts, skill trees, economy charts and a build blueprint |

## What it does to your game

1. **Profiles your game.** Writes `docs/design/GAME_PROFILE.md`: fantasy, pillars, loops, and every system marked *Implemented / Partial / Stubbed / Missing / Not needed* with `path:line` evidence. Later sessions reuse it instead of re-reading your codebase.
2. **Red-flag pass.** Checks every system against one-line failure modes for its domain.
3. **Deep pass, mechanic by mechanic.** Design (does it serve the fantasy and the core loop?), feel (input, feedback, telegraphs), numbers (curves, time-to-kill, income vs. sinks), code (coupling, saveable state, softlocks), visuals and audio.
4. **System ecosystem check.** Conflicting systems, orphans nothing consumes, missing feedback loops, and what cascades if a root value changes.
5. **Verdicts.** Build, fix, cut, defer, or deliberately skip, with reasons.
6. **Report.** `docs/design/AUDIT.md`: top 5 changes, status table, findings with evidence and S/M/L effort, inconsistencies, cut list, dependency-ordered plan.

It doesn't touch game code unless you tell it to.

## Install

**Per project:** copy `.claude/skills/omniarch/` into the same path in your game repo.

**Everywhere:** copy it to `~/.claude/skills/omniarch/`.

Or unzip `dist/omniarch.skill` into either location.

## Use

```
Use the omniarch skill. Build the game profile, then audit everything. Be harsh.
Pillars: <yours, if you have them>.
```

Big repo? Go one domain at a time:

```
Use omniarch. Audit only combat and game feel, append to AUDIT.md.
```

## Token budget

The knowledge base is split so the agent only loads what your game needs.

| Piece | ~Tokens | Loaded |
|---|---|---|
| `SKILL.md` | 1.5k | Always |
| `00-index.md` | 1.8k | Every audit |
| `red-flags.md` | 4.8k | First pass |
| 13 domain files | 1k to 6k each | Only domains your game has |

A typical full audit reads 15k to 25k tokens of reference.

## The Atlas

Live at **https://sirmobyi.github.io/omniarch/**, or open `docs/index.html` locally. Two linked modes:

- **Knowledge Map**: radial, tree and force graph layouts, minimap, dependency view ranking foundational systems, development roadmap with gates and iteration loops, psychology → mechanics map, case studies, source library.
- **Lanternfall Lab**: a complete example RPG (a lantern that burns memories in a world going dark) with interactive skill trees, an XP curve tuner, a damage calculator, a loot pity simulator, and a change simulator that traces cascades through the system graph.

Every concept links to where it's implemented in Lanternfall, and every Lanternfall system links back to its theory.

## Honesty notes

- Conference talk titles were verified; books and papers are cited from established literature. Check a source before quoting it.
- Lanternfall's numbers are illustrative tuning targets, not industry benchmarks.

## License

MIT. See [LICENSE](LICENSE). Cited books, papers and talks remain the property of their authors; Omniarch summarises and references them.
