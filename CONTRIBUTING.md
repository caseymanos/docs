# Contributing

Thanks for helping improve these docs.

## Local preview

```bash
npm i -g mint
mint dev
```

Open http://localhost:3000.

## Workflow

1. Create a branch: `git checkout -b docs/<short-description>`
2. Edit or add `.mdx` pages. New pages must be listed in `docs.json` to appear in the nav.
3. Preview locally with `mint dev` and check for broken links.
4. Commit with a clear message and open a pull request against `main`.

## Style

- Use sentence case for headings.
- Keep paragraphs short and task-oriented.
- Prefer fenced code blocks with an explicit language.
- Link to related pages rather than duplicating content.

## Before you submit

- [ ] `mint dev` runs without errors
- [ ] New pages are registered in `docs.json`
- [ ] Spell-checked and links verified
