# Starlight: Build Plan

A cute, Christmas-themed Mac app. Snow falls over your screen and settles on the
Dock, on the tops of app windows and along the bottom of the screen. You can switch
to **Play mode** from the menu bar to scoop and throw snowballs and build snowmen.
Santa's sleigh flies past now and then, and frost creeps in when you leave the Mac alone.

---

## 1. What we're building (scope)

### Core
- **Snow that settles** on:
  - the **Dock**
  - the **tops of app windows**, sitting exactly flush with the rounded corners
  - the **bottom of each screen** (a "floor" drift)
- **Natural drifts.** Uneven, soft piles, never flat slabs.
- **Snow reacts to windows.** Move a window and its snow slides off and falls. Close or
  minimise it and the snow drops onto whatever is underneath. Make it narrower and the
  snow past the new edge falls off.
- **Menu bar controls.** Every setting lives here, **including the Play mode switch**.
  There's no hold-a-key mode.
- **Good on battery.** Smooth, low CPU use. Snow pauses for full-screen apps and when the screen is locked.

### Play mode (turned on from the menu bar)
- **Scoop and throw.** Press on a pile to scoop up a snowball (hold longer for a bigger one),
  then fling it. It flies, bounces a little and bursts into powder that settles again.
- **Build a snowman.** Roll a snowball along a pile to grow it. Stack three snowballs, biggest
  at the bottom, and they snap together into a snowman with a cute face, scarf and hat.
  Snowmen are remembered between launches.

### Christmas extras
- **Santa's sleigh.** Flies across the top of the screen every so often, leaving a sparkle trail.
  Hit it with a snowball to make a little present drop.
- **Frost.** After a few minutes of no mouse or keyboard use, frost slowly grows in from the
  screen corners. Touch the mouse and it melts away.

### Not in version 1 (ideas for later)
Lights on the Dock and menu bar, a walking penguin or robin, advent calendar unlocks,
weather sync, Shortcuts actions, sounds, and seasonal modes (e.g. New Year fireworks).

---

## 2. Look and feel: "cute first"

- **Shapes.** Everything round and soft. No sharp corners, no thin harsh lines.
- **Colours.** Warm white snow with a soft blue-lavender shadow underneath and a faint
  highlight along the top. Accent colours: candy-cane red, pine green, soft gold.
- **Snowflakes.** A mix of soft round dots (most of them) and a few chubby 6-arm flakes
  that slowly spin. An occasional sparkle twinkles on a pile.
- **Snowman.** Round body, blush cheeks, coal smile, carrot nose, knitted scarf, and a
  random hat (beanie, top hat or Santa hat).
- **Santa's sleigh.** Chunky and rounded, with two or three reindeer (Rudolph's nose glows)
  bobbing up and down as they fly.
- **Frost.** Delicate white-blue feathery patterns, soft at the edges, never blocking the
  middle of the screen.
- **Menu bar.** A small snowflake icon that turns into a mitten while Play mode is on.
  The pop-up panel uses big rounded toggles, little illustrations and friendly wording
  ("Snowiness", "Fluffiness", "Breeze").
- **Cursor in Play mode.** A cute mitten when you hover over snow, and a closed mitten
  while you're holding a snowball.
- **Art.** Drawn as vector shapes (PDF/SVG assets, or drawn in code) so they stay sharp on
  Retina screens.

---

## 3. Technology choices

| Part | Choice | Why |
|---|---|---|
| Language | Swift 6 | Modern, native |
| Menu bar UI | SwiftUI `MenuBarExtra` (window style) | Easy, cute custom panel |
| Snow overlay | AppKit borderless `NSPanel`, one per screen | Needs special window settings SwiftUI can't do |
| Drawing and physics | SpriteKit (`SKView` in the overlay) | Fast 2D drawing plus built-in physics for snowballs and snowmen |
| Window positions | `CGWindowListCopyWindowInfo` | Gives every window's position and size. No Screen Recording permission needed |
| Dock position and fast window-move alerts | Accessibility API (`AXUIElement`, `AXObserver`) | Only reliable way to find the Dock |
| Idle detection (frost) | `CGEventSource.secondsSinceLastEventType` | No permission needed |
| Launch at login | `SMAppService` | Built in |
| Minimum macOS | 14 (Sonoma) | Covers most users. Also test on 15 and 26 |
| Project file | XcodeGen `project.yml` | Plain-text project, easy to review |
| Updates | Sparkle | Standard for apps sold outside the App Store |

**Distribution.** Sell or give away directly (Developer ID signed and notarised), not through
the Mac App Store. The App Store's sandbox doesn't allow the Accessibility access we need for the Dock.

**Note.** Building and running needs **Xcode on a Mac**. The logic code (the snow maths, corner
shapes and window overlap) goes in its own module with unit tests, so it can be tested without the UI.

---

## 4. How it works (architecture)

```
StarlightApp (SwiftUI, menu bar)
 ├─ Settings (saved with @AppStorage)
 ├─ SnowEngine (one shared "brain")
 │   ├─ SurfaceTracker   → finds window tops, Dock and floor 15–30× a second
 │   ├─ PileStore        → how much snow is on each surface
 │   ├─ FlakeSystem      → falling flakes
 │   ├─ PlayController   → scooping, throwing, snowman building
 │   ├─ SleighDirector   → when Santa flies by
 │   └─ FrostController  → idle → frost → melt
 └─ OverlayWindow ×N (one per screen)
     └─ SnowScene (SpriteKit) draws flakes, piles, snowballs, snowmen, sleigh, frost
```

### 4.1 The overlay window
- Borderless, transparent `NSPanel` covering the whole screen.
- Sits **just above the Dock** in window level, so snow can show on the Dock, but below
  pop-up menus and alerts so it never hides them.
- Shows on every Space, but **not** over full-screen apps.
- Normally **clicks pass straight through** (`ignoresMouseEvents = true`), so it never gets in your way.

### 4.2 Surfaces (where snow can land)
A **surface** is a flat ledge: a left edge, a right edge, a height, and a corner size at each end.
- **Window tops.** From the window list, keep ordinary app windows only (layer 0, on screen,
  bigger than a tiny size). Skip our own windows and full-screen windows.
- **Dock.** Ask the Dock (through Accessibility) for the size and position of its icon bar.
  Also notice when the Dock is on the left or right, or hidden. When it hides, its snow falls off.
- **Floor.** The bottom edge of each screen, above the Dock area.

**Hidden parts.** If window A is in front of window B, the part of B's top edge that A covers
can't hold snow. Any snow on B that would poke up in front of A is cut off. The tracker works
out the **visible pieces** of each top edge using the window front-to-back order.

**Coordinates.** The window list measures from the *top-left* of the main screen, while AppKit
measures from the *bottom-left*. Convert in exactly one place (`Geometry.swift`), with tests.
Getting this wrong is the usual reason snow floats a few pixels off a window.

### 4.3 Snow piles (the "height map")
- Each surface's snow is stored as a row of thin **columns** (one every 2 points), each with a height.
- When a flake lands, it adds a little height to its column and a bit to the neighbours,
  so piles look soft and rounded.
- **Settling.** If one column gets much taller than its neighbour, some snow slides over.
  This keeps drifts natural and stops tall spikes.
- **Max height setting.** Once a pile hits the limit, extra snow tumbles off the ends.
- **Drawing.** Each pile is drawn as one smooth curved shape (with shadow and highlight), and
  only redrawn when its snow changes (at most ~15 times a second), which saves battery.

### 4.4 Sitting flush on rounded corners (important)
This is the main thing that makes other apps look sloppy. The rules:

1. **Snow never goes past the window's sides.** Columns exist only between the window's
   left and right edges. Nothing is ever drawn outside them, and drifts never hang over.
2. **Snow follows the corner curve.** Near each end, the "ground" the snow sits on drops down
   along the window's rounded corner. So the snow's base hugs the curve instead of floating
   in mid-air above it.
3. **Snow thins to nothing at the edge.** Across the corner area, the allowed snow height
   shrinks smoothly to zero, so the snow outline lands exactly on the window's side edge.
   There's no little lip sticking out.
4. **Pixel-perfect.** Edges are lined up to the screen's real pixels, and the snow shape is
   tucked in by half a pixel so blurry anti-aliased edges don't bleed past the window.
5. **The right corner size.** macOS doesn't tell apps how round a window's corners are, and it
   differs by macOS version (and on macOS 26, by window style, e.g. windows with toolbars are
   rounder). Plan:
   - keep a small table of corner sizes per macOS version, measured from screenshots
   - on macOS 26, check (through Accessibility) whether a window has a toolbar and pick the bigger size if so
   - add a hidden **"Corner fit"** slider in settings, just in case
6. **Debug view.** A developer-only switch draws the outline we *think* each window has
   on top of the real window, so mismatches are easy to see and fix.

### 4.5 When windows move
- **Fast alerts.** An Accessibility observer tells us the moment a window starts moving or
  resizing (faster than checking the list repeatedly). Regular checks of the window list
  catch anything the alerts miss.
- **Moved.** The pile breaks into falling flakes and clumps straight away (it slides off),
  so the snow never visibly lags behind the window.
- **Resized narrower.** Only the snow past the new edge falls off.
- **Closed or minimised.** All its snow falls.
- **Covered by another window.** The covered part's snow falls.

### 4.6 Falling flakes
- A fixed-size pool of flakes (about 300–800 depending on "Snowiness"), reused instead of
  being created and deleted.
- Each flake has a size, speed, a gentle side-to-side sway, and is pushed by the "Breeze" setting.
- Each step, check whether a flake has reached a visible surface below it. If so, it lands
  and adds to that pile.
- Bigger flakes fall a little faster and are drawn in front, which gives a sense of depth.

### 4.7 Play mode
- Turned on and off from the menu bar (a big friendly toggle). Esc also turns it off.
- **The click problem.** If the overlay caught every click, you couldn't use your Mac. So the
  overlay **only catches clicks when the pointer is over snow, a snowball or a snowman**:
  - watch the pointer's position all the time
  - over something playable → the overlay catches clicks and shows the mitten cursor
  - anywhere else → clicks pass through as normal
- **Scoop.** Press on a pile to scoop snow from the columns under the pointer. The snowball
  grows the longer you hold, and the pile visibly shrinks.
- **Throw.** Let go while moving and the snowball flies at your mouse speed. It's a physics
  body that bumps off window tops, the Dock and screen edges, then bursts into powder that
  falls and settles.
- **Roll.** Drag a snowball along a pile and it picks up snow and grows.
- **Stack into a snowman.** Drop a smaller snowball on a bigger one and they stick. With three
  stacked (big, medium, small) they turn into a snowman with a little "poof" of sparkles, plus
  a face, scarf and random hat.
- **Snowmen** are saved (where they are and how they're dressed) and come back at the next
  launch. If the window a snowman is on moves away, it tumbles and breaks back into snowballs.
- **Menu extras:** "Clear snowmen" and "Melt all snow".

### 4.8 Santa's sleigh
- Flies past at random every 10–30 minutes (setting: Off / Rarely / Sometimes / Often).
  The menu also has a **"Call Santa now"** button.
- Flies a gentle wavy path across the upper part of the screen, with reindeer legs moving,
  Rudolph's nose glowing and a trail of fading sparkles.
- In Play mode, hitting it with a snowball drops a little wrapped present. It falls, lands on
  a pile, and pops into confetti when clicked.
- Never appears during full-screen apps.

### 4.9 Frost
- After *N* minutes with no mouse or keyboard use (setting, default 5), frost slowly grows in
  from the screen corners over about a minute.
- Drawn with a soft frosty texture and a growing mask that shows more of it over time.
- Any mouse or keyboard use → it melts away over about a second.
- Only covers the corners and edges, never the middle of the screen.

### 4.10 Settings (menu bar panel)
- **Snow on / off** and **Pause**
- **Play mode** toggle (the big one)
- Snowiness (amount), Fluffiness (flake size), Breeze (wind strength and direction)
- How fast snow piles up, and max pile height
- Where snow settles: Windows ☐ Dock ☐ Bottom of screen ☐
- Santa's sleigh frequency, plus "Call Santa now"
- Frost on / off, and the idle delay
- Melt all snow, clear snowmen
- Battery saver (automatic on battery), Launch at login
- About / Quit

### 4.11 Keeping it light (performance)
- 60 frames a second on power, 30 on battery or in Low Power Mode.
- Pause completely when the screen is locked, the display sleeps, or a full-screen app is in front.
- Pile shapes are only redrawn when their snow changes.
- The window list is checked 15–30 times a second, and less when nothing is moving.
- **Goal:** under ~5% CPU on an M1 at default settings. Measure it with Instruments.

### 4.12 Permissions
- **Accessibility.** Needed for snow on the Dock and for quick window-move reactions.
  A friendly first-launch screen explains why, with a button that opens System Settings.
- **If it's refused,** snow still falls and settles on windows and the floor (using only the
  window list). The Dock is simply skipped, and the menu shows a gentle "Enable Dock snow" hint.
- **No Screen Recording permission is needed.**

---

## 5. Project layout

```
starlight/
├─ project.yml                 # XcodeGen project definition
├─ Starlight/
│  ├─ App/                     # StarlightApp, menu bar panel, onboarding
│  ├─ Overlay/                 # OverlayWindow, OverlayController (one per screen)
│  ├─ Scene/                   # SnowScene, nodes for piles, snowballs, snowman, sleigh, frost
│  ├─ Tracking/                # WindowTracker, DockTracker, AX observers
│  ├─ Play/                    # PlayController, cursor handling, snowman builder
│  ├─ Settings/                # Settings model, persistence
│  └─ Resources/               # Asset catalog (art, app icon)
├─ SnowCore/                   # Pure logic, no UI: geometry, height map, corners, overlap
│  └─ Tests/                   # Unit tests for all of the above
└─ PLAN.md
```

---

## 6. Build order (milestones)

Each step ends with something you can run and see.

| # | Milestone | You can see… |
|---|---|---|
| 0 | **Project setup.** XcodeGen project, menu bar icon and empty panel, SnowCore module with tests | A snowflake in the menu bar |
| 1 | **Falling snow.** Click-through overlay on every screen, flake pool, Snowiness/Fluffiness/Breeze settings | Snow falling over everything, clicks still work |
| 2 | **Floor drift.** Height map, settling, smooth pile drawing with cute shading | Snow building up along the bottom of the screen |
| 3 | **Snow on windows.** Window tracking, coordinate conversion, hidden-part handling, **rounded-corner flush fit**, debug outline view | Snow on window tops, sitting perfectly on the corners |
| 4 | **Windows moving.** AX move/resize alerts, snow sliding off, close/minimise handling | Drag a window and its snow tumbles off |
| 5 | **Dock snow.** Find the Dock (bottom/left/right, auto-hide), onboarding for the Accessibility permission | Snow piled on the Dock |
| 6 | **Polish and performance.** Full-screen and lock pausing, battery mode, multi-monitor changes, launch at login, full settings panel | Runs all day without warming the Mac |
| 7 | **Play: scoop and throw.** Hover-based click catching, mitten cursor, scooping, throwing physics, bursts | Throwing snowballs at your windows |
| 8 | **Play: snowmen.** Rolling, stacking, snowman creation, accessories, saving and restoring | A snowman living on your Dock |
| 9 | **Santa's sleigh.** Random schedule, flight animation, sparkle trail, snowball hits drop presents | Santa flying past |
| 10 | **Frost.** Idle timer, growing frost, melting | Frosty corners when you step away |
| 11 | **Cute art pass.** Final illustrations, app icon, menu panel design, onboarding art | It all looks adorable |
| 12 | **Release.** Signing, notarisation, Sparkle updates, website or download page | A downloadable app |

**Riskiest parts, done early:** step 3 (flush corners and hidden parts) and step 7 (catching clicks
only over snow). If either is harder than expected, we find out before the fun features are built on top.

---

## 7. Testing

- **Unit tests (SnowCore):** coordinate conversion, visible-edge pieces when windows overlap,
  corner shape (snow height is exactly 0 at the window edge), settling, column add/remove.
- **Manual checklist for each macOS version (14, 15, 26):**
  - snow sits flush on corners of: Finder, Safari, Xcode, a toolbar window, a plain window
  - drag, resize, minimise, close, full-screen, and switching Spaces
  - Dock at the bottom, left and right, auto-hide on and off, magnification on
  - two monitors with different scaling, and unplugging one
  - Play mode: clicks on empty areas still reach apps underneath
- **Performance:** Instruments Time Profiler and Energy Log at default and max snow.

---

## 8. Open questions

1. App name: keep **Starlight**?
2. Free, paid, or pay-what-you-want?
3. Sounds (soft crunch, sleigh bells) in version 1, or later?
