# DEAD DROP

A cyberpunk text RPG. You're a courier in Sable City with one sealed case, one address at the top of the Halcyon Spire, and one rule: **don't open the case.**

- 3 backgrounds (Corporate Courier, Street Runner, Burned Netrunner), each with different Grit / Wire / Talk stats
- A crew of 3, picked from 6 specialists each run (muscle, hacker, medic, gambler, driver, ex-corporate fixer). Each one gives a bonus, a once-per-fight move, and unique ways through certain scenes.
- 3 routes to the Spire (Maglev, Sprawl Markets, maintenance tunnels)
- 2d6 skill checks with visible odds, turn-based combat, items, Heat, and a 06:00 deadline
- 10 endings, tracked across playthroughs
- Autosaves in your browser. Keys 1–9 pick choices; space skips the text animation.

## Put it on GitHub Pages

1. Create a new public repository on GitHub (for example, `dead-drop`).
2. Upload `index.html` and this `README.md` to the repository's root (**Add file → Upload files**, then commit).
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. After a minute or two the game is live at `https://<your-username>.github.io/dead-drop/`.

The whole game is one file with no build step and no dependencies. It loads the IBM Plex Mono font from jsDelivr and falls back to your system's monospace font if that fails.

## Editing the story

All the content is in the `SCENES` object inside `index.html`. Each scene has a `text` function and a `choices` function. A choice can move to another scene (`go`), cost time (`time`), change state (`fx`), require something (`if`, which shows the choice greyed out, or `when`, which hides it), or roll a skill check (`check: { stat, dc, ok, no }`). Crew members are defined in the `CREW` object. Use `inCrew(s, "juno")` in a choice's `when` to give a crew member their own option in any scene. In scene text, lines starting with `>` render as terminal output and lines starting with `~` render as WREN's voice.
