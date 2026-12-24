# Roll Fit (file: roll-strong) — Project Brief for Claude Code

Grappler (BJJ) strength training web app. Single self-contained `index.html` (~2,400 lines: inline CSS + JS). No backend. Mobile-first, tested on iPhone Safari.

## Product direction (decided)
- **v1 (now): Roll Fit is a ready-made program that helps grapplers build strength and muscle for the mats.** Keep it simple: no plan import, no heavy customization yet.
- Pitch: "Build strength and muscle for the mats."
- **Later (not v1):** program customized to the user's needs/goals, and bring-your-own exercises (keep your own or accept a grappler swap with a reason).
- **No automatic mat-schedule planning** (owner decision). Only an **optional** BJJ-days picker that drives a heavy-day warning. No days picked = no warning and no prompt.
- **No readiness / "are you tired?" check-ins** (owner decision, Dec 2026). The app shows the programmed weights; people adjust their own weights and sets. The readiness card, "Rolled hard today?", "Jiu-jitsu today" switch and after-workout "How did you feel?" rating were removed. Do not bring them back without approval.
- **No custom workouts in v1 (owner decision, Dec 2026).** Custom workout and Build From My Exercises are hidden (code kept, no buttons). Swaps, + Add Exercise and No Gym Today stay.
- **No thinking in the gym (owner rule, Dec 2026):** every set, warm-ups included, shows weight, reps and plates, starts the rest timer when checked, and the rest screen names the next set (`nextUp()`).
- **FEATURE FREEZE (MVP testing).** No new features until testers (incl. Robert) say the core app is solid. Only fix bugs and confusing UX reported by testers.
- **Audience: all grapplers** (BJJ, wrestling, judo, submission grappling). **No technique talk in exercise notes** (owner decision, Dec 2026): never say a lift is "for" triangles, guard, shots, chokes, etc. Say what it trains and how to do it.
- **11-week block (owner decision, Dec 2026):** heavy/light alternating weeks, semi-deload week 6, max test week 10, full deload week 11, full-body days on heavy weeks and upper/lower on light weeks. Program exercises are **defaults**: users can swap any of them for good.
- **Workout-depth plan:** see `docs/program-framework.md` (own-words principles; never copy a paid program's workouts or use a coach's name).
- **Freeze exceptions (owner-approved):** competition date countdown for Comp Prep (Dec 2026); two-way progression from the top set (`S.pctBump`) and a post-test deload week; injury rebuild (Mat Strong gap #5); Neck + Arms exercises in the library AND in the program days ( neck 2×/week; not in test week). Other gaps from the Mat Strong comparison (roll logging, focus areas, conditioning, time budget, timers, saved gyms, belt theme, full offline) are NOT approved yet.
- **Parked for after testing:** goal picker (Strength / Muscle / Conditioning, any combination) replacing the Focus tracks, with Bodyweight as an on/off switch. Conditioning stays out until then.

## Owner preferences
- Has ADHD: answer first, short bullets, bold key terms, micro-steps, one question at a time.
- Direct, no hype. Show exact code changes.

## Research standard (owner rule, Dec 2026)
- Never rest a training claim on one study. Search PubMed **and** other sources (web search, Europe PMC, Google Scholar-type indexes when reachable), aim for 2+ independent peer-reviewed sources, and look for studies that disagree.
- Label each claim Solid / Mixed / Thin, link every source, and say when only an abstract was read. Never say "no research exists"; say where you looked.
- Log it in `docs/research.md` and check that file first.

## Hard rules (do not break)
These apply to **Roll Fit's own program and its suggestions**. Exercises a user keeps from their own plan are allowed even if they break these (e.g. curls); the app may offer a swap but never forces it.

- **Session order:** Dynamic warmup → primary compound → accessories → arms → carry/grip → neck → **Face Pull ALWAYS last**.
- **Performance, not bodybuilding.** Movement patterns (hinge, squat, push, pull, carry, anti-rotation). **Exception (owner decision):** direct arm work (biceps / triceps: Hammer Curl, Towel Curl, Close-Grip Bench, Overhead Triceps Extension…) is allowed because it resists armbars, finishes chokes and builds frames. Neck work is allowed too.
- **Core = Hanging Leg Raise family, Pallof Press family, planks (front + side) and Shoulder Taps.** No crunches or dead bugs. Planks/side planks are timed holds (`HOLD_SECS`, logged in seconds).
- **Only the 3 primary lifts run on %1RM:** Trap Bar Deadlift, Zercher Squat, Dumbbell Bench Press. The 1RM screens also take optional maxes for other big lifts in the plan (`extraLifts()`: Overhead Press, Romanian Deadlift, plus Floor Press and Barbell Row on 4/5 days); those only set a starting weight. Everything else is RIR/rep based.
- **Every program returns exactly 7 days** (week math is `Math.floor(dayIdx/7)+1`).
- **iOS Safari safe:** no `ctx.roundRect` (use `rrect()`), canvas draws inside double `requestAnimationFrame`.
- **Conditioning is intentionally NOT in the app yet.**

## Persistence
- `localStorage` key **`rs5`**, whole `S` object as JSON. `save()` / `load()` wrapped in try/catch.
- Data is per-device AND per-URL. **Changing the hosting URL wipes users' data.** Keep one permanent URL.
- **Cloud backup (Supabase):** optional email/password account (`ov-account`). Local-first: `save()` stamps `S._ts`, writes localStorage (`saveLocal()`), then debounced `pushState()` upserts the whole `S` into `public.user_state` (`user_id`, `state jsonb`, `updated_at`; RLS = own row only). `pullAndMerge()` on sign-in and on launch (`sbBoot()`): same program (`S.pid`) or a manual sign-in = the copy with more workouts wins, then newer `_ts`; different program (after Start over) = newer `_ts`. `pushState()` never uploads until the cloud copy has been checked since the app was last opened (`pulled`; reset on `visibilitychange`, because Home Screen apps resume without reloading). Opening the app must not stamp `_ts` (daily XP and belt promotion use `saveLocal()`), or a stale device wipes newer data. Once signed in, a URL/domain change no longer loses data.
- supabase-js loads from jsDelivr with `defer`; if it fails, the app still works offline and sign-in shows "Can't reach the server". Project URL + publishable key are in `SB_URL` / `SB_KEY` (never put the secret key in the app).

## State object `S` (key fields)
onboarded, name, daysPerWeek (2–5), track, belt, stripes, xp, dayIdx, prog (2 = 11-week saves), orms{}, prs{}, workouts[], pctBump{}, dpState{}, exSwaps{}, bjjDays[], daySwap, compDate, compOn, compFrom, compDone, lastLogin, startDate

## Program engine
- Constants `TEST_WK=10`, `LAST_WK=11`. `isHeavyW(w)` = odd weeks 1-9, `isLightW(w)` = even weeks + both deloads, `isDeloadW(w)` = 6 or 11. `weekType()` / `weekBlurb()` give the labels.
- **Block:** odd weeks HEAVY (full-body days, ~5-8 rep accessories), even weeks LIGHT (upper/lower, 8-12 reps), **wk6 semi-deload** (light layout, fewer sets, accessories ~90% weight), **wk10 max test**, **wk11 full deload** (half sets, ~85%). 2-day plan is full body every week.
- `getProgDaysRaw()` — days per daysPerWeek (2/3/4/5) for heavy and light weeks, plus test week. `X(name,sets,reps,v)` builds an accessory (note comes from EX_LIB; `v` = +1 set in weeks 4, 5, 8). `P()` builds main lifts from `TBD` / `ZSQ` / `DBB` (top set + back-offs per week) and applies track `pctAdj`; main lifts carry `slot` (hinge/squat/press).
- `getProgDays()` — wrapper: weekly set changes (−1 set weeks 6 and 9), Bodyweight swaps (no duplicate moves), goal-track volume, the user's own swaps, day swap, injury rebuild.
- **User swaps:** `S.exSwaps` {program exercise: their exercise}, applied by `applyExSwaps()` / `swapEx()`. Set from the Swap sheet ("Just today" / "Every week") or Today's exercise dropdown; listed with Undo on the Program tab. "Every week" is offered in a workout only for exercises the program itself put there (not sore-area, one-day or added ones). Lifts in `LOADABLE` keep the %1RM structure with their own 1RM (`mainLifts()` drives the 1RM lists); others become rep-based.
- **Block lifecycle:** `dayIdx` 0-69 = weeks 1-10. At 70 `blockDone()` is true: nothing is scheduled, `openBlockDone()` shows editable 1RMs (the week 10 test via `testedORM()`, even when lower (owner decision, Dec 2026); current 1RM only if that lift wasn't tested). `acceptBlock()` saves them, clears `pctBump`, sets `S.deload` and `dayIdx=70`. Week 11 = dayIdx 70-76, then `advanceDay()` starts the next block. Always move days with `advanceDay()`.
- `migrateProg()` converts old 9-week saves once (`S.prog=2`): same week number, old finished block → day 70, old deload → +7 days.
- **Muscle balance (owner request, Dec 2026):** count weekly sets as 1 for a direct set, 0.5 for a helper muscle, and check all plans before changing days. Seated Leg Curl (hamstrings at the knee) and Hip Adduction (inner thigh) are in every plan and non-test week; Hip Abduction in 3/4/5-day plans. Upper back is highest on purpose. Avoid the same awkward hold on back-to-back days (no Zercher Lunge the day after Zercher Squat).
- Dynamic warmups: `wuHinge()`, `wuSquat()`, `wuPush()`, `wuGeneral()` — items flagged `isWarmup:true` (checklist only, no load).
- Hinge trained 2x/week in all programs. **Romanian Deadlift is in every non-test week on purpose:** it covers the hamstring and lower-back work the trap bar reduces.


## Goal tracks (`TRACKS`)
| Track | volMult | Back-offs | pctAdj | minimal |
|---|---|---|---|---|
| base (shown as **Strength & Muscle**, the default) | 1.0 | 2 | 0 | no |
| comp | 0.75 (weeks 8-9: 0.5) | 2 (weeks 8-9: 1) | +3 (week 9: 0) | no |
| compbuild (internal: date set, more than 63 days out) | 1.0 | 2 | 0 | no |
| minimal (shown as **Bodyweight**) | 0.9 | 2 (unused) | 0 | yes |

- **Only three choices (owner decision, Dec 2026):** the main program, Comp Prep, and Bodyweight for people without a gym. Off-Season and In-Season were removed (they differed only in set count; days per week does that job). `migrateProg()` moves old saves to `base`. Do not add more without approval.
- Each one must stay clearly different and match its card. Evidence: `docs/research.md`. Comp vs base: weeks 1-5 and 7 have about 10-13% fewer hard sets, week 9 is 44-64% below week 7. `trackDose(w)` / `trackSets()` / `trackBackoffs()` apply it; accessories can go down to 1 set, Face Pull stays full.
- **Competition countdown (owner request, Dec 2026):** choosing Comp Prep requires a date (`S.compDate`; setup and Training Focus sheet). It runs on the **calendar**: `compSync()` (called by `goScr()`, never during a workout) starts the countdown at 63 days out (`S.compOn`) and jumps `dayIdx` forward when a new calendar week starts, so missed days never move the peak. `compPause()` = nothing to lift (ahead of schedule, last lift done, or fewer than 3 days out); `advanceDay()` waits then.
  - More than 63 days out: normal block, full volume. Weeks 1-7: +3% loads, fewer sets, week 6 easy. **Week 8: heaviest** (uses the `w9` tables, `isHeavyW(8)` is true for comp). **Week 9: `wC` tables**, main-lift days only, nothing near a max, no weight changes recorded (`isEasyW`). No lifting in the last 2 days. Day after: deload week, then a new block on `S.compFrom`.
  - `compEase()`: fewer than 4 workouts in the last 28 days (from week 3 on) caps main lifts at 80%.
  - Old saves on comp without a date still run the block (taper in week 9, test in week 10) and see a "Set competition date" card.
  - Days out use `daysTo()` / `addDays()` at noon local time (safe across clock changes). Changes made by `compSync()` use `saveLocal()` (no new `_ts`).

## Workout logger
- `buildSets(e)` — primary: pyramid warmups (60s rest) → TOP set with RIR input (180s) → backoffs (120s). Accessories use `dpState` double progression. Small one-joint lifts: arms 10 reps heavy / 15 light, leg curl 10 / 12, hips 10 / 15, with the last set taken to 1-2 reps left (`isSmallLift()`). Deload week overrides dpState (lower reps, ~85% weight).
- `effectiveORM(name)` — single source for 1RM (includes Minimal Equipment scaled fallback). Use this, never `S.orms[x]` directly.
- **Weights:** use `loadable(name,w)` for any prescribed weight (barbells in 5s, rest in 2.5s). Main-lift warm-ups scale so the last one stays under the top set; rep-based warm-ups are about half weight (`wuWeight()`), blank for pull-ups and dips. First-time and hand-added lifts start from `startWeight()`: last progress, else that lift's 1RM, else `guessWeight()` (a cautious share of a main-lift 1RM; our own rule of thumb, not from a study; shown as "Suggested start"). Typing a weight carries to the following sets, and with no 1RM the top set fills in the warm-ups (`f` = share of the top set).
- `syncPRs()` rebuilds PRs from completed sets on uncheck, cancel and finish. `doneSets()` = completed sets without the mobility checklist; `finishWO()` needs at least one. Swapping mid-exercise keeps logged sets under the old exercise and adds the new one after it (`doSwap()`). Finish asks first if sets are unchecked. Maxes saved during a workout load into exercises not started. `updS()` must not redraw the workout (it swallows the next tap). Escape typed text with `esc()`.
- `togS()` uses per-set `rest` first, then exercise `rest`.
- **Top set weight:** one number = 1RM × `topSetPct(e)` (this week's % + `pctBump`, max 95%). The set stores `tr` (target reps). Old saves may still hold `readinessLog`, `hardRoll`, `fatigueLog`, `bjjLog`; they are ignored.
- `applyProgressiveOverload()` runs on finish: top set RIR ≥ 4 → `S.pctBump[lift]` += 2 (cap +10); RIR 0 or fewer reps than `tr` → −2.5 (floor −10), and that set can't raise the estimated 1RM; RIR 1–3 = no change. Added on top of the program's weekly % via `topSetPct(e)` (max 95%). Bump is ignored and not changed on deload and test weeks, and only goes UP on heavy weeks. Accessories: double progression (+5 lb after hitting the top of the rep range twice, `repTop()`), stored separately for heavy (`name`) and light weeks (`name|L`); `dpFor()` converts the weight the first time. Holds add 5 sec, carries and neck isometrics keep fixed reps. Not recorded on deload or test weeks. Accessory reps left (`ex.rir`, 0–4, one tap per exercise, target 1–2, or 3–4 on deloads) now drives weight (owner request, Dec 2026): 4+ left, or 3+ reps past the top of the range = more weight next time (up to 25%); 0 left and 2+ reps short, or 3+ reps short = about 10% less. Not for neck, holds or carries, or on deload/test weeks. `tracksRIR()` skips holds, isometrics and carries.
- Onboarding step 5 (`obs5`) collects the 3 primary 1RMs (optional). If none is set, the workout's top set shows a "No 1RM set" hint.
- Workout UI (`renderWO`): each warm-up set is its own row with weight, plates and a 60s rest (never a PR); top set has Easy / Solid / Hard / Maxed buttons (`setFeel`) stored as RIR 4 / 2 / 1 / 0 (workouts logged before Dec 2026 stored Hard as 0); exercise notes sit behind a "How to do it" toggle. Dynamic-warmup checklist taps don't start the rest timer.
- Inputs are 16px or larger (smaller makes iPhone zoom in) and number boxes select on tap.
- UI style: no emojis anywhere (tester feedback). Nav icons are inline SVG. Each tab has a one-line `.purpose` explaining it. Today's secondary actions (No Gym / Custom / Build) live in an "Other options" `<details>`.
- Workout navigation: `launchWO` remembers `woOrigin` (screen it was started from); finish/cancel return there. "‹ Back" (`woBack`) leaves the workout running with a Resume bar (`#wo-resume`) above the nav; starters call `resumeWO()` instead of overwriting an active `AWO`. In-progress workout is saved to localStorage key `rs5-awo` on every change (`saveAWO`) and restored on launch (`restoreAWO`).
- Today preview and Program days are tap-to-expand `<details>` (`.acc`, `details.wdc`); today's program day opens by default.
- Welcome screen (`obs0`): headline, example-workout preview card (`.pv`), 4-number grid (`.ng`), "How it works" + "Why Roll Fit" dropdowns, sticky Get Started. Primary-lift notes end with a "WHY THIS LIFT" line (`WHY_LIFT` in `getProgDaysRaw`).
- "Watch a demo" (`demoLink(n)`): a YouTube **search** link (opens in a new tab/app) inside every "How to do it" and every Today exercise dropdown. Stopgap until 3-step form cues and the owner's own demo clips exist.
- Plate calculator: `calcPlates()` / `plateBreakdownStr()`, 45 lb bar, plates 45/35/25/10/5/2.5, only for `BARBELL_EXERCISES`.

## Rest rules
Primary top 180s · backoff 120s · primary warmup 60s (last one before a week 10 max attempt 180s) · compound accessories 90s · core/isolation 60s · carries 45s · Face Pull 45s.

## Other systems
- Belt/XP: `BELTS`, `renderBelt()` (loop-based auto-promotion, capped at 10th Dan black). +5 XP/set, +25/workout, +10 daily login.
- Swaps: `SUBSTITUTES` (every EX_LIB exercise has ≥2), `openSwap()` / `doSwap()`.
- Library has 93 exercises (Dumbbell Curl, Dead Hang, Seated / Lying / Sliding Leg Curl, Hip Adduction, Copenhagen Adduction, Hip Abduction, Side-Lying Leg Raise added Dec 2026) incl. **Neck** (Neck Harness Extension, Plate Neck Curl, Band Neck Isometrics, Manual Neck Isometrics) and **Arms** (Hammer Curl, Towel Curl, Towel Door Curl, Close-Grip Bench Press, Close-Grip Push-Up, Overhead Triceps Extension). They have their own swap lists and bodyweight versions, but are NOT added to any existing swap list, so the program and injury rebuild are unchanged. Neck exercises are on the injury `neck` avoid list.
- Build From My Exercises: `MATCH_RULES` + `matchExercise()` keyword mapper → `startBuiltWorkout()`.
- Rest days: `markRestDay()` advances dayIdx.
- **Start over / change days per week** (Program tab, `startOver()`): reopens setup with name and maxes filled in. Nothing is erased until setup is finished; sets a new `S.pid`.
- **Injury rebuild** ("Something off today?" card on Today, `S.injuries` = area keys, persists until "Clear all"). Areas: ribs, shoulder, knee, back, neck (`INJ_AREAS`, `INJ_AVOID`). Last step of `getProgDays()` → `injRebuildDay()`: each avoided exercise is swapped for the first safe option from its `SUBSTITUTES` list only; never a duplicate, never equipment on Bodyweight; dropped if nothing is safe. Warm-ups and the Face Pull / Prone Y-T-W finisher are never touched. A swapped main lift loses its %1RM and becomes 3×8 rep-based. Swapped exercises carry `injSwap`; the day carries `injDropped`; `renderInjCard()` lists both.
- **Heavy-day warning:** optional `S.bjjDays` (Today → "My mat days"). If today's weekday is picked and the main lift is Trap Bar / Zercher (`isHeavyDay`), `renderHeavyWarn()` warns and offers a swap with the next Press / Grip + Arms day (heavy weeks only). `S.daySwap` = {week,plan,a,b} is applied in `getProgDays()` before the injury pass and expires with that week.
- No Gym Today: `startNoGym()` / `noGymSession()` — zero-equipment session on lift days (Broad Jump, BSS, SL Glute Bridge, Push-Ups, Doorframe Row, Lying Leg Raise, Bear Crawl, Face Pull last). `AWO.noGym` → does NOT advance dayIdx and skips `applyProgressiveOverload`, so gym progression is untouched.
- **Bodyweight track** (key `minimal`, name "Bodyweight"): zero equipment. `MINIMAL_SWAPS` maps every equipment exercise to a bodyweight version (e.g. Trap Bar → Single-Leg RDL, Zercher → Cossack Squat, DB Bench/Dips → Push-Ups, OHP → Pike Push-Up, pull-ups → Towel Door Row, rows → Doorframe Row, Pallof → Shoulder Taps, carries → Bear Crawl, Face Pull → Prone Y-T-W Raises, still last). Main moves are rep-based (no %1RM, `P()` returns sets×reps with slow tempo); week 10 is a 1-set max-reps test (`r:'max'`, skipped by the weekly set changes). Onboarding skips the 1RM step, Home hides the 1RM card, and No Gym Today is hidden (redundant).
- Bodyweight only: Prone Y-T-W Raises fill the Face Pull slot (last). The Pallof slot becomes **Side Plank** on squat/press days and **Shoulder Taps** on pull/lunge days (`getProgDays`). Gym program core is unchanged; Plank / Side Plank / Shoulder Taps are swap options.

## Known quirks
- `td()` is the phone's local date (YYYY-MM-DD); per-day state resets at local midnight.
- Kettlebell Swing is categorized "Warmup" in EX_LIB but functions as a hinge.


## Verification habit
After any change: extract the `<script>` block, run `node --check`, then a mocked-DOM run of: all 3 tracks × 2/3/4/5 days × weeks 1–10 plus the deload week (`S.deload=true`, dayIdx 70-76) through `getProgDays/renderToday/renderProgram/renderHome`, plus start → log → finish workout.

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
