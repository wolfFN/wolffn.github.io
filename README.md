# Theo's Documentation Site

Source of https://wolffn.github.io, built with [Docusaurus 3](https://docusaurus.io/).

### Installation

```
$ pnpm install
```

### Local Development

```
$ pnpm dev
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

### Build

```
$ pnpm build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

### Deployment

Pushing to `master` triggers the GitHub Actions workflow (`.github/workflows/gh-pages.yml`), which builds the site and publishes it to the `gh-pages` branch.

To deploy manually:

```
$ pnpm run deploy
```

(Use `pnpm run deploy`, not `pnpm deploy` — the latter is a built-in pnpm command.)
