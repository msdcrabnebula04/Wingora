# Wingora — wingora.tech

Daily puzzles & cozy games by Aurora. One static site: homepage + embedded games.

## Structure

```
index.html                  Wingora homepage (game hub)
games/
  tessera/index.html        Tessera — geometric logic puzzle
  weave/index.html          Weave — word puzzle
  nexusclue/index.html      NexusClue — clue/theme puzzle
  sumbreak/index.html       Sumbreak — math & logic grid
  pathlink/index.html       PathLink — logic path puzzle
  purrfect/index.html       Purrfect Grid — cat logic puzzle
  soluna/index.html         Soluna — sun & moon logic puzzle
  emoji/index.html          Emoji Equation
  memory/                   Memory Match (index.html + game.js + styles.css)
  mochi/index.html          মুচি (Mochi) — Bangla virtual pet cat
```

Play links on the homepage point to `/games/<slug>/`, so everything works
from a single deploy. Each game page has a "← Wingora" back-to-home pill.

**Not embedded:** Paper Sudoku (`paper-sudoku-clean` repo) is a React + Vite
app that needs a build, so it is not copied here. Its homepage card shows
"Coming soon" with no link (fixed 2026-12-23 — it previously linked to the
not-yet-existing `sudoku.wingora.tech`). To add it later: deploy it separately
(Vercel, root directory `paper-sudoku/`, build `npm run build`), point the
`sudoku` subdomain at that project, then give the card a Play link.

Each game file is self-contained (2026-12-23): Tailwind utilities are
precompiled into a `<style>` block in the game file itself (no runtime
script to fetch — the Play runtime did not execute inside the Muse Space
player on Aurora's phone, leaving games unstyled), Tone.js is inlined into
Tessera, and Memory Match has its CSS/JS inlined. Only Google Fonts still
loads from the network, with system-font fallbacks.

Game files were copied from Aurora's GitHub repos (owner `msdcrabnebula04`);
originals on GitHub are unchanged. Copies here only got Wingora chrome:
back-to-home pill, title/meta/favicon, viewport zoom re-enabled, overflow-x
clip. Gameplay logic untouched.

## Deploy (one project)

1. Push this folder to a GitHub repo (e.g. `wingora-homepage`), or drag the
   folder onto Netlify Drop.
2. Vercel: **Add New → Project → Import** the repo. Framework preset: **Other**.
   No build command, output directory: root (`.`).
   Netlify: **Add new site → Import an existing project**, publish directory `.`.
3. In the project, **Settings → Domains → Add** `wingora.tech` and
   `www.wingora.tech`.
4. At the domain registrar's DNS panel, add the records Vercel/Netlify shows
   (typically: `A @ → 76.76.21.21` and `CNAME www → cname.vercel-dns.com` for
   Vercel; Netlify shows its own values — always copy what the dashboard says).
5. Wait for DNS + HTTPS certificate, then open https://wingora.tech and tap
   through every Play button.

## Subdomains later (optional)

Per-game subdomains (`tessera.wingora.tech`, …) are not needed since games
live under `/games/<slug>/`. If wanted later: deploy a game as its own
Vercel/Netlify project, add the subdomain in that project, and add the CNAME
record the dashboard shows at the registrar. Then update that card's link in
`index.html` (`url()` function).
