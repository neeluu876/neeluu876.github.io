# Neel Mehta: Portfolio in the Nets

My personal portfolio, built as a cricket net session. You meet an illustrated me at the crease, then choose: **pad up and bat** (hit fours and sixes into boundary hoardings to unlock each project), or **skip to the scorecard** and read everything as cards.

**Live site:** https://neeluu876.github.io

---

## What's on the page

| Section | What it does |
|---|---|
| **Intro** | Illustrated avatar whose eyes follow the cursor. He raises his bat on hover and swings at a ball on click. Includes a short bio, a "Now / Building / Leading" strip and off-the-field interests (sports, travel, food). |
| **The nets (game, optional)** | Top-down cricket ground with 11 hoardings, one per project or role. Aim with the mouse or arrow keys, then time the swing with a click, tap or Space. Middle it for a six or a four and the hoarding's project card opens. A wicket shows **WICKET :(** with flying bails, and a boundary gets a cheering crowd. Runs, wickets, balls and the number unlocked are shown on a scoreboard. |
| **The scorecard** | Every role and project as cards, filterable by Experience, Projects, or Skills & leadership. Each card has a **Code on GitHub** button and a **dashboard** slot. |
| **The pavilion** | LinkedIn, GitHub, email (with a copy button) and resume PDF. |

**Extras:** sound effects made in the browser with the Web Audio API (bat crack, crowd cheer, wicket groan, hover ticks), a sound on/off toggle, vibration on Android phones, hover animations, light and dark mode, and progress saved in the browser. It also respects reduced-motion settings and works with the keyboard.

---

## Files

```
index.html              the whole site (HTML, CSS, JS in one file, no build step)
Neel_Mehta_Resume.pdf   linked from the Resume button; keep this exact name
README.md               this file
```

Fonts load from Google Fonts. Everything else, including the illustrations, sounds and game, is drawn in code inside `index.html`.

## Run it locally

Double-click `index.html`. No install or server is needed.

## Deploy (GitHub Pages)

1. Put `index.html` and `Neel_Mehta_Resume.pdf` at the root of the public repo `neeluu876.github.io`.
2. Go to **Settings → Pages → Deploy from a branch → `main` / root**.
3. The site goes live at `https://neeluu876.github.io` within a minute or two. Later updates go live when you commit.

## Editing

All content is in the `P` array near the top of the `<script>` in `index.html`. Each entry is one hoarding and one card:

```js
{ s:'SQL Agent',          // short label on the hoarding
  g:'proj',               // 'job' | 'proj' | 'me' (filter tab)
  k:'cut through point',  // the shot name shown when it's hit
  c:'#127a8a',            // card / hoarding colour
  t:'Cricket SQL Agent',  // title
  m:'Project · in progress',
  x:['Python','LLMs'],    // tech chips
  d:'',                   // dashboard URL: paste it here and the button switches on
  gh:GH+'cricket-sql-agent',
  p:['bullet one','bullet two'] }
```

- **Add a project:** add an entry and the ground adds another hoarding automatically.
- **Add a dashboard:** set `d:'https://…'` and "Dashboard coming soon" becomes "Open dashboard ▸".
- **Colours:** change the CSS variables in `:root` (`--deep`, `--red`, `--wil`, …).
- **Update the resume:** replace the PDF and keep the same file name.

## Stack

Plain HTML, CSS and JavaScript, using Canvas 2D for the game, inline SVG for the avatar and the Web Audio API for sound. There are no frameworks and no dependencies.

---

## Build tracker

### Cricket Portfolio Site: status **live-ready (v5)**

| Version | Date | What changed |
|---|---|---|
| v1 | 2026-12-09 | Canvas cricket game: 8 hoardings = 8 resume entries; a 4 or 6 opens a project card; full scorecard fallback |
| v2 | 2026-12-09 | Intro hero with an illustrated avatar (eyes follow the cursor, swings on click); the game became opt-in (start screen, pause, skip link); filterable work cards |
| v3 | 2026-12-09 | Restyled from pastel pink to cricket-ground greens, willow and a red-ball accent; Barlow Condensed headings; nets / scorecard / pavilion section names |
| v4 | 2026-12-09 | Travel and food interests; Now strip; WICKET :( with flying bails and a runs/wickets scoreboard; cheering crowd; Web Audio sound plus vibration; hover motion; 3 projects added from GitHub (Cricket SQL Agent, A/B Testing, NSF Neural Forecasting) for 11 hoardings; GitHub buttons; dashboard slots |
| v4.1 | 2026-12-09 | Fixed the focus box around the avatar and the bat swinging over the hero text; moved the speech bubble |
| v5 | 2026-12-10 | Pavilion footer with LinkedIn, GitHub, email and resume cards; Resume and Contact links in the nav |

### Open items

- [ ] Deploy to GitHub Pages (`neeluu876.github.io`)
- [ ] Add the site to LinkedIn: Featured section and Contact info → Website
- [ ] Paste dashboard URLs into `d:''` as each dashboard ships
- [ ] Make the travel and food lines more personal (favourite trip, go-to food)
- [ ] Align the Business Status Agent wording between the resume and the repo README (prototype, simulated signals)
- [ ] Decide whether the public resume PDF should include a phone number

### Next 15-minute step

Upload `index.html` and `Neel_Mehta_Resume.pdf` to `neeluu876.github.io`, turn on Pages, then open the live site and click every footer card.
