# Wingora

Daily puzzles & cozy games, in English and Bangla. One static site: a homepage plus ten playable games, each with daily and practice modes.

Live now on GitHub Pages: https://msdcrabnebula04.github.io/Wingora/

The custom domain `wingora.tech` is not attached yet (see below).

## Games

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
  emoji/index.html          Emoji Math
  memory/index.html         Memory Match
  sudoku/index.html         Paper Sudoku
```

Each game is a single self-contained `index.html`. Homepage Play links are relative (`games/<slug>/`), so the site works both at the GitHub Pages project address above and at the root of a custom domain.

## How changes go live

This repository is the source of truth. GitHub Pages publishes the `main` branch, so:

1. Edit the file (in VS Code after cloning, or in the GitHub web editor for a small text change).
2. Commit and push to `main`. For a bigger change, work on a branch, test it, then merge.
3. The live site updates by itself in about 1–2 minutes. There is no separate upload or deploy step.

Every commit stays in the history, so a change that breaks something can be reverted to the previous version.

Before calling a change done, open the live address (not just a local copy) on a phone and a computer, and tap through every Play button.

## Attaching wingora.tech

At the domain registrar's DNS panel, remove any conflicting `@` or `www` records, then add:

| Type  | Host | Value                  |
|-------|------|------------------------|
| A     | @    | 185.199.108.153        |
| A     | @    | 185.199.109.153        |
| A     | @    | 185.199.110.153        |
| A     | @    | 185.199.111.153        |
| CNAME | www  | msdcrabnebula04.github.io |

Then in this repository: **Settings → Pages → Custom domain** → `wingora.tech` → Save, and turn on **Enforce HTTPS** once the certificate is ready. DNS can take a few minutes to a few hours.

That step creates a `CNAME` file in the repository root. **Never delete it** — it is what keeps `wingora.tech` attached to this site.

Do not use Vercel/Netlify DNS values for this domain; Wingora is hosted on GitHub Pages, and those records would point the domain away from the live site.
