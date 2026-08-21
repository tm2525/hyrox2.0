# Hyrox Forge

Race-specific Hyrox training generator. One self-contained HTML file — no dependencies, no build step, fully offline.

**Train tab** — 9 session types built on the 8 official race stations: Full Race Simulation, Half Simulation, Compromised Running, Station Strength, Engine Intervals, VO₂ Max Intervals, Wall Ball + Burpee Capacity, Race-Pace Bricks, Weakness Doubles. Pick a type or let it rotate. Equipment substitutions included for every station.

**Strength tab** — 5 gym methodologies (Max Strength, Power/Plyo, Muscular Endurance, French Contrast, Hypertrophy) with barbell/dumbbell/both equipment modes and an explosive-movements toggle.

**VO₂ tab** — 9 VO₂max protocols across run, bike, row, SkiErg, and mixed modalities, with progression cues and red-zone time tracking.

**Focus tab** — target 1–3 specific muscle groups (quads, glutes, hamstrings, back, chest, shoulders, arms, core, calves) with compound-first sessions and race-relevance context.

**Metcon tab** — full-body ballistic conditioning (burpees, thrusters, devil presses, man makers) across 8 scoreable formats: AMRAP, rounds-for-time, EMOM, Death By, chippers, Tabata mash-ups, ladders, and complexes — with barbell/dumbbell/bodyweight equipment modes and two-part sessions at longer durations.

**Log tab** — Race HQ (race-day countdown + predicted finish from your logged bests), station time trends, and every completed session is fingerprinted and permanently retired: the generator never repeats a banked workout. Progress meter tracks a 156-session (6-month) block, with weekly counts, session-mix breakdown, and JSON export/import backup.

Sessions run 45–120 minutes. Data lives in your browser's localStorage per device/URL — use Export/Import to transfer.

## Deploy on GitHub Pages

1. Push or upload this folder's contents to a repository
2. **Settings → Pages → Source → "Deploy from a branch"** → `main` / `(root)` → Save
3. Live at `https://<username>.github.io/<repo-name>/` within a couple of minutes

Or just open `index.html` locally — it works from a file, offline, anywhere.
