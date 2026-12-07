# Screw Jam Apex: Bolt Master

**Original Cleanroom Screw Pin & Layered Plates Physics Puzzle Game** by **SK Game Studio**.

Built from scratch using Cleanroom design principles (0% copied code or copyrighted assets, 100% MIT licensed and Play Store commercial-safe). Includes BOTH:
1. **`godot_project/`** — Complete native **Godot 4** Android mobile game (Portrait 720x1280, OpenGL3 Compatibility renderer, procedural 2.5D metallic/glass/timber shaders & drawing, synthesized PCM audio, 30 progressive levels, 4 boosters, workshop theme shop, persistent save, and AdManager monetization hooks).
2. **`docs/index.html`** — Instant mobile-playable **HTML5 Canvas + WebAudio Edition** (same 30 levels, physics plates, boosters, themes, and sound effects) ready for **GitHub Pages** so you can play immediately on any Android phone.
3. **`cleanroom_spec/`** — Structured **Craft Anything Cleanroom Specification** (`CLEANROOM_SPEC.md`, `mechanics.json`, `economy_monetization.json`, and `craft_anything_verify.sh`).

---

## Key Features

- **30 Progressive Levels across 5 Chapters:**
  1. *Workshop Basics* (Lv 1–6) — Warm timber & brushed steel plates, 2 layers, 3–4 colors.
  2. *Glass Factory* (Lv 7–12) — Translucent tinted acrylic plates, 3 layers, 5 colors.
  3. *Neon Foundry* (Lv 13–18) — Interlocking bars & brackets, 3–4 layers, 6 colors.
  4. *Titan Vault* (Lv 19–24) — Heavy multi-bolt armor plates, 4 layers, 7 colors.
  5. *Apex Master* (Lv 25–30) — Dense 5-layer structures, 8 colors, high-combo chains.
- **Tactile Layer Occlusion & Real 2D Physics:**
  - Screws blocked by overlapping upper plates cannot be tapped (gives tactile shake + visual lock ring).
  - Removing all but 1 screw allows plates to swing dynamically on the remaining pivot bolt.
  - Removing the last screw drops the plate with gravity, spin, metallic clank, and spark particles.
- **3-Slot Color Toolboxes + Buffer Dock Auto-Chain:**
  - Matching screws spin out and fly into active 3-slot color toolboxes.
  - Non-matching screws rest in the 5-slot Buffer Dock (expandable up to 7 slots).
  - When a toolbox fills and seals, the next color box slides in and **automatically pulls matching screws** from the Buffer Dock.
- **4 Working Boosters:**
  - **Drill (+1 Hole):** Unlocks an extra temporary buffer hole.
  - **Magnet:** Auto-pulls matching screws to fill an active toolbox.
  - **Hammer:** Tap any plate to shatter it into shards and free blocked bolts underneath.
  - **Clear Dock:** Moves stuck buffer screws back or resolves matching slots cleanly.
- **Full Mobile Game Shell (Anti-Demo):**
  - Animated Home Screen, 30-Level Map, Daily Reward Streak, 4 Unlockable Workshop Themes (*Carbon Forge*, *Oak Workshop*, *Neon Foundry*, *Royal Blueprint*), Settings (SFX / Haptics), Persistent Save, and Unity Ads / AdMob placeholder hooks.

---

## Quick Play on Your Phone (GitHub Pages — 30 Seconds)

1. Open this repository on GitHub → **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** = `Deploy from a branch`, **Branch** = `main`, **Folder** = `/docs`, and click **Save**.
3. Open `https://pocketagent98-ai.github.io/screw-jam-apex/` on your smartphone to play all 30 levels instantly.

---

## Build Native Android APK (GitHub Actions)

1. Copy `workflows_templates/build_android_apk.yml` to `.github/workflows/build_android_apk.yml` (via GitHub Web UI: *Add file → Create new file*).
2. Go to **Actions → Build Screw Jam Apex Android APK → Run workflow**.
3. Download the compiled `screw-jam-apex-android.apk` directly from the workflow artifacts and install on Android.

---

## Repository Layout

```text
screw-jam-apex/
├── LICENSE
├── README.md
├── cleanroom_spec/
│   ├── CLEANROOM_SPEC.md
│   ├── mechanics.json
│   ├── economy_monetization.json
│   └── craft_anything_verify.sh
├── docs/
│   └── index.html                  # Playable Mobile Web Edition (GitHub Pages)
├── godot_project/
│   ├── project.godot
│   ├── export_presets.cfg
│   ├── icon.svg
│   ├── scenes/Main.tscn
│   ├── scripts/autoload/           # GameData.gd, AudioSynth.gd, AdManager.gd
│   ├── scripts/core/               # LevelGenerator.gd, PlateBody.gd, ScrewPin.gd, BoardController.gd
│   ├── scripts/ui/                 # MainController.gd
│   └── tests/test_smoke.gd         # Headless Godot 4 verification test
└── workflows_templates/
    └── build_android_apk.yml       # Godot 4 Android APK + Headless QA CI
```
