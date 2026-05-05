A quick reference for onboarding and frontend development.

## What this project uses

- 11ty for static site generation
- WebC for layouts and components
- Alpine.js for client-side interactivity
- Tailwind CSS for styling

WebC (what 11ty recommends now) stands for "web components." See the docs at https://www.11ty.dev/docs/languages/webc/. Note that WebC has edge cases and the GitHub issues can be helpful when you hit them.

> [!WARNING]
> Do not use other templating languages in this repo besides WebC, Markdown, and HTML. Unexpected behavior can occur when 11ty reinterprets templates.

## Prerequisites

- Node 18, 20, or 22 (see `engines` in [package.json](package.json))
- npm

## Quick start

```bash
npm install
npm run dev
```

The 11ty dev server runs on http://localhost:8080.

## Directory structure

- `src/` is the site source
- `src/_includes/components/` WebC components used across pages
- `src/_includes/layouts/` WebC layouts used in front matter
- `src/_data/` global data files (navigation, tags, pages, site meta)
- `src/images/` static images (pass-through copied)
- `src/styles/` global CSS
- `src/lib/` third-party JS libraries (Parsons, syntax highlighting)
- `_site/` build output (do not edit manually)

## Data and content flow

- Global data lives in `src/_data/`.
- Page Markdown files (for example [src/about.md](src/about.md)) select a layout in front matter and can render WebC components.
- Layouts provide the page shell and render content via the `content` variable.

## WebC conventions

- Components in `src/_includes/components/` are auto-registered.
- Use `webc:for`, `webc:if`, and `webc:raw` for logic.
- Avoid other templating syntaxes in `.webc` files.

## Alpine.js notes

- Alpine is initialized in `src/main.js`.
- Always use full `x-` attributes (`x-on:click`, `x-bind:class`, etc.).
- Do not use shorthand `@` or `:` because they conflict with WebC.

## CSS and Tailwind

- Tailwind is configured in [tailwind.config.js](tailwind.config.js).
- Global CSS lives in `src/styles/`.

## Assets and path prefix

- Static assets in `src/images/`, `src/styles/`, and `src/lib/` are pass-through copied (see [.eleventy.js](.eleventy.js)).
- Use `/images/...` for image paths in templates and Markdown.
- The site uses `pathPrefix: "cwp-11ty"` in [.eleventy.js](.eleventy.js); keep this in mind for absolute paths.

## Netlify build settings

- Build command: `npm run build`
- Publish directory: `_site`
- Node version in [netlify.toml](netlify.toml) is 16.13.2

If you update the required Node version, align `package.json` and [netlify.toml](netlify.toml).

## Common gotchas

- Do not edit `_site/` directly.
- Avoid `@` and `:` shorthand in WebC + Alpine files.
- Keep layouts and components in `_includes` to allow reuse.

## Suggested tasks order (for new features)

1. Build or update HTML structure in layouts/components.
2. Decide data fields and update `src/_data/` accordingly.
3. Add WebC and Alpine.js logic.
4. Validate with `npm run validate`.