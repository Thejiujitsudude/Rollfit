# Roll Fit (file: roll-strong) — Project Brief for Claude Code

Grappler (BJJ) strength training web app. Single self-contained `index.html` (~2,400 lines: inline CSS + JS). No backend. Mobile-first, tested on iPhone Safari.

## Product direction (decided)
- **v1 (now): Roll Fit is a ready-made program that helps grapplers build strength and muscle for the mats.** Keep it simple: no plan import, no heavy customization yet.
- Pitch: "Build strength and muscle for the mats."
- **Later (not v1):** program customized to the user's needs/goals, and bring-your-own exercises (keep your own or accept a grappler swap with a reason).
- **No automatic mat-schedule planning** (owner decision). A daily "Jiu-jitsu today" switch, plus an **optional** BJJ-days picker that only drives a heavy-day warning. No days picked = no warning and no prompt.
- **FEATURE FREEZE (MVP testing).** No new features until testers (incl. Robert) say the core app is solid. Only fix bugs and confusing UX reported by testers.
- **Workout-depth plan:** see `docs/program-framework.md` (own-words principles; never copy a paid program's workouts or use a coach's name).
- **Freeze exceptions (owner-approved):** BJJ-aware auto-adjust, two-way autoregulation and a post-test deload week (built one at a time); injury rebuild (Mat Strong gap #5); Neck + Arms exercises in the library AND in the program days (`ARM()` / `NECK()` helpers in `getProgDaysRaw`, 2 sets each; arms 2–3×/week, neck 2×/week; not in week 9 test week). Other gaps from the Mat Strong comparison (roll logging, comp-date taper, focus areas, conditioning, time budget, timers, saved gyms, belt theme, full offline) are NOT approved yet.
- **Parked for after testing:** goal picker (Strength / Muscle / Conditioning, any combination) replacing the Focus tracks, with Bodyweight as an on/off switch. Conditioning stays out until then.

## Owner preferences
- Has ADHD: answer first, short bullets, bold key terms, micro-steps, one question at a time.
- Direct, no hype. Show exact code changes.

## Hard rules (do not break)
These apply to **Roll Fit's own program and its suggestions**. Exercises a user keeps from their own plan are allowed even if they break these (e.g. curls); the app may offer a swap but never forces it.

- **Session order:** Dynamic warmup → primary compound → accessories → arms → carry/grip → neck → **Face Pull ALWAYS last**.
- **Performance, not bodybuilding.** Movement patterns (hinge, squat, push, pull, carry, anti-rotation). **Exception (owner decision):** direct arm work (biceps / triceps: Hammer Curl, Towel Curl, Close-Grip Bench, Overhead Triceps Extension…) is allowed because it resists armbars, finishes chokes and builds frames. Neck work is allowed too.
- **Core = Hanging Leg Raise family, Pallof Press family, planks (front + side) and Shoulder Taps.** No crunches or dead bugs. Planks/side planks are timed holds (`HOLD_SECS`, logged in seconds).
- **1RMs tracked for 3 primary lifts only:** Trap Bar Deadlift, Zercher Squat, Dumbbell Bench Press. Everything else is RIR/rep based.
- **Every program returns exactly 7 days** (week math is `Math.floor(dayIdx/7)+1`).
- **iOS Safari safe:** no `ctx.roundRect` (use `rrect()`), canvas draws inside double `requestAnimationFrame`.
- **Conditioning is intentionally NOT in the app yet.**

## Persistence
- `localStorage` key **`rs5`**, whole `S` object as JSON. `save()` / `load()` wrapped in try/catch.
- Data is per-device AND per-URL. **Changing the hosting URL wipes users' data.** Keep one permanent URL.
- **Cloud backup (Supabase):** optional email/password account (`ov-account`). Local-first: `save()` stamps `S._ts`, writes localStorage (`saveLocal()`), then debounced `pushState()` upserts the whole `S` into `public.user_state` (`user_id`, `state jsonb`, `updated_at`; RLS = own row only). `pullAndMerge()` on sign-in and on launch (`sbBoot()`): newer `_ts` wins. Once signed in, a URL/domain change no longer loses data.
- supabase-js loads from jsDelivr with `defer`; if it fails, the app still works offline and sign-in shows "Can't reach the server". Project URL + publishable key are in `SB_URL` / `SB_KEY` (never put the secret key in the app).

## State object `S` (key fields)
onboarded, name, daysPerWeek (2–5), track, belt, stripes, xp, dayIdx, orms{}, prs{}, workouts[], pctBump{}, dpState{}, readinessLog{}, fatigueLog[], bjjLog[], bjjDays[], lastLogin, startDate

## Program engine
- `getProgDaysRaw()` — hardcoded days per daysPerWeek (2/3/4/5), plus week 9 test week.
- `getProgDays()` — wrapper that applies: weekly volume waves (`AV` table via `AV_KEY`), goal-track volume (`TRACKS.volMult`), Minimal Equipment swaps (`MINIMAL_SWAPS` with scale factors).
- `P()` (inside getProgDaysRaw) — builds primary lifts from `TBD` / `ZSQ` / `DBB` weekly tables; applies track `pctAdj`.
- **9-week block:** wk1–2 accumulation, wk3–5 intensification, **wk6 deload**, wk7–8 rebuild, **wk9 test**. Test result becomes next block's 1RM.
- **Block lifecycle:** `dayIdx` 0-62 = weeks 1-9. At 63 `blockDone()` is true: nothing is scheduled, `openBlockDone()` shows editable 1RMs (higher of week 9 test via `testedORM()` and current). `acceptBlock()` saves them, clears `pctBump`, sets `S.deload` and `dayIdx=63`. **Week 10 = post-test deload** (dayIdx 63-69, `wk()===10`): same exercises, sets halved, 1 top set 70% × 8 with no back-offs, accessories ~85% weight, no progression recorded. `advanceDay()` then starts the next block (`S.block`+1, `dayIdx=0`, `S.blockStart` = workouts.length). Always move days with `advanceDay()`. `isDeloadW(w)` = week 6 or 10.
- Dynamic warmups: `wuHinge()`, `wuSquat()`, `wuPush()`, `wuGeneral()` — items flagged `isWarmup:true` (checklist only, no load).
- Hinge trained 2x/week in all programs (2nd exposure = RDL, or KB Swing on 2-day).
- Note: `ax()` and `prim()` are legacy/unused.

## Goal tracks (`TRACKS`)
| Track | volMult | pctAdj | minimal |
|---|---|---|---|
| offseason | 1.0 | 0 | no |
| inseason | 0.7 | -3 | no |
| comp | 0.6 | +3 | no |
| minimal (shown as **Bodyweight**) | 0.9 | 0 | yes |

## Workout logger
- `buildSets(e)` — primary: pyramid warmups (60s rest) → TOP set with RIR input (180s) → backoffs (120s). Accessories use `dpState` double progression. Deload week overrides dpState (lower reps, ~85% weight).
- `effectiveORM(name)` — single source for 1RM (includes Minimal Equipment scaled fallback). Use this, never `S.orms[x]` directly.
- `togS()` uses per-set `rest` first, then exercise `rest`.
- Readiness (`setReadiness`): 1 = Beat up (top set at the low end of its range, back-offs/accessories x0.90, fewer sets), 2 = Normal (middle), 3 = Primed (high end).
- **Top set range** (`topRange()`): this week's % (incl. `pctBump`) ±2.5 points, high end max 95%. Deload and test weeks have no range: one fixed %, and Beat up is still x0.90 there. The set stores `tr` (target reps) and `rng` (display text).
- `applyProgressiveOverload()` runs on finish: top set RIR ≥ 4 → `S.pctBump[lift]` += 2 (cap +10); RIR 0 or fewer reps than `tr` → −2.5 (floor −10), and that set can't raise the estimated 1RM; RIR 1–3 = no change. Added on top of the program's weekly % via `topSetPct(e)` (max 95%). Bump is ignored and not changed on deload (wk6) and test (wk9) weeks. Accessories: double progression (+5 lb after hitting rep ceiling twice), not recorded on deload weeks (6 and 10) or when Beat up cut the weight (sets flagged `light`). Accessory reps left (`ex.rir`, 0–4, one tap per exercise, target 1–2, or 3–4 on deloads) is logged only and changes nothing; `tracksRIR()` skips holds, isometrics and carries.
- Onboarding step 5 (`obs5`) collects the 3 primary 1RMs (optional). If none is set, the workout's top set shows a "No 1RM set" hint.
- Workout UI (`renderWO`): primary warm-up pyramid collapses to one tappable row (`togWU`, no rest timer/PRs); top set has Easy / Solid / Hard / Maxed buttons (`setFeel`) stored as RIR 4 / 2 / 1 / 0 (workouts logged before Dec 2026 stored Hard as 0); exercise notes sit behind a "How to do it" toggle. Dynamic-warmup checklist taps don't start the rest timer.
- UI style: no emojis anywhere (tester feedback). Nav icons are inline SVG. Each tab has a one-line `.purpose` explaining it. Today's secondary actions (No Gym / Custom / Build) live in an "Other options" `<details>`.
- Workout navigation: `launchWO` remembers `woOrigin` (screen it was started from); finish/cancel return there. "‹ Back" (`woBack`) leaves the workout running with a Resume bar (`#wo-resume`) above the nav; starters call `resumeWO()` instead of overwriting an active `AWO`. In-progress workout is saved to localStorage key `rs5-awo` on every change (`saveAWO`) and restored on launch (`restoreAWO`).
- Today preview and Program days are tap-to-expand `<details>` (`.acc`, `details.wdc`); today's program day opens by default.
- Welcome screen (`obs0`): headline, example-workout preview card (`.pv`), 4-number grid (`.ng`), "How it works" + "Why Roll Fit" dropdowns, sticky Get Started. Primary-lift notes end with a "WHY THIS LIFT" line (`WHY_LIFT` in `getProgDaysRaw`).
- "Watch a demo" (`demoLink(n)`): a YouTube **search** link (opens in a new tab/app) inside every "How to do it" and every Today exercise dropdown. Stopgap until 3-step form cues and the owner's own demo clips exist.
- Plate calculator: `calcPlates()` / `plateBreakdownStr()`, 45 lb bar, plates 45/35/25/10/5/2.5, only for `BARBELL_EXERCISES`.

## Rest rules
Primary top 180s · backoff 120s · primary warmup 60s · compound accessories 90s · core/isolation 60s · carries 45s · Face Pull 45s.

## Other systems
- Belt/XP: `BELTS`, `renderBelt()` (loop-based auto-promotion, capped at 10th Dan black). +5 XP/set, +25/workout, +10 daily login.
- Swaps: `SUBSTITUTES` (every EX_LIB exercise has ≥2), `openSwap()` / `doSwap()`.
- Library has 84 exercises incl. **Neck** (Neck Harness Extension, Plate Neck Curl, Band Neck Isometrics, Manual Neck Isometrics) and **Arms** (Hammer Curl, Towel Curl, Towel Door Curl, Close-Grip Bench Press, Close-Grip Push-Up, Overhead Triceps Extension). They have their own swap lists and bodyweight versions, but are NOT added to any existing swap list, so the program and injury rebuild are unchanged. Neck exercises are on the injury `neck` avoid list.
- Build From My Exercises: `MATCH_RULES` + `matchExercise()` keyword mapper → `startBuiltWorkout()`.
- Rest days: `markRestDay()` advances dayIdx.
- **Injury rebuild** ("Something off today?" card on Today, `S.injuries` = area keys, persists until "Clear all"). Areas: ribs, shoulder, knee, back, neck (`INJ_AREAS`, `INJ_AVOID`). Last step of `getProgDays()` → `injRebuildDay()`: each avoided exercise is swapped for the first safe option from its `SUBSTITUTES` list only; never a duplicate, never equipment on Bodyweight; dropped if nothing is safe. Warm-ups and the Face Pull / Prone Y-T-W finisher are never touched. A swapped main lift loses its %1RM and becomes 3×8 rep-based. Swapped exercises carry `injSwap`; the day carries `injDropped`; `renderInjCard()` lists both.
- "Jiu-jitsu today" switch (`.bjj-row` on Home + Today, `setBJJToday()` / `bjjToday()` / `syncBJJSwitches()`): today's date in `S.bjjLog` = on. When on, `buildSets` trims volume exactly like readiness "Beat up" (back-offs halved, accessories −1 set, min 2) but **does not reduce loads**. Onboarding does not ask for BJJ days.
- **BJJ-aware auto-adjust:** "Rolled hard today?" Yes/No in the readiness card (`S.hardRoll` = {d,v}, keyed by `localDay()`), or latest `fatigueLog` score 1-2 → `hardMode()`: 1 fewer back-off, 1 fewer set per accessory (min 2), top set ×0.95 (`todayTopPct()`). **Cuts never stack (owner rule):** it shares the `trimVolume` cut with "Jiu-jitsu today", and with Beat up on, the top set uses the low end of its range only.
- **Heavy-day warning:** optional `S.bjjDays` (Today → "My BJJ days"). If today's weekday is picked and the main lift is Trap Bar / Zercher (`isHeavyDay`), `renderHeavyWarn()` warns and offers a swap with the next Pull + Press day (4/5-day plans only; never week 9). `S.daySwap` = {week,plan,a,b} is applied in `getProgDays()` before the injury pass and expires with that week.
- No Gym Today: `startNoGym()` / `noGymSession()` — zero-equipment session on lift days (Broad Jump, BSS, SL Glute Bridge, Push-Ups, Doorframe Row, Lying Leg Raise, Bear Crawl, Face Pull last). `AWO.noGym` → does NOT advance dayIdx and skips `applyProgressiveOverload`, so gym progression is untouched.
- **Bodyweight track** (key `minimal`, name "Bodyweight"): zero equipment. `MINIMAL_SWAPS` maps every equipment exercise to a bodyweight version (e.g. Trap Bar → Single-Leg RDL, Zercher → Cossack Squat, DB Bench/Dips → Push-Ups, OHP → Pike Push-Up, pull-ups → Towel Door Row, rows → Doorframe Row, Pallof → Shoulder Taps, carries → Bear Crawl, Face Pull → Prone Y-T-W Raises, still last). Main moves are rep-based (no %1RM, `P()` returns sets×reps with slow tempo); week 9 is a 1-set max-reps test (`bwT`, `r:'max'`, skipped by the volume wave). Onboarding skips the 1RM step, Home hides the 1RM card, and No Gym Today is hidden (redundant).
- Bodyweight only: Prone Y-T-W Raises fill the Face Pull slot (last). The Pallof slot becomes **Side Plank** on squat/press days and **Shoulder Taps** on pull/lunge days (`getProgDays`). Gym program core is unchanged; Plank / Side Plank / Shoulder Taps are swap options.

## Known quirks
- `td()` is the phone's local date (YYYY-MM-DD); per-day state resets at local midnight.
- Kettlebell Swing is categorized "Warmup" in EX_LIB but functions as a hinge.
- `AV` table rest column is stale and ignored; only its sets/reps are used.

## Verification habit
After any change: extract the `<script>` block, run `node --check`, then a mocked-DOM run of: all 4 tracks × 2/3/4/5 days × weeks 1–9 plus the deload week (`S.deload=true`, dayIdx 63-69) through `getProgDays/renderToday/renderProgram/renderHome`, plus start → log → finish workout.

## Before public launch (checklist)
- Supabase → Authentication → Sign In / Providers → turn **Confirm email back ON** (off during testing because the built-in mailer is heavily rate-limited and confirm links open in Safari, not the Home Screen app).
- Connect a real SMTP/email service (e.g. Resend) so confirm + reset emails send reliably.
- Add "Forgot password" flow.
- Supabase free tier pauses inactive projects and has no backups → move to Pro before paying users.

## Next priorities
1. Git init + first commit.
2. Deploy to Netlify with a **permanent URL**.
3. Get 1–2 testers running it.
4. Accounts + cloud sync: v1 done (Supabase, whole-state backup). Later: per-workout tables, password reset, Apple sign-in.
