# Upstream Credits

## Base Project: `mksglu/context-mode`

**Token Saver** (by Osaka Research) is a modified derivative work based on [`mksglu/context-mode`](https://github.com/mksglu/context-mode).

- **Repository:** https://github.com/mksglu/context-mode
- **License:** Elastic License 2.0 (ELv2) — Copyright 2026 Mert Koseoglu
- **Original Author:** Mert Koseoglu

See [LICENSE](../LICENSE) and [NOTICE.md](../NOTICE.md) for full license terms and modification notice.

## Output Token Compression: `juliusbrussee/caveman`

Token Saver's `/ctx-terse` skill and terse-output instructions are adapted from [`juliusbrussee/caveman`](https://github.com/juliusbrussee/caveman).

- **Repository:** https://github.com/juliusbrussee/caveman
- **License:** Apache License 2.0 — Copyright 2026 Julius Brussee
- **Author:** Julius Brussee

---

## Upstream Skill Credits

This codebase references a small set of operating-discipline skills
authored by Matt Pocock (MIT). They are the operational backbone of the
[`context-mode-ops`](https://github.com/mksglu/context-mode/tree/next/.claude/skills/context-mode-ops)
skill (`/diagnose`, `/tdd`, `/grill-me`, `/grill-with-docs`,
`/improve-codebase-architecture`).

These skills are **referenced, not vendored**. Maintainers install them
locally via the upstream `skills` CLI. Shipping them to every plugin
install would pay description tokens for tools end users never invoke,
so they stay out of this repo.

## Source

- **Repository:** https://github.com/mattpocock/skills
- **License:** MIT (Copyright (c) 2026 Matt Pocock)
- **Author:** Matt Pocock

## Referenced (not vendored)

Install the upstream skills into your local Claude Code:

```bash
npx skills add mattpocock/skills \
  -s tdd grill-me grill-with-docs diagnose improve-codebase-architecture \
  -a claude-code -y
```

| Skill | Path in the upstream repo (mattpocock/skills, not in this tree) |
|-------|---------------|
| `/diagnose` | `skills/engineering/diagnose/` |
| `/tdd` | `skills/engineering/tdd/` |
| `/grill-me` | `skills/productivity/grill-me/` |
| `/grill-with-docs` | `skills/engineering/grill-with-docs/` |
| `/improve-codebase-architecture` | `skills/engineering/improve-codebase-architecture/` |

## Why reference instead of vendor?

The owner operating directive at the top of
[`context-mode-ops/SKILL.md`](https://github.com/mksglu/context-mode/tree/next/.claude/skills/context-mode-ops/SKILL.md)
treats these skills as mandatory tools, not advisory references.
Maintainers running `/context-mode-ops` install the upstream skills
once via the command above; end users do not need them. This keeps
the plugin install lean while preserving the discipline.

## License preservation

The MIT license terms travel with the source. Full license text lives
at the upstream repository
(https://github.com/mattpocock/skills). No portion is relicensed.
Skills remain MIT under Matt Pocock's copyright.
