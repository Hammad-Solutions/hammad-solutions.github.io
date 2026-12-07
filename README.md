# Muhammad Hammad — Web Developer Portfolio

The source for [Muhammad Hammad’s GitHub Pages portfolio](https://hammad-solutions.github.io/). The site presents my software projects, technical skills and contact links.

## Run locally

The deployment workflow uses Node.js 20. From the repository root:

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite. Build the static site with `npm run build`. Vite writes the build to `dist/`.

## Deployment

[GitHub Actions](.github/workflows/deploy.yml) builds the site and deploys it to GitHub Pages. The [separate Next.js portfolio repository](https://github.com/Hammad-Solutions/Portfolio) contains the terminal-style portfolio with its project assistant.
