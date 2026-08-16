# Contributing

Thank you. This pack is how the OpenSuiteMCP community shares prompts that Ava can load alongside the Companion SuiteApp library.

## What belongs here

- Reusable prompts a NetSuite user would type (or fill in) in chat
- One prompt per folder
- Public knowledge (no customer data, no internal IDs, no credentials)

Do **not** copy Oracle Companion prompts into this repo. Point at them; don’t vendor them.

## Add a prompt

1. Pick a bucket under `prompts/` (`netsuite`, `mcp`, `suitescript`, or `examples`). Use `in-progress/` if it is still a draft.
2. Create `prompts/<bucket>/<prompt-name>/` where `<prompt-name>` is kebab-case.
3. Add `PROMPT.md` with frontmatter. Copy `prompts/examples/contribute-a-prompt/PROMPT.md`.
4. Put the prompt text **below** the frontmatter. Use `{{subsidiary}}`-style placeholders for fill-ins.
5. Link it from `prompts/<bucket>/README.md` and, if promoted, from the root `README.md`.
6. Open a pull request.

## Review bar

- Frontmatter `name` is unique across the repo
- `description` says what the prompt does
- Body is the prompt itself, not commentary
- Placeholders are named clearly (`{{as_of_date}}`, not `{{x}}`)
- No secrets, no account-specific numbers, no copyrighted Oracle docs pasted wholesale
