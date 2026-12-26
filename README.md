# RayuCode Icons — 3,100 Icon Library

The official **RayuCode Icons** gallery: a single, self-contained static site for browsing, previewing, and exporting 3,100 flat app-tile icons.

## What's inside

- `index.html` — the icon gallery page (fully self-contained, zero build step)
- `vercel.json` — static hosting configuration for Vercel

## Features

- **3,100 icons** across **15 collections**
- **App collection (300 icons)** — includes developer and productivity brands such as **GitHub, Git, Jira, Trello, CADT**, VS Code, Docker, Figma, Slack, Notion, AWS, Vercel and many more
- **SVG / PNG / JPG / ZIP export** — copy, download, or package icons right from the browser (ZIP is generated client-side)
- **Bilingual UI** — English / ខ្មែរ with an instant language toggle
- **Embedded assets** — Rayu Custom and Kantumruy Pro fonts plus the Fox logo are embedded in the page
- **Works offline** — no external requests; every font, logo, and icon is embedded in `index.html`

## Deploy on Vercel

This is a **zero-build static site** — `index.html` sits at the repository root and is served as-is.

### Dashboard (recommended)

1. Go to [vercel.com/new](https://vercel.com/new) → **Add New → Project**
2. **Import** this GitHub repository
3. Framework Preset: **Other**
4. Leave **Build Command** and **Output Directory** empty (Root Directory: `./`)
5. Click **Deploy**

### CLI (optional)

```bash
npx vercel
```

Run from the repository root and follow the prompts.
