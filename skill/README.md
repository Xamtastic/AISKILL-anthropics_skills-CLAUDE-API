# AISKILL-anthropics_skills-CLAUDE-API

**Building LLM-Powered Applications with Claude** — Reference for the Claude API / Anthropic SDK — model ids, pricing, params, streaming, tool use, MCP, agents, caching, token counting, model migration. Upgraded from a skill originally authored by @anthropics on GitHub.

TODO: author a synopsis by hand before packaging -- never auto-extracted from source content. Recommended structure: what it does, when to reach for it, and why to trust this package (see the .aiskill spec's synopsis field). When converting a batch or cherry-picked list, every skill gets this same placeholder -- write each one's real synopsis afterward, same as capabilities/permissions.

| | |
|---|---|
| Version | `1.0.0` |
| License | `Apache-2.0` |
| Author | Xamtastic |
| Homepage | https://openaiskillpackage.com/ |
| Spec | [Open AI Skill Package Specification](https://openaiskillpackage.com/) |

---

## What This Skill Does

Reference for the Claude API / Anthropic SDK — model ids, pricing, params, streaming, tool use, MCP, agents, caching, token counting, model migration. Upgraded from a skill originally authored by @anthropics on GitHub. Upgraded from a skill originally authored by [@anthropics](https://github.com/anthropics) on GitHub — see **Origin** below for the full provenance trail.

---

## Prerequisites

Before using this skill, ensure the following are available in the AI agent's environment:

- Python 3.8 or later
- [Add any pip packages, e.g. `pip install pyyaml weasyprint`]
- [Add any system tools, e.g. `git`, `gh` CLI]

---

## Quick Start

1. Download `CLAUDE-API-1.0.0.aiskill` from the [Releases](https://github.com/Xamtastic/AISKILL-anthropics_skills-CLAUDE-API/releases) page
2. Give your AI agent the following prompt:

```
Using the Skill Package at /path/to/CLAUDE-API-1.0.0.aiskill,
[describe what you want the skill to do]
```

---

## Skill Archive Contents

```
CLAUDE-API-1.0.0.aiskill  (ZIP archive)
├── manifest.yaml          # identity & metadata
├── SYSTEM.md               # verification protocol (invariant)
├── SKILL.md               # AI entry point — execution instructions
├── README.md              # this file — byte-identical to the repo-root copy
├── CHANGELOG.md           # version history
├── LICENSE.txt            # original author's license, preserved
├── checksums.yaml         # SHA-256 integrity hashes
└── assets/
    ├── templates/csharp/
    ├── templates/curl/
    ├── templates/go/
    ├── templates/java/
    ├── templates/php/
    ├── templates/python/
    ├── templates/ruby/
    ├── templates/shared/
    ├── templates/typescript/

```

---

## Origin

This package is a **converted** skill — not originally authored for the `.aiskill` format. Converted per the `.aiskill` v2.3.0 spec's [provenance rules](https://openaiskillpackage.com/#provenance):

- **Original repository:** [anthropics/skills](https://github.com/anthropics/skills)
- **Original skill path:** `skills/claude-api`
- **Converted:** 2026-07-11
- **Original license:** Apache-2.0 (preserved unchanged, not re-licensed)

The `.aiskill`-specific files (`manifest.yaml`, `SYSTEM.md`, this README's packaging sections, `checksums.yaml`) were added during conversion. The skill's actual instructions (`SKILL.md`) and reference material are the original author's content, unmodified beyond format conversion (YAML frontmatter → `manifest.yaml`, directory renames per `manifest.yaml`'s `source_*` fields, and `assets/`-prefixed path references).

---

## Development Workflow

To modify and repackage this skill:

```bash
# 1. Clone the source
git clone https://github.com/Xamtastic/AISKILL-anthropics_skills-CLAUDE-API.git
cd AISKILL-anthropics_skills-CLAUDE-API

# 2. Edit skill files in skill/
#    - skill/SKILL.md       — execution instructions
#    - skill/assets/        — scripts, references, templates

# 3. Run tests, if any (must pass before packaging)
python3 -m pytest skill/assets/tests/ -v

# 4. Package
python3 skill/assets/scripts/pack.py \
  --skill-dir skill/ \
  --dist-dir dist/

# 5. Bump version in skill/manifest.yaml, update skill/CHANGELOG.md

# 6. Commit, tag, and release
git add -A
git commit -m "feat: CLAUDE-API v[NEW-VERSION]"
git push origin main
git tag v[NEW-VERSION]
git push origin v[NEW-VERSION]
gh release create v[NEW-VERSION] dist/CLAUDE-API-[NEW-VERSION].aiskill \
  --title "v[NEW-VERSION]" --notes "..."
```

---

## Version History

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

---

## License

Apache-2.0 — original license from [anthropics/skills](https://github.com/anthropics/skills), preserved unchanged. See [LICENSE](LICENSE).

---

## Contact

**Xamtastic**
For questions or issues with this conversion, open an issue on [GitHub](https://github.com/Xamtastic/AISKILL-anthropics_skills-CLAUDE-API). For questions about the original skill content, see the [original repository](https://github.com/anthropics/skills).
