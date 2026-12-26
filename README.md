# RayuCode Icons — 3,522 Icon Library

The official **RayuCode Icons** gallery: a single, self-contained static site for browsing, previewing, and exporting **3,522 flat app-tile icons across 18 collections**.

## What's inside

- `index.html` — the icon gallery page (fully self-contained, zero build step)
- `vercel.json` — static hosting configuration for Vercel

## Features

- **3,522 icons** across **18 collections** — Social, Travel, AI, Devices, Shop, Money, Emotion, Events, Zodiac, Flags, War, Car, Home, Agents, Code, Dev, Cloud and App
- **App collection (300 icons)** — includes developer and productivity brands such as **GitHub, Git, Jira, Trello, CADT** and **VS Code**, Docker, Figma, Slack, Notion, AWS, Vercel and many more
- **Events collection (350 icons)** — includes **50 Khmer Festivals**, **50 Christmas** and **50 Birthday** icons alongside calendars, tickets, music and celebrations
- **Zodiac & Khmer Year Animals (72 icons)** — all 12 zodiac signs and emblems, all **12 Khmer year animals with Khmer names**, plus astrology and sky glyphs
- **Flags collection (100 icons)** — 100 full-colour national flags with **Cambodia first**, grouped by ASEAN, Asia, Europe, Americas and Africa
- **War collection (100 icons)** — bases & honours, guns & ammo, melee gear, ordnance and vehicles
- **Clean developer-tool UI** — white hairline layout built for density: search, collection tabs, refine chips, style controls (tile fill, glyph, corner radius, transparent background, resolution, JPG matte), and a full inspector with copy-ready SVG code
- **Khmer refine-chip translations** — subcategory chips are translated in Khmer mode while filtering stays stable, with an instant **EN / ខ្មែរ** language toggle
- **SVG / PNG / JPG / ZIP export** — copy, download, or package icons right from the browser (ZIP is generated client-side)
- **Embedded assets** — Rayu Custom and Kantumruy Pro fonts plus the Fox logo are embedded in the page
- **Works offline** — no external requests; every font, logo, and icon is embedded in `index.html`

## Deploy on Vercel

This is a **zero-build static site** — `index.html` sits at the repository root and is served as-is.

### Dashboard (recommended)

1. Go to [vercel.com/new](https://vercel.com/new) → **Add New → Project**
2. **Import** this GitHub repository
3. Framework Preset: **Other**
4. Leave **Build Command** empty; **Output Directory** `.` (or the default root `./`)
5. Click **Deploy**

### CLI (optional)

```bash
npx vercel
```

Run from the repository root and follow the prompts.
