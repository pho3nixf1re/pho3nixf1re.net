# pho3nixf1re.net — Agent & Developer Guide

## What this project is

A **Zola** static site: the personal home page of Matthew Turney at
[pho3nixf1re.net](https://pho3nixf1re.net). It is a single page with a name and two rows of profile
links, plus a 404 page.

## Tech stack

| Layer                 | Tool                             | Notes                                                |
| --------------------- | -------------------------------- | ---------------------------------------------------- |
| Static site generator | [Zola](https://www.getzola.org/) | Config in `zola.toml`; version pinned in `mise.toml` |
| Templating            | Tera **2**                       | Templates in `templates/`                            |
| CSS                   | Tailwind CSS **v4**              | Entry point: `src/input.css`                         |
| Node                  | 26                               | Pinned in `mise.toml`                                |
| Formatting            | `oxfmt`                          | Config in `.oxfmtrc.json`; not Prettier              |
| CSS linting           | `stylelint`                      | Config in `.stylelintrc.json`                        |
| Markdown linting      | `markdownlint-cli2`              | Config in `.markdownlint-cli2.jsonc`                 |
| Versioning            | Changesets                       | Do not edit the version in `package.json` by hand    |

## Build process

CSS **must** be compiled before Zola runs. `compile_sass = false` in `zola.toml` is intentional.

```sh
mise install       # install Node and Zola
npm ci             # install dependencies
npm run build      # Tailwind → static/style.css, then Zola → public/
```

`static/style.css` and `public/` are gitignored build artifacts. Never commit them.

## Development

```sh
npm start      # watch Tailwind and serve with live reload at http://127.0.0.1:1111
npm test       # check formatting, lint CSS and Markdown, then build the site
```

Run `npm test` before committing. CI runs the same command. The build is part of it because Zola
reports template and content errors only when it builds.

## Structure

```text
content/_index.md     — home page front matter, including the profile links
templates/base.html   — shared layout; logs the package version to the console
templates/index.html  — home page
templates/404.html    — not found page
templates/icons/      — SVG icons, inlined into the page by name
src/input.css         — Tailwind entry point, theme tokens and @font-face
static/               — files copied to the site root, including CNAME and fonts
```

To add a link, add an entry to `content/_index.md` and, if needed, an SVG to `templates/icons/`.
Icons use `width="1em"`, `height="1em"` and `fill="currentColor"` so that they follow the text size
and colour.

There is no `page.html` template. Add one before adding other content pages.

## Tailwind v4

- Configuration is in `src/input.css`, using `@theme` and `@source`. Do not add a
  `tailwind.config.js`.
- Use `@import "tailwindcss"`, not `@tailwind base/components/utilities`.
- The link colour is the `crimson` theme token. The font is a self-hosted Fira Code.

## Tera 2

Zola 0.23 moved to Tera 2, which differs from Tera 1. Undefined variables are errors, and macros and
shortcodes were removed. `oxfmt` ignores `templates/` because it does not understand Tera syntax.

## Versioning and releases

1. Add a changeset with `npm run changeset`.
2. Merge to `main`. The release workflow opens a version pull request.
3. Merge that pull request. The workflow tags the release and deploys it.

The release workflow opens the version pull request with `GITHUB_TOKEN`, so the required `test`
check does not start by itself. Select **Approve workflows to run** on the pull request, or close
and reopen it, to start the check.

Do not create version tags by hand.

## Deployment

`deploy.yml` publishes to GitHub Pages. After tagging, `release.yml` starts it with
`gh workflow run` on the new tag, because tags pushed with `GITHUB_TOKEN` do not trigger other
workflows. Deploys must run on a `v*` tag: the `github-pages` environment only allows those refs.
`static/CNAME` holds the custom domain and must stay in place.
