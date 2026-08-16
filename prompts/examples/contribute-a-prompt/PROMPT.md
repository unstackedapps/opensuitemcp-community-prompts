---
name: Contribute a prompt
description: Add a community prompt to the OpenSuiteMCP pack. Use when writing, structuring, or submitting a PROMPT.md.
category: examples
roles: []
industries: []
---

This pack is `unstackedapps/opensuitemcp-community-prompts`. One prompt = one folder = one `PROMPT.md`.

Folder:

```text
prompts/<bucket>/<prompt-name>/PROMPT.md
```

`<prompt-name>` is kebab-case. Frontmatter `category` should match the bucket (`netsuite`, `mcp`, `suitescript`, `examples`). Drafts go in `in-progress/` and stay off the root README.

Frontmatter:

```yaml
---
name: Human-readable title
description: What the user is asking Ava to do. One or two sentences.
category: netsuite
roles: []
industries: []
---
```

The markdown **below** this frontmatter is the prompt Ava receives. Use `{{placeholder}}` for fill-ins (same idea as Companion). Name placeholders in snake_case: `{{as_of_date}}`, `{{subsidiary}}`, `{{customer}}`.

Do not paste Oracle Companion prompts wholesale. Link out. Do not include customer data.

After the file exists: list it in `prompts/<bucket>/README.md`, and if it is promoted, in the root README Reference section. Then open a pull request.
