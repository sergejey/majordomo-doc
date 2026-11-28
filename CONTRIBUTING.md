# How to contribute

Thank you for helping improve the MajorDoMo documentation. Contributions are accepted through GitHub pull requests.

## What to change

- Fix a factual error or add missing information to the relevant page under `content/ru/docs/`.
- When adding or changing a page, update the corresponding files in `content/en/` and `content/uk/` so all three languages stay in sync.
- Keep frontmatter keys, Hugo shortcodes, links, URLs, field names and code identifiers unchanged in translations. Translate prose and the `title` value only.
- Use screenshots sparingly and store them next to the page they illustrate.

## Workflow

1. Fork [sergejey/majordomo-doc](https://github.com/sergejey/majordomo-doc) and create a topic branch from `main`.
2. Make a minimal, focused change. One pull request should address one topic.
3. If you changed page structure, check that navigation still works with `npm run serve`.
4. Describe the problem and the change in the pull request. Mention the related issue if there is one.
5. All submissions are reviewed before merging, including submissions from maintainers.

## Reporting documentation problems

Open an issue and include:

- the page URL or repository path;
- the passage that is wrong or missing;
- the actual behaviour in the platform code, with a file reference where possible.

Please separate documentation issues from platform bugs: documentation problems belong in this repository, while implementation problems belong in [sergejey/majordomo](https://github.com/sergejey/majordomo/issues).

## Style

- Write in short paragraphs and use lists for steps.
- Keep commands in fenced code blocks.
- Do not introduce CDN-hosted assets or new runtime dependencies.
- Respect the existing language of each content directory.
