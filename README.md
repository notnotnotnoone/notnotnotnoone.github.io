<div align="center">

# flexrouter Showcase (`notnotnotnoone.github.io`)

**Interactive scroll-story landing page for [flexrouter](https://github.com/notnotnotnoone/flexrouter), hosted on GitHub Pages.**

[![Live Site](https://img.shields.io/badge/live_site-notnotnotnoone.github.io-0f172a?logo=githubpages&logoColor=white)](https://notnotnotnoone.github.io/)
![Next.js Static Export](https://img.shields.io/badge/Next.js-static_export-000000?logo=nextdotjs&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-animated-0055FF?logo=framer&logoColor=white)

[Visit Live Site](https://notnotnotnoone.github.io/) · [flexrouter Repo](https://github.com/notnotnotnoone/flexrouter) · [Development](#development) · [Deployment](#deployment)

<br />

<img src="public/tour/overview.png" width="100%" alt="flexrouter interactive dashboard tour preview" />

</div>

---

## About

This repository contains the source for **[notnotnotnoone.github.io](https://notnotnotnoone.github.io)** — a static Next.js site built with Tailwind CSS 4 and Framer Motion. It mirrors the real `flexrouter` dashboard aesthetic and walks visitors through an interactive scroll-story with live-feeling widgets powered by demo data.

---

## Development

```bash
npm install
npm run dev
```

### Verification & Checks

| Command | What It Runs |
|---|---|
| `npm test` | Unit and component tests (Vitest) |
| `npm run lint` | ESLint checks |
| `npm run build` | Copy-rule check + static export to `out/` |
| `npm run smoke` | Playwright browser walk-through *(requires `npm run dev` + `npx playwright install chromium`)* |

> [!NOTE]
> **Copy rule:** No em dashes or en dashes are allowed anywhere under `src/`. `npm run build` enforces this automatically.

---

## Deployment

Pushing to `master` automatically builds and deploys the static export to GitHub Pages via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

<details>
<summary><strong>Dashboard tour screenshots (<code>public/tour/*.png</code>)</strong></summary>

Screenshots in `public/tour/` are captured from the `flexrouter` 2.3.0 dashboard at `1600×1000` in dark mode against demo data (fake keys, no personal paths). Retake them only when the dashboard UI changes.

</details>
