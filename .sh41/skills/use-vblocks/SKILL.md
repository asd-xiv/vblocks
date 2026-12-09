---
name: use-vblocks
description: |
  Writes, serves and builds a React app with @asd14/vblocks. Use when the User
  wants to create a React app or build a React page into one HTML file, or when
  the project's package.json has @asd14/vblocks.
metadata:
  version: "0.1.0"
---

VBlocks is a zero-config React bundler, like Create React App or Parcel. It
builds and serves an SPA (single-page application), as a folder or a single HTML
file. It has no SSR (server-side rendering) or SSG (static site generation), as
Next.js does.

## Features

<!-- sh41: copied from the features at the top of README.md. Update both
together -->

- An app needs only `src/index.tsx` and `src/index.html`
- VBlocks supports SWC, PostCSS, CSS Modules, MDX with GFM, React Refresh and
  `.env` files
- Several apps can share one `package.json` and `node_modules/`
- In development, the Agentation toolbar sends UI annotations to an agent

## TL;DR

- Scaffold an app, from the template `plain`, `xyflow` or `xyflow-tabs`:\
  `npx @asd14/vblocks init path/to/app --template plain`
- Add VBlocks to an existing project, with `react` and `react-dom` 18 or 19:\
  `npm install --save-dev @asd14/vblocks`
- Start the development server, at `http://localhost:8080` or the next free
  port. It opens the browser:\
  `npx vblocks serve`
- Start it on a port, without the browser. Webpack takes each option after
  `--`:\
  `npx vblocks serve -- --port 8099 --no-open`
- Start the server of one app, in a project folder that contains several:\
  `npx vblocks serve --prefix path/to/app`
- Build the production bundle into `dist/`:\
  `npx vblocks build`
- Build one standalone `dist/index.html`, every asset inlined:\
  `npx vblocks build --single-file`
- Typecheck. SWC strips the types without checking them:\
  `npx tsc`
- Import from the app's `src/` through `@self`, a path alias, not a package:\
  `import { Button } from "@self/components/button.tsx"`
- Read a variable of the `.env` in the app folder:\
  `process.env["NAME"]`
- Import a file as text:\
  `import text from "./note.txt?raw"`
- Import a Markdown or MDX file as a component:\
  `import Intro from "./intro.mdx"`
- Replace the element MDX renders for a tag, eg. each GFM pipe table:\
  `<Intro components={{ table: Table }} />`

## Index

If you are unsure about a topic, read the docs below that cover it, instead of
answering on a guess.

Paths are relative to the package root: the VBlocks repo, or
`node_modules/@asd14/vblocks/` in the project folder.

- `README.md`
- `docs/REFERENCE.md`

**`template/`**:

- `_common/README.md`
- `plain/README.md`
- `xyflow/README.md`
- `xyflow-tabs/README.md`

**`docs/decisions/`**:

- `01.resolve-dependency-vblocks-folder.md`
- `02.read-browserslist-config.md`
- `03.pass-code-meta-as-props.md`

**`types/`**:

- `client.d.ts`
