# pho3nixf1re.net

The code that generates the personal website of Matthew Turney, hosted at
[pho3nixf1re.net](https://pho3nixf1re.net).

Built with [Zola](https://www.getzola.org/) and [Tailwind CSS v4](https://tailwindcss.com/).

## Prerequisites

Node.js and Zola, at the versions pinned in `mise.toml`. With [mise](https://mise.jdx.dev/):

```sh
mise install
```

## Develop

```sh
npm ci                      # install dependencies
npm run build:css:watch &   # watch Tailwind in the background
zola serve                  # serve with live reload at http://127.0.0.1:1111
```

## Build

```sh
npm run build
```

This compiles the minified CSS to `static/style.css`, then builds the site into `public/`.

## Linting and formatting

```sh
npm run lint         # run every check below
npm run format       # check formatting (oxfmt)
npm run format:fix   # fix formatting
npm run lint:css     # lint CSS (stylelint)
npm run lint:md      # lint Markdown (markdownlint)
```

## CI and deployment

- **CI** (`ci.yml`) lints and builds every pull request to `main`.
- **Release** (`release.yml`) runs on every push to `main`. It uses
  [Changesets](https://github.com/changesets/changesets) to open a version pull request, or to tag
  the release once that pull request is merged.
- **Deploy** (`deploy.yml`) publishes `public/` to GitHub Pages. The release workflow starts it on
  the new tag. To redeploy by hand, run it with a version tag selected as the ref.
