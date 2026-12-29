# IRONFORM — Handoff v20

## App Overview
Single-file PWA. React (UMD/Babel, no build step), Firebase Auth + Firestore. Mobile-first (iOS home screen PWA). **Production file: `redesign.html`.**

**Deployed version:** the redesign (deployed 2026-12-28). No version string is set in the file yet.
**Legacy:** `index.html` is the pre-redesign 2.11.x UI. Do not make new changes there.
**Firebase project:** `trainerdata-c5e64` — credentials hardcoded. Keep private.

> The redesign is the end product and the only target for development. References to 2.11.x below are history.

---

## Working Style
- Targeted `str_replace` for narrow changes; confirm scope before non-trivial work
- User deploys `redesign.html`; comfortable with short manual edits
- Edit deliveries: find/replace pairs with original-file line numbers, ordered bottom to top so numbers don't shift
- Find and replace blocks contain whole lines only, covering exactly the stated line range (copy/paste by line)
- Before sending, apply edits by line number to a scratch copy and confirm it parses; print only pass or fail, plus a short error on fail
- Don't send the full source file (context window)
- Post-commit checks only when Josh asks

---

## Design System (redesign)
- Font: Zilla Slab (400/500), Georgia fallback
- Tokens (`:root`): `--bg #F5F0E8`, `--surface #EDE5D4`, `--surface-press #DDD2BA`, `--line #D9CFB8`, `--ink #2B1D12`, `--muted #6B5A48`, `--ring #C9BFA6`, `--ok #2D5A3D`, `--band #F0A04B` (orange header band), `--band-btn`, `--band-track`
- Every screen opens with an orange `.band` header; bottom `TabBar` (Train / Goals / History / Profile) on tabbed screens; `.pin` bottom-pinned primary button on flow screens
- Common classes: `.btn btn-pri/btn-sec`, `.sq` (square icon button), `.rw` (row), `.in` (input), `.seg`/`.chip`, `.sheet` (bottom sheet), `.dialog` (centered), `.disp` (rest countdown, 72px)

---

## Screens
`home` → `preset_preview` → `workout` → `summary`
Also: `custom_builder`, `goals`, `history`, `profile`, `exercise_db`.
**Removed in redesign:** `food_log`.

All sheets/dialogs are driven by a single `modal` string: `dumbbell`, `addEx`, `create`, `goal`, `editor`, `addTpl`, `exDef`, `delWorkout`, `quit`, `more`, `swap`, `equip`, `note`, `bonus`. The rest-timer dialog is separate (driven by `restTimer`).

---

## Architecture

### Key State
| State | Purpose |
|---|---|
| `activeWorkout` | `{ date, exercises, setRepsMap, intensityMode, templateLabel, templateId }` |
| `completedSets` | `{ "${exId}_${setIdx}": true }` |
| `perSetData` | `{ "${exId}_${setIdx}": { weight, reps } }` |
| `selSet` | `{ id, i }` of the set selected for weight editing; `null` = next unfinished set. Reset on set toggle and launch |
| `skippedExIds` | `Set<exId>` — reset on launch/cancel |
| `bonusExIds` | Exercises added by the bonus prompt; reset on launch. Not part of the "Keep these?" prompt |
| `deferredExIds` | "come back later" queue |
| `midWorkoutAddedExIds` | Exercises added after launch (and preview extras not already in `templateExtras`); drives the "Keep these?" prompt |
| `modal` | String key of the open sheet/dialog (see Screens) |
| `intensityMode` | Preview/builder mode key. Default `"building"` |
| `previewSets` / `previewReps` | Preview/builder set and rep counts. Defaults 3 / 10 |
| `previewOrder` | Manual/reversed exercise order on preview; `null` = default order. Reset on `openTemplate` |
| `restTimerDuration` | Default 45s; adjustable in 15s steps on preview/builder |
| `restTimer` | Countdown value (null = no dialog; 0 = "Go" state) |
| `builtinOverrides` | `{ [exId]: {...} }` from `profile.builtinExOverrides` |
| `isFinishingRef` | `useRef(false)` — guards double-call of `finishWorkoutWithState` |
| `measurements` / `newMeasurement` | Body measurements (belly, arms) |
| `progressEx` | Selected exercise ID on History → Progress. Empty string falls back to first exercise with history |
| `addCtx` | `"preview"` / `"workout"` / `"builder"` — where the Add Exercise sheet adds to |

### Key Functions
- **`computeWeightForEx(exId, def, iMode)`** — if `iMode` has a `pct` and the exercise is lbs and not assisted and a 1RM exists: `round(1RM × pct / 2.5) × 2.5` via `roundForEquip`, floor 5. Otherwise history progression (`safeProgressWeight`), otherwise `defaultWeight`. `iMode` optional; omitted = history/default only.
- **`buildExerciseList(ids, sets, reps, iMode)`** — passes mode through to `computeWeightForEx`.
- **`applyMode(k)`** — sets `intensityMode`; for non-Custom modes also sets preview sets/reps/rest from the mode. Custom leaves them untouched.
- **`getEffective1RM`** — fresh stored (≤15d) → Epley → expired stored
- **`calcEpley1RM`** — best `weight × (1 + reps/30)` from the most recent non-skipped workout with that exercise
- **`safeProgressWeight(current, goal, weeksSince, unit)`** — per-week cap; units: `lbs:10, reps:2, secs:15`
- **`launchWorkout(tmpl, extras, removed, sets, reps, orderedIds, iMode)`** — builds list, injects one random `CORE_EX_IDS` entry (not for dumbbell templates). If the pick is `cable_ab_twist`, `pallof_press` is also added. Default mode `"building"`.
- **`launchCustomWorkout`** — builds from `customExIds` with `previewSets/Reps` and current `intensityMode`
- **`launchDumbbellWorkout(tmplId)`** — fixed 3×10, 60s rest, no core injection, no preset preview. Weights = `computeWeightForEx` (no mode) rounded to nearest 5, floor 5. Stored `intensityMode:"grind"` (legacy label; not a key in `INTENSITY_MODES`).
- **`flipOrder`** (preview) — reverses the order of all non-Legs/non-Core exercises; Legs and Core exercises stay pinned at the end in their current relative order. Applies to the current list including manual reordering; tapping again reverses back. Session-only (stored in `previewOrder`).
- **`finishWorkoutWithState`** — builds record, stamps `skipped:true`, detects PRs and matched goals; guarded by `isFinishingRef`. Bonus exercises with no completed sets are not saved. Saved `ex.weight` = heaviest completed set (lightest for assisted), via `topWeight`
- **`toggleSet`** — mark/unmark; on exercise completion auto-advances via `findNext` (150ms), else starts rest timer; auto-finishes when all sets done
- **`wrapUp(cs, skipped)`** — runs when every exercise is done or skipped (from `toggleSet`, `skipCurrent`, and the pinned Finish button). Opens the `bonus` dialog if candidates remain; otherwise auto-finishes only if all sets are done
- **`bonusCandidates`** — exercises not already in the workout. Push/Pull/Legs use `BONUS_POOLS`; dumbbell days use the same split's pool filtered to dumbbell; Custom uses the workout's categories, excluding Core
- **`addBonus`** — appends a random candidate with the first exercise's sets/reps and jumps to it
- **`adjustSetWeight(exId, setIdx, delta)`** — applies the delta to that set and carries it to later unfinished sets; on a completed set, changes only that set. Writes `perSetData` only
- **`addExToActiveWorkout`**, **`addSet`** (new set inherits the last set's weight), **`removeSet`**, **`swapExercise`** (migrates `completedSets`/`perSetData` keys; drops weights on unfinished sets), **`deferCurrent`**, **`skipCurrent`**
- **`addExToActiveWorkout` / `swapExercise`** compute weight with `activeWorkout.intensityMode`
- **`calcPlates(perSide)`** — greedy plates [45, 25, 10, 5, 2.5]; float-safe
- **`findNext(exs, cs, from, deferred, skipped)`** — next incomplete exercise, preferring non-deferred ahead of current, then wrapping

### Firebase Collections
`users/{uid}` — profile, templateExtras, builtinExOverrides
`users/{uid}/workouts/{id}` — date, exercises w/ setData, intensityMode, templateLabel
`users/{uid}/customExercises/{fid}`
`users/{uid}/liftGoals/{id}` — exId, targetWeight
`users/{uid}/oneRepMaxes/{exId}` — weight, updatedAt
`users/{uid}/measurements/{id}` — date, belly, arms (inches; either may be null)
`users/{uid}/foodEntries/{id}` — description, quantity, unit, timestamp. **Collection and `fb.*FoodEntry` helpers still exist but the redesign has no UI for them.**

### Components / Primitives
`App` (monolithic; all screens are returned from it — no nested component definitions, so inputs keep focus), `Sheet`, `Dialog`, `Nav`, `HBtn`, `TabBar`, `Seg`, `Chips`, `Field`, `Row`, `Step`, `Controls` (intensity picker + sets/reps/rest steppers), `ExSelect`, `ExerciseForm`, `WeightInput`, `Icon`, `Chart`, `Calendar`.
**Replaced from 2.11.1:** `MiniChart`→`Chart`, `CalendarView`→`Calendar`, `NavBar`→`TabBar`, `Stepper`→`Step`, `IntensityModePicker`→`Controls`, `Modal`/`ModalStrict`/`MidWorkoutAddModal`→`Sheet`/`Dialog`. `Confetti` dropped.

---

## Exercise System
- 65 built-ins across Chest/Back/Legs/Shoulders/Arms/Core + custom exercises in Firestore
- `allExercises` = `BUILTIN_EXERCISES` + `builtinOverrides` + `customExs` (merged at render)
- Equipment types: `barbell`, `dumbbell`, `cable`, `assisted`, `machine`, `bodyweight`
- `getBigInc` (large weight button): barbell 2.5, assisted 2.5, **cable 2.5 (was 5)**, dumbbell 5; machine/bodyweight use `ex.increment`
- **Assisted logic is inverted** — lower weight = PR/progress. Applied in `computeWeightForEx`, `finishWorkoutWithState`, summary, and goal checks.
- **`unit:"secs"`** — Plank. Stores duration in the `reps` field; excluded from volume. `safeProgressWeight` caps at 15s/week.
- **`CORE_EX_IDS`** — `cable_ab_twist`, `decline_reverse_crunch`, `crunch_machine`, `cable_crunch`, `plank`, `decline_situp`. One random pick is appended to every non-dumbbell template workout at launch (not shown on preview — known limitation). **`hanging_leg_lift` removed from the rotation** but kept in `BUILTIN_EXERCISES` so history resolves; it can still be added manually.
- **Pallof pairing** — `pallof_press` (Core, cable, 15 lb default) is not in the random pool. It is added whenever the random pick is `cable_ab_twist`.

### Added this session
- `decline_reverse_crunch` — Decline Reverse Crunch, Core, bodyweight reps
- `pallof_press` — Pallof Press, Core, cable, 15 lb, increment 5

### Added for bonus pools
`push_up`, `arnold_press`, `front_raise`, `skull_crusher`, `oh_tricep_ext`, `straight_arm_pulldown`, `reverse_fly`, `incline_db_curl`, `ez_bar_curl`, `lunges`, `goblet_squat`, `bulgarian_split_squat`, `hip_thrust`. Skull Crusher and EZ Bar Curl use a 25 lb bar.

### Built-in Exercises of Note
- **Plank** — Core, bodyweight, `unit:"secs"`, default 30s
- **Pull-Up** — Back, bodyweight, reps
- **Pull-Up (Assisted)** — Back, assisted, lbs (inverted logic)
- **Incline Press** (`incline_db_press`) — Chest, barbell
- **One Arm Cable Curl** (`one_arm_curl`) — Arms, cable. Josh's actual curl is split-stance, arm behind body.

### Dumbbell-Only Exercises
Flagged `equipmentType:"dumbbell"`, used in dumbbell templates, visible in the exercise DB.

| ID | Name |
|---|---|
| `db_chest_press` | DB Chest Press |
| `db_incline_press` | DB Incline Press |
| `db_fly` | DB Fly |
| `db_tricep_kick` | DB Tricep Kickback |
| `db_pullover` | DB Pullover |
| `db_bent_row` | DB Bent-Over Row |
| `db_single_arm_row` | DB Single Arm Row |
| `db_concentration` | DB Concentration Curl |

Reused existing dumbbell exercises: `lateral_raise`, `oh_db_press`, `hammer_curl`, `assisted_dip`.

---

## Workout Templates
Regular templates (home screen; get core injection):
- `push` — Push Day: `bench`, `incline_db_press`, `machine_fly`, `lateral_raise`, `oh_db_press`, `tricep_rope`, `assisted_dip`, `trap_bar_deadlift`, `calf_raise`
- `pull` — Pull Day: `lat_pulldown`, `seated_cable_row`, `single_arm_row`, `preacher_curl`, `one_arm_curl`, `hammer_curl`, `leg_curl`, `leg_extension`
- `legs` — Leg Day: `squat`, `rdl`, `leg_press`, `calf_raise`, `glute_drive`, `hip_adduction`, `leg_curl`

Pull Day changes this session: `rope_hammer_curl` → `one_arm_curl`; `hammer_curl` added as the biceps finisher; dead reference `cable_bar_curl` (never defined, silently dropped) removed. Past `rope_hammer_curl` history is untouched.

Dumbbell templates (`dumbbell:true` — excluded from home list and core injection; launched from the "Dumbbell" row → sheet):
- `db_push` — `db_chest_press`, `db_incline_press`, `db_fly`, `lateral_raise`, `oh_db_press`, `db_tricep_kick`, `assisted_dip`
- `db_pull` — `db_pullover`, `db_bent_row`, `db_single_arm_row`, `db_concentration`, `hammer_curl`

**Home layout:** Push and Pull are large buttons in the orange band; Legs, Dumbbell, Custom are rows under "Other sessions"; "Log past workout" button at the bottom.

---

## Intensity Modes (restored this session)
| Mode | % 1RM | Sets | Reps | Rest |
|---|---|---|---|---|
| Recovery | 65% | 4 | 5 | 30s |
| Building (default) | 75% | 3 | 10 | 45s |
| Pushing | 90% | 2 | 2 | 60s |
| Custom | — | user (default 3) | user (default 10) | user (default 60s) |

- Selected on the preview and custom-builder screens via `Controls`; sets/reps/rest steppers adjust from there. Selecting Custom keeps the current stepper values; selecting any other mode overwrites them.
- Weight comes from 1RM × pct when a 1RM (stored, ≤15d, or Epley from history) exists, for lbs non-assisted exercises. Otherwise history progression, otherwise default. Custom has no pct.
- Dumbbell workouts bypass modes entirely (fixed 3×10, 60s). Stored as `intensityMode:"grind"`.
- The redesign had briefly used Iron/Forge/Grind (5×5/4×7/3×10); that system is gone. Old workout records may carry `"iron"`, `"forge"`, `"grind"`, or the old mode names; nothing looks these up.

---

## Preview Screen
- Intensity `Controls`, exercise list with up/down reorder and Remove, **Reverse** button (see `flipOrder`) beside **Add exercise**
- Preview weights use the selected mode
- Removing a saved template extra also removes it from `profile.templateExtras`
- `allIds` merges `previewOrder` with any exercises added after the order was set (fixed this session — previously exercises added after a reorder were hidden)

## Workout Screen
- Header: Previous / template label + "n of N" / Quit; workout progress bar fills left to right
- Weight control row: `[−big] [−.25] value [+.25] [+big]`, acting on the selected set (labelled "set N", underlined). Tap any set's weight to select it. Big step = `bigIncrement` per equipment. Weight value is an editable input (`WeightInput`).
- Exercise name: Clickable URL to YouTube with exercise name in search with "proper form" appended
- Barbell: per-side weight and plate list for the selected set
- History line under the exercise name: `Last time W × R · Best B · First F`. Last = first set of the most recent logged session; Best = max weight across all logged sessions (for assisted exercises this is still the max, i.e. the worst session — deliberately left as is); First = first set's weight of the earliest non-skipped session, shown only when there are 2+ non-skipped sessions. "First time" if no history. Computed in the workout-screen history loop (`last`, `pb`, `first`, `n`).
- Sets are logged by tapping the circle/label (`set-l` button) on any row; tapping a completed set un-completes it. **The "Complete set" button was removed.** The bottom pinned button appears only when the current exercise has no sets left, as "Next exercise" (or "Finish workout" when nothing remains).
- **More** sheet: Come back later, Skip exercise, Add set, Remove last set, Add exercise, Swap exercise, Change equipment, Set a goal, Add note, Finish workout
- **Rest dialog:** 72px countdown / "Go"; progress bar fills left to right as time elapses; shows next set and weight
- **Bonus dialog:** "Still got gas in the tank?" with **One more** / **I'm done**, shown in place of the final rest timer. Repeats after each bonus exercise until "I'm done" or the pool runs out. Finishing from More skips it

## Summary Screen
Stats (exercises, sets done, PRs, volume), "Keep these?" row to add mid-workout additions to the template, goals reached, exercise list with PR marks.

---

## Profile
Training goal (strength / muscle growth / endurance / maintain), body measurements (belly, arms, last 8 shown), one-rep maxes (Bench, Squat, Lat Pull Down editable; others via Epley), custom exercises, Exercise database link, Export data (JSON: exercises, workouts, goals, 1RMs, measurements), sign out.

## History
Tabs: Log, Calendar, Progress. (Food Log tab removed.) Log supports edit and delete of past workouts and logging a past workout.

## Progress Tab
Charts logged weight over time for one exercise at a time.
- Exercise `<select>` grouped by category; only exercises with at least one logged workout.
- **Excluded for now:** `equipmentType:"assisted"` and `unit:"secs"`.
- Stats: Latest, Best, Change. Session count under the chart.
- Data: `getLiftHistory(exId)`. `Chart` x-axis spans first logged date to today.

---

## Food Log (removed from UI in redesign)
The 2.11.x Food Log (home button, `food_log` screen, History tab) is not in the redesign. `fb.getFoodEntries/addFoodEntry/deleteFoodEntry` and the `foodEntries` collection remain, unused. Existing entries are still in Firestore. Decide whether to restore it or delete the dead helpers.

---

## Quirks & Gotchas
- **No build step** — single `<script type="text/babel">`, no imports.
- **Barbell plate breakdown** assumes a 45 lb bar default (per-exercise `barbellWeight`) and plates 45/25/10/5/2.5. Fractions from the .25 buttons are ignored in the plate list.
- **`defaultWeight` is a seed, not a floor** — except in the %1RM path, which floors at 5.
- **Dumbbell template `dumbbell:true` flag** — excludes from home list and core injection. Don't remove it.
- **Core injection is not shown on the preview** (known limitation), including the Pallof pairing.
- **Pre-workout extras → post-workout prompt** — `launchWorkout` seeds `midWorkoutAddedExIds` with extras not already in `templateExtras`.
- **1RM UI** on Profile covers Bench, Squat, Lat Pull Down only. `getEffective1RM` also uses Epley for any exercise with history, so %1RM weights apply to all lbs non-assisted exercises.
- **Goal progress for assisted exercises** — inverted pct: `goal.targetWeight / current`.
- **Intensity modes switch overwrites steppers** — except Custom.
- **`has-pin` padding** remains on the workout screen when the pinned button is hidden (extra blank space at the bottom).
- Stored weights can now be quarter-pound values (e.g. 132.25) from the .25 buttons; `num()` displays up to 2 decimals.
- **Ramped sets** — "Last time" shows the first set's weight and reps; PRs, goals and next-session progression use the saved top-set weight. Editing a past workout applies the same top-set rule.
- **Dumbbell weights logged before the ÷3 fix** may be too low; correct once by hand during a workout. Never-logged exercises now start at their full default
- **Bonus pools** — Legs includes `squat` and `rdl`, which only come up if removed on the preview. Dumbbell days have small pools

---

## Known Issues
1. **Dead code** — unused `fb.*FoodEntry` helpers and `mainTmpls` in the home block.
2. *Resolved by redesign:* completed sets being overwritten by the old global weight adjuster; barbell input not clearing to empty (draft stored as string; verify on device) and the inline goal input dismissing the iOS keyboard (goal is now a sheet; no nested components).

---

## Dead Ends
- **Rest timer audio/haptics** — iOS Safari requires AudioContext in synchronous user-gesture call stack; `setInterval` ticks don't qualify. `navigator.vibrate` not on iOS. Only fix: native wrapper (incompatible with single-file format).

---

## Future Features
- Best on the workout history line uses max for every exercise; make it min for assisted exercises (lower = better)
- Progress tab: support assisted exercises (inverted: lower = progress) and Plank (secs)
- Show the random core exercise (and Pallof pairing) on the preset preview
- Goal achievement → prompt for new goal
- Cardio exercise type (duration logging)
- Plateau detection
- Media Session API for rest timer controls
- Food log: restore UI and/or calorie tracking (decide; see Food Log section)

---

## How to Resume
> "I'm continuing work on a fitness app called IRONFORM. The handoff doc and current source are attached. Please read both before we proceed."
