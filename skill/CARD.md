# Building LLM-Powered Applications with Claude

Reference for the Claude API / Anthropic SDK — model ids, pricing, params, streaming, tool use, MCP, agents, caching, token counting, model migration. Upgraded from a skill originally authored by @anthropics on GitHub.

Guides building LLM-powered applications with the real, current Claude/Anthropic SDK --
detecting the target project's language automatically (Python, TypeScript, Java, Go,
Ruby, C#, PHP, or raw HTTP/cURL), then working from authoritative per-language reference
docs rather than a model's possibly-stale training-data recollection of the API. It's
explicit about recent API drift (extended-thinking parameter changes, web-search/fetch
tool versioning, PHP naming conventions) and refuses to write OpenAI-compatible code into
a file that's clearly meant for a different provider.

Reach for this whenever a task involves adding, modifying, or debugging actual Claude API
calls in a real codebase -- tool use, streaming, batches, the Files API, or migrating
existing code to a newer Claude model.

Converted from Anthropic's own skills repository under an Apache-2.0 license, verified
against the Cup and Ring Registry -- its content is unmodified from the original author's
instructions beyond the mechanical .aiskill packaging conversion.

**Version:** 1.0.0
**Author:** Xamtastic
**License:** Apache-2.0
**Package ID:** `com.xamtastic.skills.claude-api`
**Package UUID:** `3de0b343-d64c-4f03-9865-b721b9d87ecc`
**Homepage:** https://openaiskillpackage.com/

---

## Capabilities

- `filesystem.read`
- `filesystem.write`

## Permissions

- **`filesystem.read`** — paths: `**/*`
- **`filesystem.write`** — paths: `**/*.py`, `**/*.ts`, `**/*.java`, `**/*.go`, `**/*.rb`, `**/*.cs`, `**/*.php`

---

*Generated deterministically by `build_card.py` from `manifest.yaml` — do not hand-edit.
Re-run `build_card.py` after any `manifest.yaml` change, before packaging.*
