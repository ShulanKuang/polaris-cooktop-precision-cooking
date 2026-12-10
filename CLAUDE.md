# Polaris Cooktop Precision Cooking Prototype

Plain HTML/CSS/JS prototype (`index.html`, `app.js`, `styles.css`) for iPad user testing.
See `README.md` and `docs/master_reference.md` for screen/flow details; `GEMINI.md` holds the
Antigravity agent's notes for the same project.

`HANDOFF.md` is the guide for coworkers running tests or making changes while Shulan is away.
If you are working on a coworker's machine (not Shulan's Mac), the local/iPad server is optional:
the live link is what the iPad uses, and `scripts/publish.sh` still publishes it.

## Every change must reach all three links

The user expects each requested change to show up on all of these right away (or after a refresh):

| Link | Served from |
|---|---|
| Local: `http://localhost:8080/?task=3#task3` | `python3 scripts/serve.py` (no-cache server, port 8080) running in **this folder** |
| iPad: `http://<Wi-Fi IP>:8080/?task=3#task3` | same local server over Wi-Fi (IP: `ipconfig getifaddr en0`) |
| Live: https://shulankuang.github.io/polaris-cooktop-precision-cooking/ | GitHub Pages, built from `main` `/` |

After making and verifying a change, always finish with:

```bash
scripts/publish.sh "fix: <what changed>"
```

It bumps the `?v=` cache tags on `styles.css` and `app.js` in `index.html` (so iPad Safari and the
home-screen app fetch fresh files), makes sure the local server is up, commits and pushes to
`main`, then waits until GitHub Pages serves the new version. Report the result to the user.

Notes:
- Work in this folder (`~/Documents/PolarisPrototypeCooktopPrecisionCooking`): it is the one the
  local server and the localtunnel serve. Run `git pull --ff-only` first if Antigravity may have pushed.
- Commit straight to `main` (that is what Pages publishes); `gh` is at `~/bin/gh`.
- If a changed image/asset keeps the same filename, iPad may cache it: rename it or add `?v=` to its URL.
- Verify UI changes in a browser before publishing. Test helpers exposed on `window`:
  `setKnobAngle`, `showT3Screen`, `startGuidedCooking`, `setGuidedStep`, `startSteakGuided(step, burner)`,
  `startT3PancakesPreheat`, `setPcCard(on)`, `clearT3ModeSelections`, `t3BurnerTargetTemps`,
  `currentT3BurnerLevels`, `els`. Jump menu: `3C-steakGuided` opens the steak guide directly.
- The browser tool's ref-clicks can scroll `#viewTask3` (overflow hidden); reset `scrollTop = 0` if a
  screen looks shifted up. Real iPad taps don't do this.

## Architecture notes (Task 3)

- Knob indices: 1 Front Left, 2 Rear Left, 3 center ON/OFF (warming), 4 large burner (labelled
  "Front Right Burner"), 5 rear right. `setKnobAngle(i, -56)` = PRC, `0` = OFF, `55–270` = levels.
- Burners views: `start`, `burnerStatus` (one Temperature burner: Rear Left, `.is-status-fl`,
  `.is-status-main`), `foodBurnerStatus` (beef/steak), `pancakesPreheat` (pancakes). Food and pancakes
  views are static backgrounds with live overlays: cloned rollers for burners 3–5, steak/temperature
  tiles. `showT3ScreenInstant` redirects to whichever view keeps every running burner visible.
- Guided cooking is one screen driven by `T3_GUIDED_RECIPES` (`pancakes`, `steak`); steak sessions are
  per burner in `t3SteakSessions`. See README "Task 3 Flow Details" §5–7 and
  `docs/master_reference.md` (2026-12 update).
