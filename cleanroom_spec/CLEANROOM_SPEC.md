# Cleanroom Game Design Specification — Screw Jam Apex: Bolt Master

## 1. Cleanroom Declaration
This specification defines an **100% original** screw-sorting and layered-plate physics puzzle game inspired by the popular mobile *Screw Pin / Bolt Jam* genre.
- **Zero decompiled code, zero extracted textures, zero copied level layouts, zero third-party trademarks.**
- All visuals, geometry, physics behaviors, procedural sound effects, UI styles, and 30 level blueprints are authored cleanly from first principles.

## 2. Core Gameplay Loop
1. **Board Setup:** A stack of overlapping colored plates (layers `0` through `4`) is pinned to a recessed industrial workshop board by metallic color-coded screws.
2. **Solvability Invariant:** Every color present on the board has a total screw count strictly divisible by `3` (`count % 3 == 0`). Each group of 3 corresponds to exactly one Color Toolbox in the level queue.
3. **Occlusion Rule (Point-in-Polygon Layer Test):**
   - A screw belongs to a single `base_plate` (and optionally pins overlapping plates below it).
   - A screw is **Accessible** if and only if no *active (un-dropped)* plate on a strictly higher layer (`plate.layer > screw.layer`) covers the screw's world coordinate `(x, y)` within the screw head's clearance radius.
   - Tapping a blocked screw triggers a crisp horizontal shake, red lock halo, and muted metallic thud.
4. **Screw Extraction & Routing:**
   - Tapping an accessible screw detaches it from its plate, plays a metallic unscrew spin + ratchet sound, and routes it:
     - **Direct Toolbox Match:** If any unlocked active Toolbox at the top matches `screw.color` and has `< 3` screws, the screw arcs directly into that slot.
     - **Buffer Dock Fallback:** Otherwise, if an open Buffer Dock hole exists (5 default, expandable to 7), the screw arcs into the first open hole.
5. **Plate Physics Detachment:**
   - **2+ screws remaining:** Plate stays locked in place.
   - **1 screw remaining:** Plate can subtly tilt/pendulum-swing around its single remaining bolt pivot.
   - **0 screws remaining:** Plate detaches cleanly, receives downward gravity + slight angular torque, spawns metallic/glass sparks, plays a drop clink, and exits the playfield—immediately uncovering screws underneath!
6. **Toolbox Completion & Chain Auto-Fill:**
   - When an active toolbox reaches `3/3` screws, it seals shut with a celebratory chime, awards `+15` coins + combo bonus, slides out, and spawns the next color toolbox from the queue.
   - **Auto-Chain:** The moment a new toolbox arrives, any matching screws sitting in the Buffer Dock automatically launch into the new toolbox slots.
7. **Win / Fail States:**
   - **Victory:** All toolboxes in the queue are completed (`remaining_screws == 0`). Awards level completion coins (`50 + level * 5`), updates persistent save, offers `2x Coins` Rewarded Ad option.
   - **Out of Space (Fail):** All Buffer Dock holes are full AND no active toolbox can accept any screw sitting in the dock. Offers **Revive (+1 Hole / Clear 2 Screws via Coins or Rewarded Ad)** or **Retry**.

## 3. Boosters (4 Tactile Tools)
| Booster | Cost (Coins) | Effect |
| :--- | :--- | :--- |
| **Drill (+1 Hole)** | 80 | Adds 1 extra Buffer Dock hole (max 7 holes per level). |
| **Magnet** | 120 | Pulls up to 3 matching accessible/dock screws directly into the primary active toolbox to seal it immediately. |
| **Hammer** | 100 | Activates target mode: tap any plate on the board to shatter it into shards, freeing blocked screws beneath without losing those screws. |
| **Clear Dock** | 90 | Resolves/clears up to 2 mismatched screws from the Buffer Dock by temporarily stashing or magnet-matching them to keep the player alive. |

## 4. Progression Curve (30 Levels, 5 Chapters)
- **Chapter 1 (Lv 1–6) — Workshop Basics:** 2 layers, 3–4 colors, 12–18 screws, 4–6 plates. Teaches matching, buffer dock, and plate drops.
- **Chapter 2 (Lv 7–12) — Glass Factory:** 3 layers, 4–5 colors, 18–24 screws, 6–9 plates. Introduces translucent acrylic plates and tighter overlaps.
- **Chapter 3 (Lv 13–18) — Neon Foundry:** 3–4 layers, 5–6 colors, 24–30 screws, 8–11 plates. Angled plates and cross-bars.
- **Chapter 4 (Lv 19–24) — Titan Vault:** 4 layers, 6–7 colors, 27–36 screws, 10–13 plates. Heavy armor shapes and deep occlusion chains.
- **Chapter 5 (Lv 25–30) — Apex Master:** 5 layers, 7–8 colors, 33–45 screws, 12–16 plates. Dense interlocking precision puzzles.

## 5. Quality & Verification Gates
- **Solvability Audit:** Every generated level passes `total_screws % 3 == 0` and `len(toolbox_queue) * 3 == total_screws`.
- **Zero-Crash Headless Check:** Godot 4 headless smoke test verifies all 30 levels, save/load, and procedural audio synthesis with `0` script errors.
- **Mobile Ergonomics:** Portrait `720x1280` responsive layout, touch targets `>= 52px`, 60 FPS Compatibility renderer, offline-first play.
