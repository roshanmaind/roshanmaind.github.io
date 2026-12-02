# roshanmaind.github.io

Personal site for Roshan Maind: experience, selected work, and contact.

Built with [Astro](https://astro.build/) and deployed to GitHub Pages from `main`.

## Local development

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
npm run preview
```

## Content

- `src/pages/index.astro` — landing page
- `src/pages/experience.astro` — public-safe experience summary
- `src/pages/work/*.md` — case studies
- `src/pages/about.astro`, `src/pages/contact.astro`

The site deliberately does not publish a phone number or a PDF resume. Detailed resumes and confidential case studies are shared privately on request.

## Deployment

Pushes to `main` build the site and deploy it through GitHub Actions. Pages must be configured with **Build and deployment → Source: GitHub Actions**.
