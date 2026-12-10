# ACP Verifier Web

React Router framework-mode app for the "Are we ACP yet?" status site.

## Project Structure

```text
/
├── public/
├── src/
│   ├── components/
│   ├── data/
│   ├── routes/
│   ├── styles/
│   ├── root.tsx
│   └── routes.ts
├── package.json
├── react-router.config.ts
└── vite.config.ts
```

Static assets live in `public/`. Mock verifier results currently live in
`src/data/mock-results.json`.

## Commands

All commands are run from this directory:

| Command           | Action                               |
| :---------------- | :----------------------------------- |
| `bun install`     | Installs dependencies                |
| `bun run dev`     | Starts the React Router dev server   |
| `bun run build`   | Builds the production site to `dist/client` |
| `bun run preview` | Previews the production build        |

The build prerenders `/`, `/404`, and each published agent's detail page. Do
not use an SPA fallback: missing agents should return HTTP 404 with `404.html`.

For Railway Websites, use `/web` as the service root and select **Static site**.
Select `dist/client` as the Website output and leave the fallback file unset.
The Website serves those files without running nginx. Check the
home page, a known agent URL without a trailing slash, and a missing URL on
the Website domain before moving `areweacpyet.com`.
