Prompts are organized into bucket folders under `prompts/`:

- `examples/` — templates and how-to prompts for contributing
- `netsuite/` — ERP ask-Ava prompts (A/R, inventory, reports, saved searches)
- `mcp/` — AI Connector, MCP Standard Tools, Companion SuiteApp
- `suitescript/` — SuiteScript / SDF prompts
- `in-progress/` — public drafts; not listed as shipped until moved

Every prompt lives at `prompts/<bucket>/<prompt-name>/PROMPT.md` with YAML frontmatter:

```yaml
---
name: Human-readable title
description: One or two sentences. What the user is asking Ava to do.
category: netsuite
roles: []
industries: []
---
```

`name` is the title shown in the library. The folder name is kebab-case of that title (or a short id). `category` should match the bucket.

The prompt **body** (below the frontmatter) is the text Ava receives. Use `{{placeholder}}` for fill-ins (same convention as Companion).

Promoted buckets (`examples`, `netsuite`, `mcp`, `suitescript`) must have:

1. A `README.md` in the bucket listing every prompt (name linked to `PROMPT.md`)
2. An entry in the top-level `README.md` Reference section

`in-progress/` prompts must **not** appear in the top-level README.

Do not vendor Oracle Companion SuiteApp prompts here. That library stays in NetSuite.
