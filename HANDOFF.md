# Handoff: Running and Updating the Prototype Without Shulan

This guide is for anyone running the Polaris Cooktop Precision Cooking user tests, or making small
changes to the prototype, while Shulan is away. You don't need Shulan's Mac for any of it.

---

## 1. The link to use

Run all tests from the **live link**. It's hosted on GitHub, so it works on any Wi-Fi with internet
and never changes:

| Use | Link |
|---|---|
| **iPad testing (Test Mode, no researcher toolbar)** | https://shulankuang.github.io/polaris-cooktop-precision-cooking/?task=3&test=1#task3 |
| Same prototype with the researcher toolbar | https://shulankuang.github.io/polaris-cooktop-precision-cooking/?task=3#task3 |

> Don't use the old `http://10.x.x.x:8080/...` links. They only work while Shulan's Mac is on and
> on the same Wi-Fi, and the address changes whenever the Mac reconnects.

---

## 2. Set up the iPad (once)

1. On the iPad, open the **iPad testing** link above in **Safari**.
2. Tap **Share → Add to Home Screen → Add**. The icon opens the prototype full screen.
3. If there's an older Polaris icon on the home screen, delete it.
4. Turn the volume up. The prototype plays knob clicks, chimes and timer sounds.

---

## 3. During a test session

- **Between participants:** reset the prototype so every knob is OFF and it's back at the Burners
  screen. Either:
  - turn every knob back to **OFF**, or
  - exit Test Mode (see below), tap **Start Over** in the researcher toolbar, then tap **Test Mode**
    again.
- **Exit Test Mode** (to show the researcher toolbar): **triple-tap the top-right corner** of the
  screen. Tap **Test Mode** in the toolbar to hide it again.
- **Touch dots:** a white dot shows under the participant's finger while it touches the screen and
  disappears when they lift it, so iPad screen recordings show every tap and drag. Turn it on or off
  with **Touch Dots** in the researcher toolbar (on by default; the setting is remembered).
- **PC Card (A/B test):** the **PC Card** button in the researcher toolbar shows a Precision Cooking
  card on the Burners screen (Figma 3584:23954). Its **Explore** button opens Precision Cooking so the
  participant can browse every mode, but **START stays disabled** until they turn a knob to **PRC**;
  then that burner is picked and START turns on. Off by default; the setting is remembered, so check
  it before each participant (button is pink when on).
- **Steak steps:** Rear Left, Front Left **or the large burner** (Front Right knob) to **PRC** → **Food →
  Beef** (Type Steak) → **START** (several burners can run a steak at once, each with its own tile and
  Start Steps; the large burner's tile sits to its right, Figma 3584:24326). The Burners
  tile shows "Steak / Med Rare / Preheat to 435°F" with **▶ Start Steps** (Figma section 3584:24099).
  The guide: preheat → clean pan → oil → sear 2 min (Start timer) → **Flipped** → second side 2 min →
  **Flipped** → temperature drops to 375°F → **Next** → cook 4:15 → **Flipped** → baste 4:15 →
  **Moved** (or turn the knob OFF) → rest 6 min → chime + "Ready for serve." → **✓ Done** → **Enjoy!** Steak Recap. Timers run fast: 2 min = 12 s,
  4:15 = 18 s, 6 min = 15 s, preheat 8 s. Jump straight in with **Jump → 3C-steakGuided**.
- **Jump to a screen:** with the toolbar showing, use the **Jump** dropdown.
- **Something looks stuck:** close the home-screen app (swipe it away) and open it again, or reload
  the page in Safari.

### What the test covers (Figma "User test doc - Updated")

| Task | What the participant does |
|---|---|
| Intro | Moderator turns the **Rear Left** knob to **PRC** and shows the Temperature, Food and Technique modes |
| Task 1 | Set the Rear Left burner to **375°F** and tap **START** |
| Task 2 | Tap the running burner and update it to **500°F** |
| Task 3 | Turn the **Front Left** knob to PRC, then **Food → Pancakes**, pick a doneness and tap **START** |
| Task 4 | Tap **▶ Start Steps** and go through the guided pancake steps until the **Enjoy!** recap |
| Task 5 | Turn **all burners off** (watch whether they use the knobs or look for an off button on the screen) |

The prototype runs fast so a session doesn't drag: the "3 min" timer finishes in 20 s and the
"1 min" timer in 15 s. If a participant doesn't tap **Flipped** or **Done** within 5 s, an
"Overcooking" alert with a repeating sound starts, as designed.

---

## 4. Making a change

You need:
- a **GitHub account**, added as a collaborator on
  `ShulanKuang/polaris-cooktop-precision-cooking`. Accept the email invite from GitHub.
- **Claude Code** (desktop app or terminal).

Steps:
1. **First time only:** download the project:
   ```bash
   git clone https://github.com/ShulanKuang/polaris-cooktop-precision-cooking.git
   ```
2. Open that folder in Claude Code.
3. Describe the change in plain words, for example *"Change the step 2 text to 'Add oil to the pan.'"*
   Paste a Figma link if you have one; Claude needs your own Figma access to read it.
4. Claude reads `CLAUDE.md`, which holds the project rules. It gets the latest version, makes the
   change, checks it in a browser and publishes it with `scripts/publish.sh`. If it doesn't publish
   on its own, ask: *"Publish this with scripts/publish.sh."*
5. When it reports **"Pages is serving"**, the live link has the change. On the iPad, close the
   home-screen app and open it again; if it still shows the old version, wait a few minutes. GitHub
   can keep the old page for up to 10 minutes.

**Undo a change:** ask Claude: *"Revert the last change and publish."* Every published change is
saved in GitHub's history, so nothing is ever lost.

---

## 5. If something goes wrong

| Problem | Fix |
|---|---|
| iPad shows "Safari can't open the page" | Check the iPad is on Wi-Fi **with internet**, then reopen. |
| Change published but iPad shows the old version | Close and reopen the home-screen app; wait up to 10 minutes. |
| Publishing fails with "permission denied" / 403 | Your GitHub account isn't a collaborator yet; accept the invite email. |
| Publishing fails with "rejected" / "non-fast-forward" | Someone else published first. Ask Claude: *"Pull the latest and publish again."* |
| The lab has **no internet** | Run it from your own laptop: in the project folder run `python3 scripts/serve.py`, get your laptop's address with `ipconfig getifaddr en0` (Mac), and open `http://<that address>:8080/?task=3&test=1#task3` on the iPad (same Wi-Fi). Keep the laptop awake. |
| Something broke after a change | Ask Claude to revert it (see "Undo a change" above). |

---

## 6. Where to learn more

- `README.md`: every screen and flow in detail.
- `docs/master_reference.md`: design decisions and Figma node mapping.
- `CLAUDE.md`: rules Claude follows in this project.
