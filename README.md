# Programming Blog

A React single-page site (Create React App) with a personal resume layout and a posts section, based on the MIT-licensed "Tim Baker" resume template (see `LICENSE`). Live at **https://programming-blog-rust.vercel.app**.

## What is in it

- `src/Home.js` is the single route (`/`): Header, About, Resume, Posts (`src/Components/Post`), Contact and Footer sections.
- Resume content is loaded from `public/resumeData.json`.
- `src/server.js` is a small Node server (`PORT`, default 3000); `vercel.json` rewrites every path to `/api`.
- Google Analytics (`react-ga`) is initialised in `src/Home.js`.

## Run locally

```bash
npm install
npm start      # react-scripts dev server
npm run build  # production build into build/
npm test       # react-scripts test (Jest)
```

`start` and `build` pass `--openssl-legacy-provider`, which is needed for webpack 4-era tooling on newer Node versions.

## Status

Old project (last change July 2024). Dependencies are not upgraded; `npm audit` will report issues.
