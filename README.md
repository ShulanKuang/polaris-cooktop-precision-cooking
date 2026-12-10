# Polaris Cooktop Precision Cooking Prototype

Interactive prototype for the **October 2026 Polaris Cooktop Precision Cooking User Testing**. Designed specifically for the **ROUX 6.75" appliance touchscreen** (1024 × 384 px) with dedicated researcher controls docked outside the appliance canvas, and an authentic **5-knob physical manifold** positioned beneath the display.

> **Running tests or making changes while Shulan is away?** Start with [HANDOFF.md](HANDOFF.md).

---

## 🚀 Live Interactive Prototype Links

* **🌐 Live link (GitHub Pages — share this one, e.g. with the test moderator)**:
  https://shulankuang.github.io/polaris-cooktop-precision-cooking/?task=3#task3
  *Opens straight in Test Mode:* https://shulankuang.github.io/polaris-cooktop-precision-cooking/?task=3&test=1#task3
  *(Browsers may keep the page for up to 10 minutes — refresh once to get the latest version.)*

* **📶 iPad / Lab Wi-Fi link**: `http://<this Mac's Wi-Fi IP>:8080/?task=3#task3` (the address changes whenever the Mac reconnects; for testing without this Mac, use the live link)
  *(Zero-latency in-person testing; the iPad must be on the same Wi-Fi and the local server must be running.)*

* **💻 Local link**: `http://localhost:8080/?task=3#task3`
  Start the local server from the project folder:
  ```bash
  python3 scripts/serve.py
  ```
  `scripts/serve.py` serves on port 8080 with **no-cache** headers, so a plain refresh on the laptop or iPad always shows the latest files.

---

## 🔄 Publishing Changes (keeps all three links in sync)

After any change, run:
```bash
scripts/publish.sh "fix: <what changed>"
```
The script:
1. Bumps the `?v=` cache tags on `styles.css` and `app.js` in `index.html` (and on any image/font/sound edited in place) so iPad Safari and the home-screen app never show stale files.
2. Makes sure the local no-cache server is running on port 8080.
3. Commits and pushes to `main` (GitHub Pages publishes from `main` `/`).
4. Waits until the live GitHub Pages link serves the new version.

> Antigravity edits made in this folder show up on the local/iPad links right away, but reach the live link only after they are published.

---

## 📱 iPad Setup for User Testing

To achieve the authentic, borderless appliance feel during user research:
1. Open the prototype link in **Safari** on the iPad.
2. Tap the **Share** button (square with upward arrow).
3. Select **"Add to Home Screen"**.
4. Launch the app from the home screen icon — it runs full-screen without browser URL bars or navigation tabs!

---

## 📏 Physical 1:1 Hardware Scale (iPad Pro 13" Calibration)

To ensure true-to-life ergonomics, reachability, and touch target sizing during in-person testing, the prototype accurately scales the 1024 × 384 px digital canvas to match the physical ROUX 6.75" appliance hardware:

* **Real Physical Dimensions**: **160.512 mm** wide × **60.192 mm** tall
* **iPad Pro 13-inch (M5) Retina**: 264 physical PPI (132 CSS points/in)
* **Calibrated Scale Ratio**: **0.8146×** (`834.16 CSS px ÷ 1024 px`)
* **Researcher Controls**: Tap **`📏 Physical 1:1 (160.5mm)`** or **`100% Canvas`** in the top right corner of the toolbar to instantly switch between physical size and full-width presentation.
* **Vertical Position Stability**: The researcher subbar (`.researcher-subbar`) is locked to an exact fixed height of **52px** across all three tasks, guaranteeing zero vertical shifting or jumping of the appliance screen when switching between tasks.

---

## 🎬 Test Mode (participant sessions)

* Tap **🎬 Test Mode** next to **RESEARCHER CONTROLS** to hide the researcher toolbar, screen badge / Jump bar and footer — only the **HMI screen and knobs** remain.
* **Exit:** triple-tap the **top-right corner** of the screen (or press **Esc** on a keyboard). A 2.5 s hint shows when Test Mode turns on.
* Test Mode stays on after a reload. Add `&test=1` to the link to open directly in Test Mode, or `&test=0` to force the researcher controls back.

---

## 🔥 Burner & Navigation Rules (Task 3)

* **Only the physical knobs turn a burner off.** The nav rail **Back / Cooktop / Home** and the on-screen **‹** back buttons just return to the Burners screen; the knob and burner stay on.
* **Pancakes (Food mode) after START:** the nav rail **Back caret is dimmed and disabled** on the Pancakes burner screen, and **Cooktop** stays on that screen. To change the Pancakes burner, turn its knob **OFF** and start over.
* **Info tags after START:**
  * **Temperature-mode tags** (e.g. Rear Left "Temperature 500°F") can be tapped at **any** stage — including while Pancakes is running — to edit the temperature. **UPDATE** saves and returns to the screen you came from; Back returns without changes.
  * **Food (Pancakes, Steak) and Technique (Caramelize) tags are display-only.**
  * The Pancakes **"▶ Start Steps"** button always opens step-by-step guided cooking.
* **Screens always match the knobs.** A burner is only shown as on when its own knob is turned. The app never switches a knob on by itself (e.g. using only the Front Left never turns on the Rear Left). If the running temperature burner is the Front Left, Burner Status shows its tile on the Front Left row and the Rear Left as OFF.
* **Pancakes side panel order:** Doneness, Cooking Tips, Cookware, Burner. The panel scrolls vertically by drag/swipe with no visible scrollbar.
* **Beef side panel order:** Type, Doneness, Thickness, Burner, Recommend Cookware, Cooking Tips. It opens on **Type** with the selected card centered; Type/Doneness card titles are centered (Figma `3028:30032`, `3009:10309`).
* **Several burners at once:** any burner can be started while others run, in any order. Every Burners view keeps showing all running burners:
  * **Pancakes view** (`pancakesPreheat`) while Pancakes runs on Front Left — also shows the large burner live (power level / PRC), its Temperature tile or Steak tile + Start Steps.
  * **Food view** (`foodBurnerStatus`) for steak on Rear Left / Front Left / large burner, each with its own tile + Start Steps, plus a Temperature burner on the other left burner.
  * **Burner Status** (`burnerStatus`) for a single Temperature burner: Rear Left, Front Left (`.is-status-fl`) or the large burner (`.is-status-main`, tile to the right of the burner).
  * Turning a knob to PRC from any of these views opens Precision Cooking for that burner; turning it OFF removes only that burner.
* **Mode tiles start unselected** (Food, Technique, Recent Used) every time a burner opens Precision Cooking; a tile only turns white after it is pressed.
* The side panel title ("Burners | Pancakes", "Cooktop | Beef") is a label only — use the nav rail Back button.

---

## 🔘 Burner Mode Icons

Running burners show the icon of the mode that was selected and started (Figma exports in `assets/burner-modes/`):

| Mode | Figma node | Shown on |
|---|---|---|
| Temperature (thermometer + °F) | 3508:26715 | Rear Left burner on Burner Status, Burners start card, Pancakes and Steak burner screens |
| Food (thermometer + food) | 3508:26692 | Pancakes / Steak burner on their Burners screens and the selected burner in the mini cooktop map (Steak preheating / preheated) |
| Technique (thermometer + pan) | 3508:26701 | Selected burner in the mini cooktop map (Caramelize preheating / preheated) |

A burner that is only turned on (no mode started yet) keeps the plain thermometer icon. Mode icons hide when that burner is shown OFF.

---

## 📋 User Test Plan & Status

The prototype includes an external researcher toolbar positioned above the appliance screen:

| Task | Status | Focus / Objectives | Controls Available |
| :--- | :---: | :--- | :--- |
| **Task 1: Awareness Test** | **ARCHIVED / HIDDEN** | *(Removed from display per research review; all code, assets, and data preserved)* Originally evaluated glance awareness of active heating burners and precision cooking states. | • **Preserved in Code**: Complete DOM markup, glance timing engine (0.5s / 1s / 2s), and flipped Figma 2294:8399 assets remain fully intact for future recall.<br>• **Display Hidden**: Switcher button and screen jumper options cleanly hidden from participant and researcher views. |
| **Task 2: Concept Evaluation** | **ACTIVE** | Evaluate participant comprehension of Precision Cooking pillars (Spotlight, Technique, Food, Temperature Picker, and Digital Pad). | • **Explore Screen (`PC-explore`)** with clickable Explore button<br>• **Tab Navigation Bar** (Spotlight, Technique, Food, Temperature)<br>• **Dynamic Buttontile Components** with official Roux design tokens<br>• **Vertical Scrollable Tiles** for Food & Technique with top crop at $y = 179\text{px}$<br>• **Hardware-accelerated Backdrop Blur** (`-webkit-backdrop-filter: blur(16px)`)<br>• **Temperature Picker ⇄ Digital Pad Switcher** via secondary round button<br>• **Interactive Digipad Keypad** (0-9, Clear, Backspace, live display)<br>• *(Note: Activity bar removed from Task 2 per design direction)* |
| **Task 3: Usability Flow** | **ACTIVE** | Full interactive precision cooking workflow (Tasks 3A, 3B, 3C, 3E) with authentic 1.5× physical knobs manifold, 0.5 s set delay (single click) for Power Levels 1–10 and PRC (no arc; see §1 for current knob timing and sounds), dynamic preheat temperature status, vertical food options scrolling, and dual-knob control. | • **New 1.5× Scaled Physical Knobs Manifold** (`aspect-ratio: 2000 / 432`) at 2× Retina resolution (4000 × 864 px)<br>• **5 Rotatable Knobs with Pointer/Touch Drag & Tap Toggle** (`knob-nose-figma.png`)<br>• **Glowing LED Light Indicators (`knob-light-figma.png`)**: Unlit in standby, illuminates white when turned to PRC/ON<br>• **Magnetic Detents**: Snaps cleanly to `OFF` (0°), `PRC` (-56°), and power levels 1–10 ($55^\circ - 270^\circ$ evenly distributed)<br>• **Power Levels & PRC**: see Task 3 Flow §1 (0.5 s set delay, one click, no arc)<br>• **Interactive Temperature Picker & Digital Pad**: Horizontal scroll carousel ($200^\circ\text{F} - 500^\circ\text{F}$) and 10-key digital pad with seamless two-way switching<br>• **Burner Status Screen (Figma 2310:12162 & 3051:42542)**: Active burner card running at target temperature with live dynamic climbing readout, 1.0s target reached delay, and 2-row preheated state<br>• **Preheat Complete Toast (Figma 3051:42525)**: Slides up from bottom with 10s auto-dismiss<br>• **Food Mode Grid & Vertical Scroll (Figma 3021:26359 & 3060:42632)**: 3 cards per row, transparent background, touch drag scrolling, and Beef selection transitioning to Beef Menu (Figma 3028:28875). |

---

## 🔒 iPad Touch & Gesture Lockdown (Zero Enlarging or Shifting)

To prevent unintentional viewport shifting, bounce, or accidental zooming when participants touch or swipe the screen:
1. **Viewport Fixed Lock**: `html, body` is strictly fixed (`position: fixed; width: 100%; height: 100%; overflow: hidden; overscroll-behavior: none; touch-action: none;`), eliminating Safari's elastic drag and rubber-band bounce.
2. **Pinch-to-Zoom Prevention**: Active JavaScript interceptors (`gesturestart`, `gesturechange`, `gestureend` calling `e.preventDefault()`) block Safari's multi-touch pinch magnification.
3. **Multi-Touch Zoom Suppression**: `touchstart` and `touchmove` events with `e.touches.length > 1` are intercepted and cancelled immediately.
4. **Selective Touch Routing**: Touch scrolling is strictly confined to designated scroll containers (`.t3-picker-track`, `.t2-picker-track`, `.t2-options-scroll-container`, `.t3-drawer-scrollable-options`, `.t3-doneness-carousel`, `.t3-recipe-cards-track`), while touch movement on the manifold, bezels, buttons, and canvas is prevented from panning the viewport.
5. **Double-Tap Zoom Blocked**: Non-interactive double-taps are cancelled within a 300ms window, and button elements leverage `touch-action: manipulation` for instant, non-zooming single taps.
6. **Selection & Loupe Suppression**: Context menus and callout loupes (`contextmenu`, `-webkit-touch-callout: none; user-select: none;`) are completely suppressed.

---

## 🍳 Task 3 Flow Details (Precision Cooking Usability Flow)

### 1. Startup via Physical Knob
- **Standby (`Task3A-start`)**: All burners OFF. Manifold panel sits beneath display with 5 clean, unlit knobs.
- **Continuous Knob Turning (Min to Max & PRC)**: Turning any standard knob (1, 2, 4, 5) clockwise rolls the dedicated burner display through power levels **1 to 10** equally divided across the entire arc from MIN (55 deg) to MAX (270 deg). While setting and moving the knob, previous and next numbers remain visible in gray above and below the selected number (e.g. 4 and 6 in gray when 5 is selected). Users can seamlessly continue turning clockwise past Level 10/MAX directly into **PRC** (-56 deg) without getting locked at MAX!
- **Knob sounds (December 2026):** no click per level while turning. One click plays when the burner becomes active (set). Moving a set burner to a different level plays `sounds/Cancel.wav` right away, then the set click at the new level. Every valid screen tap plays the touch click.
- **Power Levels 1–10:** stop on a level → **0.5 s** later the disc turns to the active white state (light disc, dark numeral) with one click. No arc. Stays on the Burners screen.
- **Precision Cooking (PRC):** stop on PRC → **0.5 s** later the burner turns to the enabled white state (light disc, dark thermometer) with one click — no magenta progress ring — then **0.4 s** later the screen slides to Precision Cooking (slide 0.65 s, slower so the change is easy to see).
- Constants: `startT3BurnerArc` / `startT3BurnerPowerConfirmation` (500 ms set delay, 400 ms PRC hold), `transitionToT3Temperature` (650 ms slide).

### 2. Temperature Selection & Preheating
- **Navigate to Temperature**: Tapping the temperature section or tab opens `Task3B-PCTemperature`.
- **Horizontal Temperature Picker & Digital Pad**: Custom horizontal wheel ($200^\circ\text{F} - 500^\circ\text{F}$ in $25^\circ$ steps), centered on $375^\circ\text{F}$ with touch-snap physics and tick audio. Circular keypad button toggles seamlessly with the 10-key Digital Pad screen (Figma `3017:25641`).
- **Tap START**:
  - **Direct Transition to Burner Status**: Directly navigates to the 3-Burner Status screen (`Task3B-burnerStatus` / Figma `2310:12162`).
  - **Activity Bar Rule**: The bottom flowing magenta-to-blue activity bar **only starts appearing now**! (It does NOT show up before START is tapped).
- **Burner Status Overview (`Task3B-burnerStatus` / Figma `2310:12162` & `3051:42542`)**:
  - Shows the rear-left burner actively running at the selected target temperature with authentic solid light grey circular badge (`#D9D8D7`), dark thermometer icon (`#303238`), seamless frosted glass card, `COOKTOP HOT` badge, and bottom running activity bar.
  - **Live Dynamic Temperature**: Title displays `"Temperature"`, number climbs smoothly ($182^\circ\text{F} \to \text{target}$ over 5s), and `"Preheat to [Target]°F"` remains locked to a single line.
  - **Target Reached & 1.0s Delay**: When reaching target temperature, waits 1.0s before transforming into the 2-row `"Preheated"` card.
  - **Preheat Complete Toast (Figma `3051:42525`)**: Slides up from bottom (*"Preheat complete.    OK   ✕"*) with 10s auto-dismiss.
  - **Status Card Tap Navigation (Figma `3017:26093`, `3017:26217`, `2315:14158`)**: Tapping the active burner info card opens the temperature picker screen with the current running temperature and `UPDATE` button.
  - All other 4 burners are OFF until the user turns another knob.

### 3. Food Mode & Multi-Burner Usability Flow (Task 3C)
- **Multi-Knob Rotation & Control**: All 5 knobs can be independently turned and controlled.
- **Front-Left Knob PRC Activation**: Turning Knob 1 (Front Left) to PRC ($-56^\circ$) directly navigates to the Precision Cooking Temperature Picker and enables the **Food** tab (Figma `3021:26359`).
- **Content-Only Slide Transition**: Switching between Precision Cooking tabs (`temperature`, `food`, `technique`) animates content smoothly to left/right while keeping header, mini-map, status bar, and background fixed.
- **Food Mode Grid & Vertical Scrolling (Figma `3021:26359` & `3060:42632`)**:
  - Categorized food option tiles arranged in 3 columns.
  - Transparent card background with crisp white typography.
  - Smooth vertical touch dragging & momentum scrolling starting at $y = 123\text{px}$.
  - Tapping **Beef** activates the authentic white selected state and transitions to the **Beef Menu screen** (Figma `3028:28875`).
- **Physical Knobs Hardware Metaphor (Knobs Never Auto Turn Off)**:
  - Knobs reflect the physical state of the cooktop dials and never auto-turn off across screen transitions.
  - Multiple knobs can remain illuminated and active simultaneously.
  - Knobs only turn off when the user explicitly rotates or taps them back to $0^\circ$ (OFF).
  - When all active knobs are turned off, the screen burner readouts show OFF, the activity bar shuts off, and the interface smoothly resets back to `3-start`.

### 4. Caramelize Technique Flow from Main Burner (Task 3E)
- **Direct Main Burner Trigger**: Turning Knob 4 (Right Front 176px Main Burner) to PRC detent ($-56^\circ$) or clicking the main burner graphic hotspot on `3-start`:
  - Illuminates Knob 4's white halo LED and sets roller 4 to PRC.
  - Activates the gradient **Activity Bar** at the bottom.
  - Displays the red **COOKTOP HOT** indicator pill ($130 \times 24\text{px}$, Figma `2315:14060`) in the 48px top status bar.
  - Triggers the 3-second countdown toast (*"Switching to precision cooking in 3s... Cancel"*).
  - Automatically transitions to Spotlight (`3A-spotlight`) upon countdown completion.
- **Technique Tab Navigation**: Tapping the **Technique** tab on the navigation bar switches to the 8-tile Technique grid (`3E-technique`).
- **Caramelize Selection & Direct Preheating**:
  - Selecting the **Caramelize** mode tile immediately launches the Caramelize Preheating screen (Figma `2348:17716`).
  - Dynamic Current temperature ramps up from **182°F** to **375°F** with clean, glitch-free typography and exact baseline alignment with the Target 375°F column.
- **Preheat Complete Transition & Toast Notification**:
  - When the temperature reaches **375°F**, transitions to the Preheated screen (Figma `2348:17836`).
  - **Preheat complete** toast (Figma `2348:17877`) smoothly slides up from the bottom with spring motion.
  - Clicking **OK** or **✕** dismisses the toast while maintaining the Preheated state.
  - Turning Knob 4 back to **OFF** turns off the burner, deactivates the activity bar, and cleanly returns to `3-start`.

### 5. Pancakes Step-by-Step Guided Cooking Flow (Figma Section 3436:25475)
- **Entry points**:
  - **"▶ Start Steps" pill** on the Pancakes burner tile (Figma `3549:29546` in `3299:24045`, replaces the chef hat). Opens at the **Preheat** step while preheating, or at **Step 1** once the pan is at 400°F.
  - **Cooking Tips → "▶ Start Step-by-Step"** (play icon, Figma `3299:23383`): starts the burner and opens at the Preheat step.
- **Header**: "Pancakes / Step-by-Step Guided Cooking".
- **Steps** (cards slide left as you advance; cards 2 away fade to 75%, 3+ away to 50%):

  | Step | Card text | Button | Behaviour |
  |---|---|---|---|
  | 0 | Preheat pan to 400ºF. Please wait... | Preheating... (disabled) | Auto-advances to Step 1 when preheat finishes |
  | 1 | Preheat complete. Start with a clean pan. | Next | |
  | 2 | Add butter to the pan. | Next | |
  | 3 | Pour pancake batter. Cook for 3 mins. | ⏱ Start 3 mins timer → Cooking... | Countdown 3:00 → 0:00 in **20 s** (prototype speed), chime, auto-advance to Step 4 |
  | 4 | Flip the pancake now. | ✓ Flipped | No tap for **5 s** → orange card + red **"Overcooking 0:01…"** count-up (real seconds) with a chime every ~2.2 s until Flipped |
  | 5 | Cook the second side for 1 min. | Cooking... (disabled) | Countdown starts automatically when Flipped is tapped; 1:00 → 0:00 in **15 s**, chime, auto-advance to Step 6 |
  | 6 | Remove pancake and serve. | ✓ Done · + Start Next One | Same 5 s overcooking alert. **Done** stops it and shows the "Enjoy!" popup with a **Pancake Recap** (Figma `3557:45034`): First Side "3:00 + Ns" (N = real seconds before Flipped, orange), Second Side "1:00 + Ns" (real seconds before Done), and TOTAL = 4:00 + both waits **Start Next One** jumps straight back to Step 1 |

- **Gating**: forward only via each step's button. Swipe/tap an earlier card to go back (that step restarts); locked while a countdown runs.
- Timers and the overcooking chime stop when leaving the screen (Exit, nav rail, knob OFF).
- Timing constants live in `T3_GUIDED_TIMERS`, `T3_OVERCOOK_DELAY_MS` and `T3_OVERCOOK_CHIME_MS` in `app.js`.
- **Hardware Knob Integration**: turning the burner's knob to OFF ends guided cooking, turns the burner off and returns to the Burners screen.
- **Status bar "COOKTOP HOT"** shows whenever any burner is on.

### 6. Steak Step-by-Step Guided Cooking (Figma Section 3584:24099)
- **Start:** turn a knob to **PRC** (Rear Left, Front Left or the large burner) → **Food → Beef** (Type Steak) → **START**. The Burners view shows the burner's tile "Steak / Med Rare / Preheat to 435°F" with **▶ Start Steps** (large burner: tile to the right, Figma `3584:24326`). Preheat takes 8 s; staying on Burners shows the "Preheat complete." toast (Figma `3584:24383`).
- Same guided screen as Pancakes (`#t3ScreenGuidedCooking.is-steak`, track `#t3SteakTrack`); the mini burner map highlights the steak's burner (`steak_guided_bg.png`, `_rl.png`, `_main.png`).

  | Step | Card text | Button | Behaviour |
  |---|---|---|---|
  | 0 | Preheat pan to 435ºF. Please wait... | Preheating... | continues the burner's 8 s preheat |
  | 1 | Preheat complete. Start with a clean pan. | Next | |
  | 2 | Add 2 tbsp high-heat oil. | Next | |
  | 3 | Add the seasoned steak. Sear for 2 mins. | ⏱ Start 2 mins timer → Cooking... | 2:00 in **12 s** |
  | 4 | Flip the steak now. | ✓ Flipped | 5 s overcook alert; Flipped starts step 5 |
  | 5 | Sear the second side for 2 mins. | Cooking... | auto 2:00 in 12 s |
  | 6 | Flip the steak. → Temperature is adjusted for baste steps. → Temperature reached, ready for next step. | ✓ Flipped → **Cooling...** → Next | 375°F bar fills in 4 s (Figma `3584:27733`, `3590:29803`) |
  | 7 | Cook for 4min 15s. | Cooking... | auto 4:15 in **18 s** |
  | 8 | Flip the steak. | ✓ Flipped | overcook alert |
  | 9 | Add garlic and thyme. Baste until the timer ends. | Cooking... | auto 4:15 in 18 s |
  | 10 | Move the steak to a plate. Turn off the burner. | ✓ Moved | overcook alert; **turning that knob OFF also counts as Moved** |
  | 11 | Rest for 6 mins then serve. → Ready for serve. | Resting... → ✓ Done | 6:00 in **15 s**, chime, then "Ready for serve." (Figma `3591:40278`) |

- **Done** opens "Enjoy!" with a **Steak Recap**: Sear 4:00 + extra (time to tap Flipped at 4 and 6), Baste 8:30 + extra (Flipped at 8, Moved at 10), TOTAL. Done on the recap turns that burner off and returns to Burners (other burners keep running).
- Config: `T3_GUIDED_RECIPES.steak` in `app.js` (timers, overcook steps, flips); steak sessions per burner in `t3SteakSessions`.
- Jump straight in: **Jump → 3C-steakGuided**.

### 7. PC Card (A/B test, Figma 3584:23954)
- Toolbar **PC Card** (pink when on, remembered in `localStorage` `polaris_pc_card`) shows the Precision Cooking guide card on the Burners screen; burners shift right.
- **Explore** opens Precision Cooking with every mode browsable but **START disabled** (greyed). Tapping a disabled START shows the toast "Turn knob to PRC to set Precision Cooking." (Figma `3584:24088`, OK / ✕, auto-hides after 5 s).
- Turning a knob to PRC while exploring picks that burner and enables START without leaving the screen. Back returns to the card. The activity bar stays off while exploring with no burner on.

---

## 🎛️ Manifold & Knobs Geometry (1.5× Enlarged)

The cooktop manifold was upgraded with the new Figma design export at **2000 × 432 px** canvas:

* **Resolution**: Rendered at **2× Retina (4000 × 864 px)** for razor-sharp visual fidelity on iPad Pro 13".
* **On-Screen Size**: Knobs and manifold are **1.45× (~1.5×) larger** on screen compared to the original 2894px frame.
* **Knob Center Coordinates (2000 × 432 coordinate system)**:
  - **Knob 1 (Front Left)**: `10.9%` ($X = 218\text{px}$)
  - **Knob 2 (Rear Left)**: `30.45%` ($X = 609\text{px}$)
  - **Knob 3 (Center)**: `50.0%` ($X = 1000\text{px}$)
  - **Knob 4 (Rear Right)**: `69.55%` ($X = 1391\text{px}$)
  - **Knob 5 (Front Right)**: `89.1%` ($X = 1782\text{px}$)
  - **Center Y**: `53.24074%` ($Y = 230\text{px}$)
  - **Symmetrical Margins**: Exactly $218\text{px}$ from both outer edges.
* **Knob Touch Target & Assembly**: `calc(232 / 2000 * 100cqw)` with centered 3D nose image overlay (`assets/knob-nose-figma.png`).
* **Active LED Glow**: `top: calc(50% - (128.25 / 232 * 100%))` with smooth opacity transition.

---

## 🍳 Task 2 Details (Precision Cooking Concept Evaluation)

Task 2 is fully wired with authentic 1024 × 384 px Figma artboards and interactive components:

1. **Start Screen (`PC-explore`)**: Clickable pill-shaped **Explore** button navigating to Precision Cooking.
2. **Back Navigation (`< Cooktop`)**: Returns to the Explore screen.
3. **Tab Group Navigation**: Spotlight, Technique, Food, and Temperature tabs.
4. **Dynamic Option Tiles**: Authentic `.buttontile` components using Roux tokens (`176 × 96px`, `rgba(75, 76, 82, 0.8)` default, `rgba(244, 244, 242, 1)` selected).
5. **Vertical Scrolling & Top Cropping**: 14 Technique options and 16 Food options scroll smoothly with fixed crop at $y = 179\text{px}$.
6. **Frosted Glass / Background Blur**: `-webkit-backdrop-filter: blur(16px)` with GPU acceleration.
7. **Temperature Dial & Digipad**:
   - Horizontal snap carousel ($200^\circ\text{F} - 500^\circ\text{F}$ in $10^\circ$ increments).
   - 12-key numeric Digipad (0–9, Clear, Backspace).
   - Seamless two-way state synchronization.

---

## 🎛 Task 3 Details (Precision Cooking Flow & Multi-Burner Animated Rollers)

Task 3 replicates the full physical-to-digital interaction model between the 5 cooktop knobs and the appliance touch screen:

1. **5 Interactive Burner Displays (Exact Concentric Alignment)**:
   - **Knob 1 (Far Left)** $\rightarrow$ **Front-Left Burner (128px)**: `left: 323.5px; top: 216px;`
   - **Knob 2 (Mid-Left)** $\rightarrow$ **Rear-Left Burner (128px)**: `left: 323.5px; top: 72px;`
   - **Knob 3 (Center)** $\rightarrow$ **Rear-Center Burner (106px)**: `left: 469px; top: 73px;` (ON/OFF rotary toggle)
   - **Knob 4 (Mid-Right)** $\rightarrow$ **Main Burner (176px)**: `left: 521.5px; top: 169px;` ($1.375\times$ scaled diameter, 52px item height, 47px bold selected numerals, scaled $42\times 55\text{px}$ thermometer SVG)
   - **Knob 5 (Far Right)** $\rightarrow$ **Rear-Right Burner (128px)**: `left: 663px; top: 72px;`
2. **Equally Divided Power Levels (1–10)**:
   - Turning Knobs 1, 2, 4, or 5 clockwise rolls the dedicated burner display through power levels 1 to 10 equally divided across the entire arc from MIN ($55^\circ$) to MAX ($270^\circ$, 9 o'clock) inside the dashed white ring (no click per level; one click when the level is set).
3. **Knob 3 ON/OFF Behavior**:
   - Rotates $0^\circ \to 45^\circ$. Below $25^\circ$, Burner 3 shows OFF / unlit; at $\ge 25^\circ$, it illuminates active and displays bold white "ON" inside the 106px dashed ring.
4. **Precision Cooking Trigger**:
   - Turning any PRC-enabled knob (1, 2, 4, 5) counter-clockwise to `PRC` detent ($-56^\circ$) illuminates the knob LED and shows the thermometer icon; 0.5 s later the burner turns to the enabled white state (one click) and 0.4 s later the screen slides to Precision Cooking (see Task 3 Flow §1).
5. **Full Precision Cooking Workflow**:
   - **Spotlight $\rightarrow$ Temperature**: Select recipes or navigate directly to the Temperature tab.
   - **Horizontal Carousel Wheel**: Temperature selection from $200^\circ\text{F}$ to $500^\circ\text{F}$ ($25^\circ\text{F}$ steps).
   - **Preheat & Status Flow**: Live 5-second animated preheat from $182^\circ\text{F}$ to $375^\circ\text{F}$ $\rightarrow$ Preheat Complete banner $\rightarrow$ Active Burner Status card with running activity bar.

---

## 🔬 Task 1 Details (Awareness Test)

* **Silent Operation**: All sounds are disabled for Task 1 to ensure participant responses are purely driven by visual recognition.
* **Standby Shield**: Screen remains hidden under a dark standby cover until the researcher triggers an exposure.
* **Timed Auto-Re-cover**: Clicking `0.5s`, `1s`, or `2s` reveals the screen for that exact duration before automatically returning to standby.
* **Preview Mode**: Clicking `Preview` toggles the screen continuously on/off for inspection.
* **Running Activity Bar**: Seamless gradient animation cycling from magenta to blue to magenta with GPU hardware-accelerated `transform: translate3d(-1024px, 0, 0)` on a dedicated 2048px track.

---

## 🛠 Technical Specifications

* **Appliance Display Canvas**: Exact 1024 × 384 pixels (ROUX 6.75" display aspect ratio).
* **Typography**: GE Appliances Profile Display and Profile Text font families loaded via local `@font-face`.
* **Architecture**: Vanilla HTML5, CSS3, and JavaScript — zero external dependencies, no build steps required.
* **Cache Busting**: Versioned CSS/JS/asset URLs (e.g. `?v=20261124-092939`), bumped automatically by `scripts/publish.sh`, plus a no-cache local server (`scripts/serve.py`).
* **Project notes for Claude Code**: see [`CLAUDE.md`](CLAUDE.md); Antigravity notes: [`GEMINI.md`](GEMINI.md).
