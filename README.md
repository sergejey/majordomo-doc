# MajorDoMo Documentation

This repository contains the official documentation site for [MajorDoMo](https://github.com/sergejey/majordomo), an open-source home automation platform.

The published site is available at <https://sergejey.github.io/majordomo-doc/>.

## Languages

The site is built with Hugo and Docsy. Three content languages are supported:

| Language | Directory | Default | Notes |
|---|---|---|---|
| Russian | `content/ru` | yes | Default content language and source language for translations |
| English | `content/en` | no | Complete translation of the Russian content |
| Ukrainian | `content/uk` | no | Complete translation of the Russian content |

Language configuration lives in `hugo.toml`. When adding a page, create it in every language directory with the same relative path.

## Repository structure

| Path | Purpose |
|---|---|
| `content/ru/`, `content/en/`, `content/uk/` | Documentation pages in Markdown, grouped by section |
| `content/ru/docs/Installation` | Installation and first launch |
| `content/ru/docs/Configuration` | System settings and UI configuration |
| `content/ru/docs/Integration` | API, events, functions, modules, widgets, Python, market |
| `content/ru/docs/Maintenance` | Backup, updates and history maintenance |
| `layouts/` | Hugo layout overrides |
| `assets/scss/` | Project-specific styles |
| `hugo.toml` | Site and language configuration |
| `.github/workflows/hugo.yaml` | GitHub Pages deployment |
| `netlify.toml` | Netlify build configuration |
| `Dockerfile`, `docker-compose.yaml` | Container-based local development |

The obsolete `config.yaml` from the Docsy template has been removed; the site is configured entirely through `hugo.toml`.

## Documentation sections

- **Installation** — installing on Linux/Raspberry Pi and Windows, first-start wizard, CONNECT, voice assistants, Docker.
- **Configuration** — general settings, access control, devices, modes, objects, scripts, timers, terminals, scenes, menus, plans, dashboards and home pages.
- **Integration** — HTTP API, system events, built-in functions, module structure, object templates, Python helpers, source code layout, widgets and the add-on market.
- **Maintenance** — automatic backups, core and add-on updates, table checks and history cleanup.

## Local development

Requirements:

- Hugo Extended 0.110 or newer (0.124.1 is pinned in `package.json`);
- Node.js and npm;
- Dart Sass (required by the Docsy theme).

Install dependencies and start the development server:

```bash
npm install
npm run serve
```

The site is served at <http://localhost:1313/>. The development command builds with `-DFE` so draft and future pages are visible.

Production build:

```bash
npm run build:production
```

The generated site is written to `public/`, which is ignored by Git.

### Docker

A container with Hugo is provided:

```bash
docker compose up
```

This mounts the repository into `/src` and starts the Hugo server on port 1313.

## Deployment

Pushes to `main` trigger `.github/workflows/hugo.yaml`, which builds the site and publishes it to GitHub Pages. The workflow uses Hugo 0.124.1 and installs PostCSS dependencies before building.

`netlify.toml` contains an equivalent configuration for Netlify deployments.

## Contributing

1. Fork the repository and create a topic branch from `main`.
2. Edit the appropriate language directory. Prefer Russian as the source language, then update `content/en` and `content/uk` to keep all versions in sync.
3. Preserve frontmatter keys, Hugo shortcodes, links, URLs, field names and code identifiers when translating. Translate prose and the `title` value only.
4. Keep one topic per pull request and describe both the problem and the change.
5. Open a pull request against `sergejey/majordomo-doc:main`.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the review process.

## Documentation conventions

- Pages are Markdown files with YAML frontmatter. The `title` and `weight` fields control navigation order.
- Cross-references use Hugo shortcodes such as `{{<ref "/docs/Configuration/config-access">}}`.
- Code identifiers, setting names, file names and URL paths are kept verbatim, even in translated pages.
- Screenshots and images live next to the page they illustrate.
- Do not add CDN dependencies: the Docsy theme and its assets are resolved through Hugo modules.

## Relation to the platform code

The documentation describes the `alpha` branch of `sergejey/majordomo`. Sample configuration files shipped with the platform (`config.php.sample`, `nginx.conf.sample`, `majordomo.service.sample`) are the source of truth for installation instructions. When behaviour changes in the platform, update the corresponding page in all three languages.

## License

The repository is distributed under the terms in [LICENSE](LICENSE) (Apache License 2.0), inherited from the Docsy starter.
