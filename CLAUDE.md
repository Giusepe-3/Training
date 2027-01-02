# CLAUDE.md — Training Repo Context

Project memory for Claude Code. Read on every session.

---

## 🎯 LONG-TERM GOALS (user, 2026-12-23): one at a time, zero injuries

| Order | Goal | Now (2026-12-23) | When reached |
|---|---|---|---|
| **1 (ACTIVE)** | **5K sub-20:00** (4:00/km) = switch point; 15:00 stays the long-term yardstick | best 25:38, race PR 25:53 | maintain the 5K, bench becomes the main focus |
| 2 | Bench 144 kg × 1 | ~39 kg est. 1RM (30 kg × 9) | maintain, then goals 3 and 4 |
| 3 | 40 strict bodyweight pull-ups, one set | none logged (last: negatives 3×5, 9/28) | maintain |
| 4 | Barbell row 115 kg × 10 | ~29 kg est. (27.5 kg × 12) | maintain |

- **User's rule:** progress as fast as possible, for a long time, with **zero injuries**. Zero injuries sets the speed limit: the tibia gate, pace ceilings and the slow-steady gym gate all stay. No hero sessions.
- **While goal 1 is active, running gets priority.** Gym is 3×/wk upper from Mon 2027-01-11 (user, 2026-12-31; was 2×) on the slow-steady gate, so bench and row still climb. If something has to go, cut Mon gym, then Sat gym, never a run.
- **These are multi-year goals.** They change no current pace, load or gate. Block 4 and the monthly 5K are the working steps.
- Lat pulldown (128 kg) is no longer a yardstick. It stays in the gym session as the pull-up builder.

---

## ⚠️⚠️⚠️ ACTIVE OVERRIDE — 2026-11-02: BLOCK 4 LIVE — MONTHLY 5K CYCLES (Nov 2 → Mar 7)

**The 5K block is DONE: Sat 10/31 = 25:53, NEW PR (−5 s vs 25:58).** Plan of record → `docs/block4_monthly_5k.md`. Everything in the 5K override below is history unless this section points to it.

- **🔁 SHAPE FROM MON 2027-01-11 (user, 2026-12-31): A SESSION EVERY DAY, 3 GYM DAYS, no injuries.** Mon gym LIGHT (RPE ≤6) · Tue run threshold · Wed gym MAIN (RPE ≤7) · Thu easy + strides · Fri bike VO2 AM · Sat gym MEDIUM (tibialis ≤6) · Sun long easy. All gym upper only, **32 working sets a week (was 40)**, each lift moves up at most once a week on its main day, press only at shoulder 0/10. Back-off table and set split → `docs/block4_monthly_5k.md` § "The 3-gym week". Before that: Sun 1/3 Gym #19 LIGHT · Mon 1/4 walk · Sat 1/9 Gym #20 (first Flat DB Press at 0/10). Do not schedule blank REST days: a low day is a 30–45 min walk + home rehab.
- **Shape until Jan 10 (2026-11-15, user: "add cycling… preserve my legs bone and train VO2 max" → "organize for one ride, maximize for max vo2 max"): 3 RUN / 1 BIKE / 2 GYM / 2 REST.** Mon gym upper AM · **Tue run quality = THRESHOLD ONLY** (track) · Wed REST · Thu easy + strides · **Fri 🚲 BIKE VO2 AM (fresh) + gym upper PM** (prime bout in WU; alternates 4–5 min reps and 30/15 sets; Cycle 1: 4×4 → 3×(10× 30/15); watts per rep = progression metric; gym bike/trainer, fan) · Sat REST · Sun long easy. CHECK weeks: Wed 3×4 min ride · ATTEMPT weeks: no ride. **VO2 lives on the bike (zero impact); run I-pace only in the test-week sharpener.** Bike never converts into run km. Run volume ~25 → **36 km/wk ceiling**. Spec → `docs/block4_monthly_5k.md` § "The bike".
- **Paces (reset after every 5K): 🔁 2026-11-24 TRAINING ANCHOR = the 25:53 track race, P5 5:11 → T 5:31 · I 5:08 (400 = 2:03, 800 = 4:06).** The 25:38 Strava GPS best (P5 5:08) stays the dashboard best, but it set threshold at 11.0 km/h and 11/24 failed there (rep-1 HR 175–180, 1.5/3 reps). **Treadmill threshold ceiling 10.7 km/h at 1% (5:36) until a clean session: rep 3 at RPE ≤8 and HR ≤178 → back to 11.0.** Easy = HR ≤150 + cadence ≥166, no pace number. **Every band is a CEILING** — every quality session of the 5K block ran hot.
- **Calendar:** Recovery wk **Nov 2–8 (~18 km, all easy, no quality)** → Cycle 1 Nov 9 – Dec 6 → **5K CHECK Sat Dec 5** · **🔁 2026-12-27 (user): cycle 2 slides → 5K CHECK Fri Jan 8 2027** · **Sat Feb 6 ⭐ ATTEMPT** · Sat Mar 6 CHECK (older Jan 2 / Jan 30 / Feb 27 dates in this file are void). Check within 15 s of PR → next is an ATTEMPT.
- **Gates unchanged:** tibia gates everything (pinpoint pain → stop, easy only) · RPE is breath, distance is bone · illness neck check · legs RPE 6 cap on gym days (gym is upper-dominant).
- **Race-time estimates (dashboard "Training progress", was "Running progress", card "Race time estimates"):** recomputed by the card from race_benchmarks.csv, 25:38 row added 11/15 (was 5K 25:53 · 10K 54:54 · half 2:04:36 · marathon 4:22:53 off VDOT 36.8 + Madrid endurance adjustment). **✅ Dashboard + xlsx synced through 11/26**. **After every 5K: log it, add it to the dashboard's `key_efforts.csv` and `race_benchmarks.csv`, reset P5.**
- **📊 Dashboard rebuilt 2026-12-21 ("Training progress", same link):** now cardio + gym. **After every gym session: append the sets to its `gym_sets.csv`** (dataset `gym`: `date,session,exercise,set,reps,load_kg,rpe`, exported from the xlsx Lifting Log; session `Gym Upper` = current routine). **After every indoor ride: add a row to `ride_log.csv`** (dataset `ride_log`: `date,session,avg_w,max_w,rpm,avg_hr,max_hr,rpe,machine_hr`). Runs come live from Strava, which now sends cadence as full steps/min (the page no longer doubles it). **🔁 Redesigned 2026-12-23 (user: "bold, extreme, simple and brutalist", for "someone training to have the physical standards of the top 0.01% and maintain it for the longest time possible"):** best 5K vs 15:00 edge to edge, run / don't-run split for the next 5K, bars for 5K, bench, pull-ups and row against the standard, one line chart per goal over time ("Over time", added 12/23, fills itself from the synced data), wall of weeks held, projected times; trends and tables folded at the bottom. The only colour (orange) = ground lost. Keep it that way. **Standards** = constants in the page's `standards` calc: 5K 15:00 (24 of 228,000 men in a monthly Strava challenge, LetsRun count ≈ 1 in 10,000) · **🔁 changed 2026-12-23 (user):** Bench 144 kg × 1 (elite for 75 kg ≈ top 5% of lifters) · 40 strict pull-ups · Row 115 kg × 10 (last two are rough 0.01% estimates; no 0.01% lift data exists). Log strict pull-ups as `Pull-up` in `gym_sets.csv`: assisted sets and negatives do not count. **Yardstick only: it changes no training load, pace or gate.** **Projection rule:** from the latest checkpoint, each day without a run past the 5th = −0.3% VDOT (cap 20%), each run = +0.3% back, then +1% per 28 days at 3 runs/wk (last two are assumptions); average miss ±40 s over 6 pairs of 3K/5K efforts. 5K dates are the `RACES` list in the page's `shape_days` calc: update it if a check moves. A new 5K in `race_benchmarks.csv` resets the projection.
- **Race lessons to carry:** (1) **never close a goal off a compromised session** — 10/23 "PR closed" read falsely slow (40 h post-TT, unfuelled) and the race beat it; (2) km 1 ran hot again (5:09 vs 5:20) — the watch governs, not feel; (3) didn't push from 3 k, kick only in km 5 (4:52) → ~10–15 s left; (4) **cadence ~166 at 5:10/km is LOW for race pace** — the "naturally high at 5K pace" assumption is false → Block 4 lever (strides, turnover).
- **📍 STATUS 2026-11-05 (Thu, recovery wk):** Mon gym + Tue/Thu easy runs not done (Strava empty Nov 1–5 → 0 run km so far). **✅ Gym #6 upper DONE Thu PM** → `logs/sessions/2026-11-05_gym_upper.md`: 20 sets · 3220 kg · avg RPE 8.1 · **LPD 30 collapsed 10/9/8/7 @ 7/10/10/10** · tib 5 kg 3×20 failed on reps (20/13/15) · shoulder "strange feeling", no pain · shin #59. **Fri 11/6 = bike only, STAGED → `logs/sessions/2026-11-06_bike.md`** (45–60 min, HR ≤140, first ride since early Oct → aim 45) · Sat REST · Sun 8 k easy. **Next gym Mon 11/9:** Bench HOLD 27.5 4×8 · **LPD ↓27.5 4×10** · Incline HOLD 6/DB 3×10 · Row HOLD 25 3×12 · **Tib 5 kg 3×16 (+2/clean session → 3×20)** · HKR HOLD 3×12 · shoulder gate. Still open from the race: RPE, shin, laps counted.
- **📍 STATUS 2026-11-08 (Sun):** Fri bike + Sun 8 k NOT done → **recovery week = 0 run km, 0 bike, 1 gym** (Strava empty Nov 1–8). ~15 k steps/day reported. **Gym #7 upper pulled to Sun 11/8, STAGED** → `logs/sessions/2026-11-08_gym_upper.md` (LPD 27.5 · tib 5 kg 3×16). **Nov 9–15 = recovery week REPEATED:** Mon REST · Tue easy 5 k (not quality) · Thu easy 5 k · Fri gym upper + bike · Sun 8 k. Dec 5 CHECK holds.
- **📍 STATUS 2026-11-09 (Mon):** **✅ Gym #7 upper DONE Sun 11/8** → `logs/sessions/2026-11-08_gym_upper.md`: 20 sets · 3150 kg · avg RPE 8.0 · LPD ran 25 (staged 27.5), no grinders · **Incline 6/DB gate MET** · tib 5 kg 3×16 @ 8/9/10 (endurance slipped vs Oct) · shoulder fine → gate retired · shin #60. **Nov 9–15 = recovery wk REPEATED:** Mon REST · **Tue 11/10 easy 5 k STAGED → `logs/sessions/2026-11-10_run.md`** (first run since race) · Wed REST · Thu easy 5 k · Fri Gym #8 upper AM + bike 45–60 PM · Sat REST · Sun 8 k. **Next gym Fri 11/13:** Bench HOLD 27.5 4×8 · LPD HOLD 25 4×10 · **Incline ↑ 7/DB 3×10 (no 7s → 6/DB 3×12)** · Row HOLD 25 3×12 · Tib HOLD 5 kg 3×16 · HKR HOLD 3×12. Dec 5 CHECK holds.
- **📍 STATUS 2026-11-11 (Wed):** **✅ Tue 11/10 easy 5 k DONE (AM 07:15)** → `logs/sessions/2026-11-10_run.md`: 5.00 km · 7:45/km @ HR 142 / max 155 · **cadence 162 (5th easy run in a row under 166; metronome n/r)** · RPE 3 · shin #62 · calf/quad 2 after. Engine flat vs 10/26. **First-2-km ≤140 broken in km 2 again (152).** Wed REST → **🔁 Thu 11/12 Gym #8 upper AM only (moved from Fri, user) → `logs/sessions/2026-11-12_gym_upper.md`** · **Fri 11/13 easy 5 k AM + bike 45–60 PM → `logs/sessions/2026-11-13_run.md`** (run moved from Thu, user; calf/quad ≥2 → no run) · Sat REST · Sun 8 k. Week so far 5.0 / ~18 km.
- **📍 STATUS 2026-11-14 (Sat):** **✅ Gym #8 upper DONE Thu 11/12 AM** → `logs/sessions/2026-11-12_gym_upper.md`: 20 sets · **3316 kg · avg RPE 7.0** (best of Block 4) · **LPD 25 + Incline 7/DB + HKR gates MET** · **tib 6.8 kg 3×16 @ 7/7/7** (staged 5, endurance back) · no pain · shin #63 · kcal not tracked. **Fri 11/13 run + bike: nothing on Strava → unreported (asked once).** **🔁 Sat 11/14 Gym #9 upper STAGED (user, was REST) → `logs/sessions/2026-11-14_gym_upper.md`:** Bench HOLD 27.5 4×8 · **LPD ↑ 27.5 4×10** · **Incline ↑ 8/DB 3×10 (no 8s → 7/DB 3×12)** · Row HOLD 25 3×12 · **Tib HOLD 6.8 3×16 RPE ≤7 (long tomorrow)** · **HKR 3×14** · upper DOMS ≥2 → hold all bumps. **Sun 11/15 long 8 k STAGED → `logs/sessions/2026-11-15_run.md`** (HR ≤150, first 2 km ≤140, metronome 166; calf/quad ≥2 → 5 k; no make-up for Fri) + **Sunday PM weekly review + extraction audit**. **Mon 11/16 gym only if upper DOMS ≤1, else REST → Fri 11/20.** Dec 5 CHECK holds.
- **📍 STATUS 2026-11-15 (Sun):** **✅ Gym #9 upper DONE Sat** → `logs/sessions/2026-11-14_gym_upper.md`: 20 sets · **3460 kg (Block 4 best)** · avg RPE 7.65 · **Bench 27.5 gate MET** · LPD ran 30 (staged 27.5) 4×10 @ 8/8/8/7 · tib ran 5 kg · shin #64. **⚠️ Sun 11/15 "long easy 8 k" ran HARD** → `logs/sessions/2026-11-15_run.md`: 7.68 km · 5:06/km · HR 177/200 · cad 161 · **Strava 5K best 25:38 (continuous) = −15 s vs race → P5 reset 5:08.** **RPE 10 · shin clean #65.** **Engine ahead, chassis behind (2 runs in 15 days).** Week Nov 9–15: 2 runs / 12.7 km · 0 bike · 2 gym. Review + audit in session_log. **Nov 16–22 light week (no run quality):** Mon Gym #10 upper (`logs/sessions/2026-11-16_gym_upper.md`: **Bench ↑ 30 4×8** · LPD HOLD 30 · Incline HOLD 8/DB · Row HOLD 25 · Tib 6.8 3×16 · HKR HOLD 3×14; upper DOMS ≥2 → REST) · **Tue easy 5 k (shin pinpoint → no run, spin only)** · Wed REST · Thu easy 6 k + strides · **Fri BIKE VO2 #1 AM (4×4 min @ RPE 9) + Gym #11 upper PM** · Sat REST · Sun long 8 k HR ≤150 the whole run. **Nov 23–29: first run threshold 3×1.6 k @ T 5:28.** Dec 5 CHECK holds: sub-25:30 on the table.
- **📍 STATUS 2026-11-24 (Tue):** **Nov 16–23: no running, 1 gym** (Mon 11/16 upper, 3626 kg, avg RPE 7.70, shin clean; merged late 12/23 → `logs/sessions/2026-11-16_gym_upper.md`). Bike VO2 #1 and runs unreported. **Tue 11/24 threshold #1 on TREADMILL (user), STAGED → `logs/sessions/2026-11-24_run.md`:** 2 k WU + 4 strides + **3×1.6 k @ 11.0 km/h, 1% = CEILING** (5:27/km), 2 min jog, 1 k CD. No make-up, no extra reps. Wed REST · Thu easy 6 k + strides · Fri bike VO2 #1 + gym · Sun 8 k. Dec 5 CHECK holds.
- **📍 STATUS 2026-11-24 (Tue PM):** **⚠️ Threshold #1 PARTIAL** → `logs/sessions/2026-11-24_run.md`: treadmill 1%, 11.0 km/h · 6.95 km watch / 46:36 · **rep-1 HR 175 avg / 180 max = over threshold** · could not finish (1.5 of 3 reps, ~2.4 km at T) · **RPE 10 (3rd maximal run in a row)** · shin clean #66 · calf/quad 2. Compromised session (9 days off) → closes nothing, Dec 5 CHECK holds. **Training T anchors back to the race: P5 5:11 → T 5:31; next threshold ceiling 10.7 km/h (5:36) until a clean session.** **Wed 11/25 REST STAGED → `logs/sessions/2026-11-25_rest.md`** · **Thu 11/26 easy 6 k + 6 strides STAGED → `logs/sessions/2026-11-26_run.md`** (calf/quad ≥2 → 5 k, no strides) · Fri bike VO2 #1 + gym · Sun 8 k. **Lever = compliance: 4 sessions this week, every easy run actually easy.**
- **📍 STATUS 2026-11-25 (Wed):** **✅ Gym #10 upper DONE Wed AM (was REST, user)** → `logs/sessions/2026-11-25_gym_upper.md`: 20 sets · **3546 kg · avg RPE 7.10** (11/16 was heavier: 3626 kg, Bench 30) · no strength loss after 9-day gap · **Row 25 gate MET** · tib 6.8 3×16 @ 7/7/7 · shin clean #67 · 3000 kcal / 155 P. **Next gym:** Bench ↑ 30 4×8 · LPD HOLD 30 · Incline HOLD 8/DB · **Row ↑ 27.5 3×12** · **Tib 6.8 3×18** · HKR HOLD 3×14. **xlsx Lifting synced (rows 651–670; next 671).** Thu 11/26 easy 6 k + strides · **Fri 11/27 bike VO2 #1 only** · Sun 8 k.
- **📍 STATUS 2026-11-26 (Thu):** **✅ Easy + 6 strides DONE on treadmill AM** → `logs/sessions/2026-11-26_run.md`: 7.37 km Strava / 55:50 · HR 141/165 · **RPE 6 (RPE-10 streak broken)** · HR drift km 6–7 to 150–152 · first 2 km max 146 · cadence 158–164 (under 166) · shin clean #68 · calf/quad 1 · 2750 kcal / 180 P. **Fri 11/27 bike VO2 #1 only (green), 4×4 min calibration, STAGED → `logs/sessions/2026-11-27_bike.md`** · Sat REST · Sun 8 k. Dec 5 CHECK holds.
- **📍 STATUS 2026-11-29 (Sun):** **✅ Gym #11 upper DONE** → `logs/sessions/2026-11-29_gym_upper.md`: 20 sets · **3757 kg (Block 4 best) · avg RPE 7.18** · **Bench 30 held (8/8/8/7.5)** · LPD/Row/HKR gates MET · tib 6.8 3×18 @ 7 · shin clean #69 · kcal not tracked. Fri 11/27 bike VO2 #1 unreported (Strava empty since 11/26). **Next gym:** Bench HOLD 30 · **LPD ↑ 32.5** · Incline HOLD 8/DB · **Row ↑ 30** · **Tib 6.8 3×20** · **HKR 3×16**. **xlsx Lifting Log synced (rows 671–690; next 691).** Nov 30 – Dec 6 = test week → **5K CHECK Sat Dec 5.**
- **📍 TEST WEEK Nov 30 – Dec 6 (staged 11/29):** **Mon 11/30 REST** (Gym #11 Sun used the Mon slot) → `logs/sessions/2026-11-30_rest.md` · **Tue 12/1 sharpener 3×1 k @ P5 5:11 CEILING** (treadmill 11.5 km/h @ 1%) · Wed short ride 3×4 min · Thu easy 5 k + 4 strides · Fri REST or Gym #12 upper (tib light) · **🏁 Sat 12/5 5K CHECK (km 1 at 5:11, never under 5:08)** · Sun REST. Table → `logs/session_log.md` § TEST WEEK.
- **📍 STATUS 2026-12-14 (Mon):** **Nov 27 – Dec 12 DARK** (Strava empty since 11/26 → Dec 5 CHECK, test week, bike VO2 #1 all unreported). **✅ Gym #12 upper DONE Sun 12/13** (comeback after 14 days) → `logs/sessions/2026-12-13_gym_upper.md`: 20 sets · **3757 kg (= Gym #11, no loss) · avg RPE 7.35** · Incline + Tib gates MET · pulls/HKR at RPE 8 late (gap) · shin clean #70. **Next gym:** Bench HOLD 30 · LPD HOLD 30 · **Incline ↑ 9/DB** · Row HOLD 27.5 · **Tib 6.8 3×20** · HKR HOLD 3×14. **xlsx Lifting synced (rows 691–710; next 711).** **Week Dec 14–20 = re-entry (19 days no running), no run quality:** **Mon 12/14 🚲 bike VO2 #1 Technogym 4×4 STAGED → `logs/sessions/2026-12-14_bike.md`** · **Tue 12/15 easy 5 k STAGED → `logs/sessions/2026-12-15_run.md`** · Wed REST · Thu easy 5 k + 4 strides · Fri Gym #13 upper · Sat REST · Sun long easy 6 k. Threshold returns Tue 12/22 at 10.7 km/h. Dec 5 CHECK result asked once. Jan 2 CHECK holds.
- **📍 STATUS 2026-12-14 (Mon PM):** **✅ Bike DONE AM as Technogym "Progression threshold" preset (user swap for 4×4 VO2)** → `logs/sessions/2026-12-14_bike.md`: 28:15 · 12.2 km · avg 127 W / max 234 · **77 rpm (compliance 43%, grinding)** · Strava HR 131/166, 4 ramps peaking 162/165/160/164 = threshold, no fade · **RPE 6** · shin clean #71 · quads/HF 1.5. **4×4 VO2 calibration still OWED → next bike slot, watts per rep, 90–100 rpm.** **Tue 12/15 easy 5 k GREEN → `logs/sessions/2026-12-15_run.md`** (HR ≤150, first 2 km ≤140, cad 166; quads ≥2 on wake → 4 k). Thu 5 k + 4 strides · Fri Gym #13 · Sun 6 k. Threshold Tue 12/22 @ 10.7.
- **📍 STATUS 2026-12-15 (Tue PM):** **✅ Gym #13 upper DONE Tue AM (moved from Fri, user)** → `logs/sessions/2026-12-15_gym_upper.md`: 20 sets · **3828 kg (Block 4 best) · avg RPE 7.28** · retro 8 · **Bench 30 gate MET (4×8 @ 7)** · Incline 9/DB made, S3 RPE 9 · Tib 3×20 made · HKR S3 RPE 9 · shin clean #72 · kcal not tracked. **Next gym:** **Bench ↑ 32.5** · LPD HOLD 30 · Incline HOLD 9/DB · Row HOLD 27.5 · Tib HOLD 6.8 3×20 · HKR HOLD 3×14. **xlsx Lifting synced (rows 711–730; next 731).** **Wed 12/16 easy 5 k STAGED → `logs/sessions/2026-12-16_run.md`** (HR ≤150, first 2 km ≤140, cad 166; quads ≥2 → 4 k) · Thu REST / 4×4 VO2 owed · Fri 5 k + 4 strides · Sun 6 k.
- **📍 STATUS 2026-12-18 (Fri):** **✅ Wed 12/16 easy 5 k DONE AM, treadmill 1%** → `logs/sessions/2026-12-16_run.md`: 5.03 km / 39:59 (7:57/km) · **HR 148/163, km 2 avg 153 / max 163 (≤140 gate broken), WU max 155** · **cadence 155 (lowest easy run logged)** · RPE 4 · shin clean #73 · calf/quad 1. Bone fine; HR ~10 bpm high = 19-day detraining. Thu 12/17 REST (Strava empty, 4×4 VO2 still owed). **Fri 12/18 easy 5 k + 4 strides: belt 7.0 flat, step down at HR 148, metronome audible** · Sat REST · Sun 6 k. Threshold Tue 12/22 @ 10.7 only if Fri/Sun easy runs hold HR ≤150.
- **📍 STATUS 2026-12-22 (Tue):** **✅ Gym #14 upper DONE Fri 12/18 (replaced easy 5 k + strides, user)** → `logs/sessions/2026-12-18_gym_upper.md`: 20 sets · **3908 kg (Block 4 best) · avg RPE 7.63** · **Bench 32.5 4×8 made but all RPE 9 → back to 30** · LPD S3 RPE 9 · Tib 3×20 @ 5 gate MET · shin clean #74 · kcal not tracked. **Next gym:** Bench **↓ 30 4×9** · LPD **HOLD 30** · Incline **HOLD 9/DB 3×10** · Row **HOLD 27.5** · Tib **↑ 6.8 3×22** · HKR **HOLD 3×14**. **xlsx fully synced through 12/21 (next Lifting 751 · Running 45 · Body 86 · Weekly 37); dashboard synced (12/16 run, countdown → Jan 2).** Sun 12/20 6 k unreported (Strava: last run 12/16). **Mon 12/21 hard hill ride DONE** → `logs/sessions/2026-12-21_bike.md`: 24:06 · avg 164 W / max 267 · 55 rpm · HR 160/189 · ~12 min ≥172 = VO2 stimulus · RPE 9 · shin clean #75; this week's ride is used, 4×4 calibration still owed. **Tue 12/22 Gym #15 upper STAGED (user) → `logs/sessions/2026-12-22_gym_upper.md`** · **Wed 12/23 easy 5 k STAGED (moved from Tue; threshold gate NOT met) → `logs/sessions/2026-12-23_run.md`.** Jan 2 CHECK holds (slide ±1 wk).
- **📍 STATUS 2026-12-22 (Tue PM):** **✅ Gym #15 upper DONE** → `logs/sessions/2026-12-22_gym_upper.md`: 20 sets · **3989 kg (Block 4 best) · avg RPE 7.00** · Incline/Row/Tib/HKR gates MET · Bench 30 4×9 S3–S4 RPE 8 · LPD S4 RPE 8 · shin clean #76 · kcal not tracked. **Next gym:** Bench **HOLD 30 4×9** · LPD **HOLD 30 4×10** · Incline **↑ 9/DB 3×12** · Row **↑ 30 3×12** · Tib **↑ 6.8 3×24** · HKR **↑ 3×16**. **xlsx Lifting synced (rows 751–770; next 771 · Body 87).** **Wed 12/23 easy 5 k still STAGED → `logs/sessions/2026-12-23_run.md`** (HR ≤150, first 2 km ≤140, cad 166; first of the two easy runs that reopen threshold).
- **📍 STATUS 2026-12-23 (Wed):** **✅ Easy 5 k DONE AM, treadmill** → `logs/sessions/2026-12-23_run.md`: 5.00 km / 39:15 (7:51/km) · **HR 134/149 = gate MET, −14 bpm vs 12/16** · cadence 160 (still under 166) · RPE 4 · shin clean #77. **Threshold gate 1 of 2.** **⚠️ Thu 12/24 Gym #16 upper STOPPED: right shoulder tweak from bench press (pain 1/10; 1 bench + 1 LPD set done) → `logs/sessions/2026-12-24_gym_upper.md`. Next gym = shoulder rehab session, see GYM CHANGE 2026-12-26 below.** · Fri 12/25 REST (user) → `logs/sessions/2026-12-25_rest.md` · **Sat 12/26 easy 5 k AM STAGED → `logs/sessions/2026-12-26_run.md`** · **Sun 12/27 easy 6 k HR ≤150 = gate 2 → quality back Tue 12/29.** xlsx synced through 12/24 (Gym #16 = Body note only, its 2 sets have no reported reps; next Lifting 791, sheet formulas extended to row 1601 on 12/23 · Running 46 · Body 90 · Weekly 37; superseded, see 12/26); dashboard synced (Gym #15 + 12/23 run). Jan 2 CHECK holds.
- **🩹 GYM CHANGE 2026-12-26 (user, right shoulder): NO BENCHING OR INCLINE until at least Sat 2027-01-09.** Press slots become rehab: **Bench → Lock 3 (1×15 per position) + seated external rotation 1 kg 2×10/side @ RPE ≤6** · **Incline DB → slow banded bench, no weight, 3×6 at 5 s down / 5 s up**. **Dead hang 3×20 s ends every gym session from now on.** Afterwards **Flat DB Press replaces barbell Bench Press for good** (start 7/DB 3×10, pain 0; Incline one session later). Never prescribe barbell bench. All older "Next gym" bench and incline numbers in this file are void. Goal 2 (bench 144 kg × 1) unchanged. **Flat DB Press counts toward the bench goal as its barbell equivalent (user, 2026-12-26): one dumbbell × 2 ÷ 0.83 (= × 2.41).** Source: Saeterbakken 2011, dumbbell 1RM 17% under barbell. Log it as `Flat DB Press`, load per dumbbell; the dashboard converts it. **First rehab session done Mon 12/28 → `logs/sessions/2026-12-28_gym_upper.md`** (Dead Bug replaces HKR and the dead hang keeps feet down until one pain 0 session; pain on a lift ends it). **Lock 3 + external rotation 3–4 days/wk in total, at home on non-gym days (~8 min).** Incline push-up 2×10 from Mon 2027-01-04 at pain 0.
- **📍 STATUS 2026-12-26 (Sat, 13:00):** Fri 12/25 REST (Strava empty). **Sat 12/26 easy 5 k + home shoulder rehab STAGED, not reported yet** → `logs/sessions/2026-12-26_run.md`. **Sun 12/27 long easy 6 k STAGED → `logs/sessions/2026-12-27_run.md`** (HR ≤150 whole run = threshold gate 2 of 2; quads/calves ≥2 → REST) + Sunday PM audit and review. **Mon 12/28 Gym #17 shoulder rehab STAGED.** Tue 12/29 quality only if gate 2 is met; its type is set in the Sunday review (threshold @ 10.7 km/h vs test-week sharpener, because Sat Jan 2 is the 5K CHECK). **xlsx synced through 12/25 (next Lifting 791 · Running 46 · Body 91 · Weekly 37); dashboard current, no new sessions.**
- **📍 STATUS 2026-12-27 (Sun, 03:00):** **✅ Sat 12/26 easy 5 k + first home rehab DONE** → `logs/sessions/2026-12-26_run.md`: 5.01 km / 39:49 (7:57/km) · **HR 143/157, RPE 7, woke tired** (+9 bpm vs 12/23 = fatigue; belt not lowered at HR 148) · **cadence 164 (155 → 160 → 164)** · shin clean #78 · calf/quad 1 · external rotation 1 kg too heavy (RPE 7/8). **Threshold gate still 1 of 2.** **Sun 12/27 6 k changed: belt 7.0 flat, afternoon, REST if slept <6 h or still tired.** Mon 12/28 Gym #17 rehab. **User is not counting kcal now → no kcal/protein lines in the forms, do not ask.** **xlsx + dashboard synced through 12/26 (next Lifting 791 · Running 47 · Body 92 · Weekly 37).**
- **📍 STATUS 2026-12-27 (Sun PM):** **✅ Sun 6 k DONE** → `logs/sessions/2026-12-27_run.md`: 6.01 km / 50:22 (8:23/km) · **HR 142/153 = gate 2 MISSED by 3 bpm** · RPE 6 · cadence 157 · shin clean #79 · **calf/quad 2/2** · right shoulder 1.5/10 (1 on 12/24). Week Dec 21–27: **3 runs / 16.0 km (first full run week of Block 4)** · 1 bike · 1 gym + 1 stopped. Review + audit in session_log. **Threshold gate still 1 of 2 → Tue 12/29 easy 5 k STAGED → `logs/sessions/2026-12-29_run.md`** (belt 7.0, step down at HR 148, quads/calves ≥2 → REST). **Mon 12/28 Gym #17 rehab STAGED.** **🔁 5K CHECK moved Sat Jan 2 → Fri Jan 8 (user); ATTEMPT → Sat Feb 6, last CHECK → Sat Mar 6. Two-week table in session_log.** **xlsx + dashboard synced through 12/27 (next Lifting 791 · Running 48 · Body 93 · Weekly 38).**
- **📍 STATUS 2026-12-28 (Mon):** **✅ Gym #17 shoulder rehab DONE** → `logs/sessions/2026-12-28_gym_upper.md`: 13 working sets · 2390 kg · avg RPE 6.92 · every rep done · **right shoulder 0.5/10 (1.5 on 12/27), not 0 yet** · LPD 25 and Row 25 gates MET · external rotation 1 kg 2×10 @ 6/6 · shin clean #80. **Next gym (Gym #18 Fri 1/1):** all rehab work, dead hang (feet down), LPD 25 4×10, Tib 6.8 3×24, Dead Bug 3×10/side **HOLD** · Row **↑ 27.5 3×12 only at shoulder 0/10 on arrival, else HOLD 25**. **Tue 12/29 easy 5 k STAGED = threshold gate 2 → `logs/sessions/2026-12-29_run.md`**, no shoulder rehab that day (next one Wed 12/30). **xlsx + dashboard synced through 12/28 (next Lifting 804 · Running 48 · Body 94 · Weekly 38).**
- **📍 STATUS 2026-12-29 (Tue):** **🚲 Long climb ride DONE 11:58, replaced the easy 5 k** → `logs/sessions/2026-12-29_bike.md`: 48:54 · **avg 163 W / max 376 · 87 rpm** · HR 163/178 · ~37 min at HR ≥162, ~12 min ≥172 · **same watts as 12/21 (164 W, 24 min) for twice as long** · **RPE 8 · shin clean #81 · quads/hip flexors 2.5 · right shoulder 0/10**. This is the week's one ride → **no 4×4 on Fri 1/1** (still owed; note watts per rep on Wed 1/6). **🔁 Swapped 12/31 (user): Thu 12/31 = Gym #18 rehab → `logs/sessions/2026-12-31_gym_upper.md` · Fri 1/1 = the run.** **Threshold gate still 1 of 2 → Fri 1/1 easy 5 k + 4 strides = gate 2, STAGED → `logs/sessions/2027-01-01_run.md`** (HR ≤150 until the strides; quads or calves still ≥2 that morning → 4 k, no strides). **Wed 12/30 REST + home rehab STAGED → `logs/sessions/2026-12-30_rest.md`**. **Dashboard page v42 has an "Engine" number (estimated VO₂ max: 35.2, best 40.1 on 7/22, a 20:00 5K takes 49.8). Indoor rides count in it (user, 12/29): average watts against heart rate, × 0.85 to match running.** It moves when a run with average HR is added to the run log or a ride to `ride_log.csv` (new column `machine_hr` = average HR over the machine's own minutes, from the Strava HR trace); name interval runs Threshold, Tempo, Interval, Sharpener or TT so it skips them. It may read slow runs 0.5–1 point low: check it against the 5K on Fri 1/8 before changing the formula. Yardstick only. **xlsx + dashboard synced through 12/29 (next Lifting 804 · Running 48 · Body 95 · Weekly 38).**
- **📍 STATUS 2026-12-31 (Thu):** **✅ Gym #18 shoulder rehab DONE** → `logs/sessions/2026-12-31_gym_upper.md`: 13 working sets · 2480 kg · avg RPE 6.31 · **right shoulder 0/10 all session = first pain 0 gym since 12/24** · LPD 25 and Row 27.5 gates MET · dead hang feet down RPE 6/7/8 (over the cap) · shin clean #82. **Next gym: Gym #19 LIGHT** (Lock 3 1×15 · external rotation **↑ 2×15** · Row 25 2×12 · Tib 6.8 2×20 · Dead Bug 2×10/side · dead hang feet down ≤6; no pulldown, no press). **Load bumps wait for Wed 1/13 (first MAIN day): LPD ↑ 27.5 4×10 · Row ↑ 30 3×12** · Tib 3×24 and Dead Bug HOLD. **Fri 1/1 REST (user), run not done. 🔁 Swapped (user): Sat 1/2 long easy 6 k = threshold gate 2, HR ≤150 the whole run → `logs/sessions/2027-01-02_run.md` · Sun 1/3 Gym #19 LIGHT, STAGED → `logs/sessions/2027-01-03_gym_upper.md` · Mon 1/4 walk + incline push-up 2×10 at pain 0 (no gym) · Sat 1/9 = Gym #20.** Wed 12/30 not reported. **xlsx + dashboard synced through 12/31 (next Lifting 817 · Running 48 · Body 96 · Weekly 38).**
- **📍 STATUS 2027-01-02 (Sat):** **✅ Long easy 6 k DONE, outdoors** → `logs/sessions/2027-01-02_run.md`: 32:43 · **HR 145/159, 6:42 above 150 = threshold gate 2 MISSED** · **cadence 171 (best easy run of Block 4)** · RPE 5 · shin clean #83 · calf/quad 1 · right shoulder 0/10. **⚠️ Distance unverified:** the watch was in treadmill mode with no GPS, so 6.01 km and 5:26/km are a stride guess (about 4.7 km by heart rate). **Do not use that pace anywhere.** In the dashboard `log` CSV its avg HR is left blank on purpose, so the Engine number skips it (at 5:26/km it would jump far too high). **When the user gives the real distance:** correct it in xlsx Running row 48 and the run file, and put the dashboard avg HR (145) in only if Strava shows the right distance, because the page takes distance from Strava. **Tue 1/5 = easy 5 k, HR ≤150 (the 3×1 k is off)** · Wed 1/6 bike 3×4 min · **5K CHECK Fri 1/8 holds.** **Next: Sun 1/3 Gym #19 LIGHT, STAGED → `logs/sessions/2027-01-03_gym_upper.md`** + Sunday PM audit and week review · Mon 1/4 walk + incline push-up 2×10 at pain 0. **xlsx + dashboard synced through 1/2 (next Lifting 817 · Running 49 · Body 98 · Weekly 38).**
- Nutrition: maintenance (uni ridden 2650–2700 · non-uni ~2400 · bike day ~2650–2700 · protein 155–165). Open: resume cut to 73? semester re-peg in Jan.

---

## ✅ COMPLETED OVERRIDE — 2026-10-02: GOAL CHANGE → FASTEST 5K, SAT OCT 31, 2026 (DONE 10/31: 25:53 PR)

**Supersedes the 30K goal everywhere. User, 2026-10-02: "I am not going to be able to run the 30km — change the goal to run the fastest 5km the last day of October." Reason: SCHEDULE (confirmed 2026-10-02) — NOT injury, shin fine. Oct 31 is a SOLO TIME TRIAL, not an official race.**

- **❌ 30K Oct 11 — DROPPED 2026-10-02.** Sub-3:10, the goal-pace addendum, the 6:20 rehearsal, the finishing-problem framing: all DEAD. Do not resurrect without the user saying so.
- **🎯 ACTIVE GOAL: fastest possible 5K, SAT OCT 31, 2026 (29 days out at set).** Primary **sub-27:00 (5:24/km)** · stretch **PR sub-25:58 (5:12/km)** · floor **sub-28:00 (5:36/km)**. Stretch opens only off the **3 K TT — moved Fri 10/16 → Tue 10/20 → Wed 10/21 PM / Thu 10/22 (gaps + travel)**: **≤15:05 → PR attempt · 15:05–15:45 → sub-27 confirmed · >15:45 → race sub-28.** **✅ TT RAN Wed 10/21 (road): 15:00 moving / 15:42 elapsed (5:00/5:00/5:01, ~43 s standing at 1.5 k), RPE 8, max HR 198 → sub-27 CONFIRMED, PR door AJAR (borderline + rest). Fresh 5K est. ≈ 26:10–26:40. **❌ PR CLOSED 10/23: 4×1 k ran Fri AM (road) → `logs/sessions/2026-10-23_run.md`: 5:21 / 5:00 (hot, HR 191) / 5:35 fade, stopped / rep 4 not run, RPE 10. → 🎯 RACE TARGET sub-26:40 (5:20/km, laps 2:08, lap 1 never under 2:06, push from 3 k). Fresh 5K est. ≈ 26:20–26:50.**
- **Why these numbers:** 5K PR 25:58 (5/8, May fitness). 9/25 benchmark: 8 k at 5:42 moving / core 5:57 @ HR 175, RPE 9, best 5K inside it 29:08 with stops → Riegel puts today's fresh 5K ≈ **27:30–27:45**. Block 2 had **zero speed work** → first 3–4 weeks of intervals return fast. The engine is built (32 km/wk, RHR 43–45); this is a **SHARPENING** block, not a building block.
- **Shape: 4 run / 2 cali / 3 rest, same class-fitted template.** Tue = **VO2 intervals** (track, Ballerup Atletikbane) · Thu = easy + strides · Fri = **threshold** (PM, after upper-only cali) · Sun = long **easy 10–12 k** (aerobic support, no pace work). Volume **~30–31 km/wk** (≈ flat, intensity is the new load). Race week cuts Fri cali — race is Saturday.
- **⚠️ TIBIA STILL GATES EVERYTHING — and speed is new load.** Faster strides = higher peak force per strike; the bone has never seen interval work this block. **Ramp: strides → 400s → 800s → 1 k.** Any pinpoint shin pain → stop the session, back to easy, flag it. **Engine ≠ chassis still applies.**
- **⏱️ SOLO TT → run it on the TRACK (Ballerup Atletikbane, 12.5 laps).** Flat, no traffic lights (9/25 lost ~86 s to stops on road). Lap splits: sub-27 = **2:10/400** · PR = **2:05** · sub-28 = **2:14**. 3 K TT (now Wed 10/21 / Thu 10/22) same track, 7.5 laps. **Date is moveable ±1 day for wind/rain — it is a TT, the conditions are ours to pick.**
- **Easy runs unchanged:** HR ≤150, cadence ≥166 metronome, no pace number. Metronome **off** for quality reps (cadence at 5K pace is naturally high).
- **🏋️ NORMAL GYM from 2026-10-05 (user joined) — replaces the cali park** (park status for Fri still unconfirmed). Same slots Mon + Fri AM, same rules: **legs RPE 6 cap**, Fri **upper only**, slow-steady bump gate, **tibialis every gym day** (now loadable — **6.8 kg 3×15 @ RPE 7 on 10/15 → RPE 6/5/5 on 10/22 → next 6.8 kg 3×20**; 5 kg had failed 10/5). Gym #1 10/5 seeded ~85% May/Jun; live loads + bumps → latest `logs/sessions/*_gym_fullbody.md`. `workouts/cali_fullbody.md` dormant unless the park returns.
- **Nutrition: maintenance unchanged** (uni ridden 2650–2700 · non-uni/no-bike ~2400 · protein 155–165). No cut into a sharpening block.
- **Full 4-week table → `logs/session_log.md` § "GOAL CHANGE 2026-10-02 — 5K OCT 31".**
- **📍 STATUS 2026-10-23 (Wk 3):** ✅ 3 K TT Wed 10/21 (15:00 moving → sub-27 confirmed). ✅ Thu 10/22 Gym #3 upper (all gates met). **✅ Fri 10/23 4×1 k PR decider PARTIAL (ran 08:18, ~40 h post-TT, likely unfuelled): 5:21 / 5:00 / 5:35-fade / DNF, RPE 10, shin #54 → PR CLOSED, race sub-26:40.** **✅ Sat 10/24 Gym #4 upper DONE (moved from Mon; 3376 kg, avg RPE 6.85, shin #56)** → Sun 10/25 REST (8 k skipped, user's call) → race week: **Mon 10/26 easy 5 k AM (calf ≥2 → REST)** · **Tue 10/27 3×1 k @ 5:20 (ceiling 5:18)** · Wed REST · Thu 4 k + 4 strides · Fri REST · **Sat 10/31 race.** **Pattern: every quality session ran hot; on 10/23 it cost the session (rep 2 5:00 vs 5:08 ceiling → fade → DNF). Race-day governor = 2:08 laps, lap 1 never under 2:06. Re-state the ceiling before every rep session AND the race.** **✅ Thu 10/29: easy+strides+2×400 (~2:05/2:04 GPS — under the 2:06 floor again, opened ~4:45/km, RPE 6, shin #57) + Gym #5 upper (LPD 30 ran RPE 9/8). Tue 10/27 3×1 k skipped. → Fri 10/30 REST → `logs/sessions/2026-10-30_rest.md` → Sat 10/31 RACE → `logs/sessions/2026-10-31_race_5k.md` (start on 200 m line, first 200 = 1:04, laps 2:08).** **🏁 ✅ SAT 10/31 RACE DONE: 25:53 = NEW PR** (−5 s vs 25:58; km 5:09/5:21/5:16/5:14/4:52, HR 186/198, didn't push from 3 k → ~10–15 s left). **10/23 'PR closed' was a false-slow read — never close a door off a compromised session.** **P5 = 5:11 → T 5:31 · I 5:08. BLOCK 4 LIVE from Mon 11/2.** Next gym bumps (post-race): Bench HOLD 27.5 4×8 · Lat PD HOLD 30 4×10 · Incline 7/DB 3×10 · Barbell Row 25 3×12 · Tib 6.8 3×20 · HKR HOLD 3×12. Kcal tracked intermittently — ask once, log "not tracked" if absent, never nag.

- **⏭️ NEXT: BLOCK 4 — MONTHLY 5K CYCLES from Mon Nov 2 → `docs/block4_monthly_5k.md` (built 2026-10-23, user: "build it like that"). DORMANT until the race is done.** Recovery wk Nov 2–8 (~18 km easy) → 4-week cycles: 3 build weeks + test week. **🔁 2026-10-29 (user): 3 RUN / 1 BIKE / 2 GYM / 2 REST** — **one quality session a week (Tue)**, Thu easy+strides, **Fri gym upper AM + bike PM (easy, HR ≤140, 60→90 min, never converts into run km)**, Sun long easy; Wed + Sat REST. Run volume ~25→36 km/wk, **~36 is the ceiling this block** (was 4 runs/40). **A 5K ends every cycle (Sat): Dec 5 CHECK · Jan 2 CHECK (Christmas, slide ±1 wk) · Jan 30 ⭐ ATTEMPT · Feb 27 CHECK.** CHECK = train through · ATTEMPT = taper + picked conditions. Check within 15 s of PR → next is an ATTEMPT. Paces reset off each 5K: T = P5 + 20 s · I = P5 − 3 s · easy HR ≤150, no pace number. Bands are CEILINGS. Open: resume cut to 73? semester re-peg in Jan.

---

## ⚠️ SUPERSEDED OVERRIDE (2026-10-02, 30K dropped) — 2026-08-31: BLOCK 2 RE-CUT (race Sun Oct 11, 2026 — 6 weeks out)

**Supersedes the 2026-07-17 and 2026-07-27 overrides below on every point it touches. Kept for history; the 5K override above wins every tie.**

- **34-day dark gap Jul 29 → Aug 30. ~2 runs total in 5 weeks.** Longest run of Block 2 is still **8.01 km** (7/19). Longest ever 18 km (6/22), now stale.
- **🎯 ACTIVE GOAL RESET: 30K in sub-3:10 (6:20/km), Sun Oct 11, 2026.** Stretch = sub-3:00, opens only if the 8 k benchmark clears — **moved Fri Sep 18 → FRI SEP 25 on 2026-09-15 for illness.** **❌ sub-2:50 RETIRED 2026-08-31** — it required the volume the gap ate. If any doc still says "sub-2:50", it is stale — fix it. **Binding constraint: peak long ≈ 22 k, race is +36% over longest. This is a FINISHING problem first, a pace problem second.**
- **❌ THE WAITER JOB IS OVER. User is not working (confirmed 2026-08-31).** The entire 7/27 restructure was built on it. **Steps DEMOTED Tier 1 → Tier 3.** The >22 k-step gate, the two-consecutive-25 k rule, and "run before the shift" are all **DORMANT** (kept, not deleted — the job may return). Recovery budget is much larger; mornings are free.
- **🏫 CLASS SCHEDULE replaces the shift schedule.** Mon 12:00–17:00 · Tue 08:00–12:00 · Wed 08:00–12:00 · Thu 08:00–12:00 · **Fri/Sat/Sun free.**
- **🤸 GYM = CALISTHENICS, 2×/wk at fixed slots: Monday AM + Friday AM. SELF-PROGRAMMED — clarified 2026-08-31, Claude writes the session.** (Initially recorded as a coached class; it is not.) **Prescribe from `workouts/cali_fullbody.md`** — full body, upper-dominant, 28 working sets, ~60 min, with regression↔progression ladders per movement. The barbell `upper_A/upper_B/lower_A/lower_B` files are **DORMANT** (no loaded squat/RDL/leg press available).
  - **⚠️ LEGS ARE RPE 6 HARD-CAPPED ON EVERY CALI DAY.** Monday precedes Tuesday's run; Friday precedes Sunday's long run. There is no week in this block where sore legs are acceptable. Upper carries all the intensity. **Do not "fix" the low leg volume — it is deliberate. Running owns the legs.**
  - **Bodyweight progresses by LEVERAGE, not load.** Same slow-steady gate: all sets at top of range AND every set RPE ≤7 → advance ONE step on the ladder. Reps before leverage.
  - **Tibialis Raise 3×20 BW on BOTH cali days, non-negotiable** — anterior tib is the bone armor, the tibia gates the block, and nothing else in the session (or in running, or in walking) trains it. If time runs short, cut from the bottom up; **D1 Tibialis Raise survives every cut.**
- **❌ CUT CLOSED 2026-08-31. BW 75.0 kg reached** (from 77.05 on 7/27, 77.6 at block start). Economy gain banked ≈ 5–6 s/km. **Eat maintenance ~2400 kcal/d** — the old 2700 was empirical *with ~44 km/wk of job walking inside it* and is now stale. **Protein 150–165 g (2.0–2.2 g/kg @ 75 kg)** — 2 kg came off partly unfuelled, lean mass is at risk. No deficit for the rest of the block: a 6-week volume ramp on 5-weeks-detrained legs cannot run in one, and bone remodelling wants fuel. Resume the cut to 73 post-race if still wanted.
- **⚠️ TIBIA STILL GATES EVERYTHING.** Shin reported fine 2026-08-31. Engine ≠ chassis: the aerobic system survived the gap far better than impact tolerance did. **Set distance by bone, not by breath.** Week A is 100% easy for this reason.
- **The lesson, again: this target died from a dark month, not from slow days.** Jul 1–16 killed the 50k; Jul 29 – Aug 30 killed sub-2:50. **Logging restarts Mon 2026-09-01 and is the countermeasure.**
- **🚲 BIKE COMMUTE = TIER 1 LOAD — disclosed 2026-09-07. 24 km every uni day (12 each way), uni = Mon/Tue/Wed/Thu → 96 km/wk, ~4–5 h.** Was unmodeled; this is the waiter-job error repeating, so it is logged (`Bike km:` in every PM block), never filed as transport. **Zero bone cost — non-impact, does not spend the tibia budget**, and it partly explains why the engine keeps auditing ahead of the chassis (the dark month cost ~1 bpm because cycling held the aerobic system). **Cost is quads/hip flexors/systemic recovery, Mon–Thu, exactly where the loaded days sit.** Rules: commute rides **easy Z1**, especially before a PM run · **do NOT add running km because of the bike** (bone sets running distance) · **do NOT cut it either** (free aerobic volume, and this is a finishing problem) · **Sat/Sun are bike-free — the long run stays protected, keep it that way.** ⚠️ **kcal corrected: ~2400 was stale — it subtracted the job's walking and never added the bike. Uni days ~2650–2700 · non-uni ~2400 · Sunday long ~2700 · protein 155–165 g.** Explains BW 75.85 flat 9/5–9/7 on +937/+93 kcal days. Flag: quad/hip-flexor DOMS ≥2 on a run morning, or Tue/Thu pace drifting at held HR → bike is eating the runs. Detail → `logs/session_log.md` § "BIKE COMMUTE".
- **🏞️ TRAINING VENUE IS A CALISTHENICS PARK — bars only. No dumbbells, no bands, no rings, NO ASSISTANCE OF ANY KIND (confirmed 2026-09-07).** Never prescribe assisted/banded/loaded variations. **B2 slot settled: a SECOND PUSH-UP BLOCK, 3×6–10 @ RPE 7 at one bar setting EASIER than A1** (seed setting 3) — it runs on pre-fatigued triceps and advances only when A1 advances. ⛔ **Rejected and closed: pike push-ups, dips of every kind, close-grip/diamond push-ups.** Do not re-propose them. Push/pull set balance stays **7/7**. ⚠️ Consequence: no overhead/vertical pressing in the block — irrelevant to Oct 11, revisit post-race. Detail → `workouts/cali_fullbody.md`.
- **📌 GATED GOAL-PACE ADDENDUM (2026-09-06) — ⚠️ BENCHMARK DEFERRED Fri Sep 18 → FRI SEP 25 (2026-09-15, illness). Does NOT open before Fri Sep 25; nothing above HR 150 until then. Wk C is 100% easy.** Race pace 6:20/km ≈ **HR 160–168**, and as planned he reaches Oct 11 having never run a step there (only intensity data is Madrid, all-out, HR 180). Fix = **~8 km of goal pace total, placed INSIDE the two longest runs** — no extra sessions, no extra impact days: **Fri Sep 25** (was Sep 18) 8 k benchmark (**≤5:50/km → sub-3:00 opens · 5:50–6:10 → sub-3:10 confirmed · >6:10 → race conservative**) · ~~Sun Sep 27 long 18 k~~ **✅ 13 k done 9/27: 10 easy + final 3 k 6:06 @ HR 170 (kicked, not held) — race-pace HR on fatigue ≈ 171, not 163–168** · **Sun Oct 4** long ~~22 k~~ **16 k = 11 k easy + final 5 k @ 6:20 HOLD**, full kit/fuel rehearsal. **✅ Benchmark ran Fri 9/25: 5:42 moving / core 5:57 @ 175 → sub-3:10 CONFIRMED, sub-3:00 CLOSED.** **Any pinpoint shin pain VOIDS the whole addendum. Nothing above HR 150 before Sep 25.** Detail → `logs/session_log.md` § "ADDENDUM 2026-09-06".
- **🎵 CADENCE — METRONOME 166 ON EVERY RUN, AND THE PACE-LINKAGE IS NOT SOLVED (re-opened 2026-09-08).** Cued runs hit 166 / 166 / 167 / 167 at **7:08–7:18/km**, then **9/8 ran 8:01/km and came in at 163 — the first cued miss.** The cue was never tested below ~7:20/km; at genuinely slow easy pace the stride overrides the beat. **This is a bone lever, not cosmetic** — 163 vs 167 over a 12–22 k long run is real added impact per strike, and the tibia gates the block. ⇒ **Metronome 166 on every run including every long run. At slow paces match the beat by SHORTENING STRIDE, never by speeding up — if cadence drifts, slow the legs and hold the turnover.** ⛔ **Never re-test the uncued case; 9/2 already ran that experiment (160) and it failed.** ⚠️ **Every long run opens at ~7:50/km — exactly the pace that produced 163. Watch it on all of them.** ⚠️ **9/11 did NOT close it: cadence 166 came at 7:22/km against an open-at-7:50 prescription — 28 s/km hot, back inside the band where the cue always works. A CADENCE HIT ONLY COUNTS IF THE PACE INSTRUCTION WAS OBEYED — check pace first; under ~7:40/km the data point is void.** ⚠️ **The opening-pace correction decays after exactly one run (9/7 hot → 9/8 obeyed → 9/11 hot). RE-STATE IT ON EVERY LONG RUN; it does not stick on its own.** **🔁 SUPERSEDED 2026-09-29 (user-approved): re-stating failed 4 runs straight (9/24, 9/27, 9/29 = 6:43–6:45 openings). EASY RUNS ARE NOW HR-GOVERNED — HR ≤150 + cadence ≥166, NO pace number. The easy section of the LONG run keeps a floor: not faster than 7:30/km (protects the goal-pace finish). 9/29 showed 7:00 @ HR 145 is genuine Z2 now.**
- **⚠️ RPE IS A BREATH SIGNAL; DISTANCE IS SET BY BONE.** Recorded 2026-09-06 after a 10 k at RPE 4 with *"could have done 15 km chill"*. **Do not raise a long run because an easy run felt easy** — the clean shin checks are the *product* of the conservative ramp, not a licence to abandon it. When the engine is ahead, the lever is **compliance (run all 4 prescribed runs)**, never a bigger long run.
- **🤒 ILLNESS — first sick days 2026-09-12/13 (cost cali #4 + the Wk B 12 k long). NECK CHECK governs: above neck only (nose/throat/sneeze) → easy run, reduced distance, HR ceiling 140 · below neck (fever/chest/body aches/GI) → ZERO training until 24 h FULLY symptom-free, then ONE easy short run before anything loaded. Fever is a hard stop — myocarditis risk is not traded for a session. "Better than yesterday" ≠ clear.** ⚠️ **ILLNESS IS NOT DRIFT — do not treat two sick days like the Jul dark months. No make-up sessions, no clawed-back km; repeat, don't compress. Panic-compressing is the actual risk.** Re-entry = one easy SHORT run first, HR ceiling 140, distance set by bone — never a jump back onto the ramp where it stopped. Illness VOIDS the BW trend; make no kcal change on illness data. **Checkpoints are MOVEABLE, the bone is not: a benchmark run on a post-illness engine reads falsely slow and would retire a goal for the wrong reason — call it off the first clean AM, never off the calendar.**
- **Full 6-week block table, class-fitted weekly template, and Week A prescription → `logs/session_log.md` § "RE-PLAN 2026-08-31".**

---

## ⚠️ SUPERSEDED OVERRIDE — 2026-07-17: BLOCK 2 — SUB-2:50 30K (race Sun Oct 11, 2026)

**Two prior goals are DEAD. Do not resurrect either without the user saying so.**
- ❌ **50 km ultra (Aug 8) — ABANDONED 2026-07-17.** User called it after a 17-day dark stretch (Jul 1–16, cycling only, zero running) left an 18k ceiling 22 days from race day. See `logs/session_log.md` § "50 KM ULTRA BUILD — ABANDONED".
- ❌ **"Sub-2:20 30K" — RETIRED as physically implausible, 2026-07-17.** 2:20 over 30K = **4:40/km**; the user's HM PR is **6:09/km**. It required a 1:36 half / 20:57 5K. The number was naive addition (21.1 km in 2:09 → "30 km in 2:20"), never a pace conversion. **If any doc still says "sub-2:20 30K", it is stale — fix it.**

~~**ACTIVE GOAL: 30K in sub-2:50 (5:40/km).** Floor = sub-3:00.~~ **❌ RETIRED 2026-08-31 → sub-3:10. See top override.**

- **Why it's real (the core read — keep this in mind for every prescription):** the user's 5K PR (25:58 @ 5:12/km, 2026-05-08) predicts a **1:59 HM**; he actually ran **2:09:38**. ~10 min slower than his own speed says. **He is not slow — he is under-endured** (treadmill-trained, low volume). Riegel anchors disagree for exactly this reason: 5K → 2:53 30K, HM → 3:08. **The spread IS the deficit, and volume is the lever that closes it.** Sub-2:50 ≈ a 1:57 HM by October = collecting endurance already paid for, not building new top-end speed.
- **Therefore: consistent weekly volume > any hero session.** This target dies from dark weeks, not from slow days. Jul 1–16 is the cautionary tale.
- **❌ DORMANT 2026-08-31 — JOB OVER, user not working. Kept only in case it returns.** ⚠️ THE JOB IS A TRAINING LOAD — added 2026-07-27. User is a WAITER: 12 000+ steps on a rest day, 17–30 k on a shift day.** W1 measured 78.5 k steps / 6 days ≈ **~44 km walked vs 16 km run** — the job is ~2.75× the running distance and ~3.3× the foot strikes, and it was completely unmodeled when the plan was built. **Bone: fine, arguably protective** (habitual ~1.2× BW loading; shin clean 8 straight checks). **Soft tissue + systemic recovery: this is the real cost** — calves/Achilles/feet never unload, 8 h standing = zero recovery hours, a "rest day" is still ~9 km on hard floors. Never read steps as a NEAT/kcal footnote again; **steps are Tier 1 LOAD** (see hierarchy below). Full analysis + rules → `docs/running.md` § JOB LOAD.
- **❌ CUT CLOSED 2026-08-31 at BW 75.0 — maintenance ~2400 to the race. The text below is superseded.** ~~Nutrition: CUT RESUMES.~~ 77.6 → ~73 kg ≈ 5.9% BW ≈ **2–3% running economy ≈ 8–10 s/km ≈ 4–5 min over 30K** — roughly a third of the gap to 2:50, from the kitchen. Slow cut 0.3–0.5 kg/wk through the base weeks → **maintenance for the final 3–4 wks + taper** (no deficit while sharpening). ⏸️ **NOT started as of 2026-07-17** — re-entry week eats maintenance (~2700); start once the running rhythm holds. See Nutrition baselines below (now live again).
- **Lifting: maintenance, slow-steady.** Running owns the legs. Bump gate = ALL sets at top of rep range AND every set RPE ≤7 → smallest increment. Reps before load. See "Progression rule" below — the **slow-steady rule is ACTIVE; the aggressive double-progression text is DORMANT**, user reconfirmed 2026-07-17.
- **⚠️ TIBIA GATES EVERYTHING.** Right-tibia stress-fx watch (May–Jun) rehabbed clean, but it is the standing constraint. Pinpoint bone pain = STOP. **Engine ≠ chassis:** cycling held his aerobic system (~70–80% transfer) but zero impact tolerance — **runs will feel easy before the bone is ready. HR/RPE are not the limiter; impact tolerance is. Set distance by bone, not by breath.**
- **⚠️ Legs untrained since 2026-05-19** (never trained in the whole 50 km build). Cycling quads ≠ trained quads. Seed very light, keep off run-adjacent days, expect DOMS.
- **Open miss carried from the ultra build: cadence.** Parked 161–164 all build; hit 166 once (6/28) at fast pace only, then regressed to 159. Turnover is pace-linked, not habitual. Still unsolved.

---

## What this repo is

Personal training log. **Now: Block 4 — monthly 5K cycles, Nov 2 2026 → Mar 7 2027 (`docs/block4_monthly_5k.md`).** Last block: fastest 5K Oct 31 → **25:53 PR**. History: Block 1 11-Week Hypertrophy (Apr 27 – Jul 12) → 50 km ultra detour (Jun 4 – Jul 17, abandoned) → Block 2. Bridge from Madrid HM 2026-04-26 (2:09:38).

User: solo runner + calisthenics, novice/early-intermediate strength tier, **BW 75.0 kg (2026-08-31)**. **Long-term: 5K sub-20:00 first (yardstick 15:00), then bench, pull-ups, row (see § LONG-TERM GOALS). Block goal: keep lowering the 5K through monthly checks (PR 25:53, ⭐ attempt Feb 6) at maintenance kcal — see top override.** Not currently working; classes Mon 12–17, Tue–Thu 8–12.

---

## Repo layout

```
PLAN.md                     — 11-week phase structure, baselines, week-by-week
README.md                   — overview + repo map
workouts/{upper_A,lower_A,upper_B,lower_B}.md   — session prescriptions
docs/{running,nutrition,handoff}.md             — supporting plans
logs/training_log.xlsx      — master data log (sets, reps, weight, HR, body)
logs/session_log.md         — daily narrative journal, per-week schedule
scripts/{build_log,progression_check}.py        — workbook tooling
```

**Source of truth for current week's schedule and bumps:** `logs/session_log.md`. PLAN.md is the static plan; the session log carries swaps, bumps, and locked subs.

---

## Weekly schedule — Block 2 ✅ LOCKED (re-cut 2026-08-31, CLASS-fitted)

**4 run / 2 cali / 3 rest.** Pegged to classes (Mon 12–17, Tue–Thu 8–12, Fri–Sun free) and the two fixed cali class times.

| Day | Class | Session | Timing |
|-----|-------|---------|--------|
| Mon | 12:00–17:00 | **Cali gym — no run** | AM, pre-class. + Tibialis Raise 3×20 |
| Tue | 08:00–12:00 | Run easy Z2 | PM ~13:00, post-class |
| Wed | 08:00–12:00 | **REST — full** | — |
| Thu | 08:00–12:00 | Run easy Z2 — **shortest run** | PM ~13:00, post-class |
| Fri | free | **Cali gym AM + Run PM** | gym class AM, run ~16:00. + Tibialis Raise. **Checkpoint slot — deferred to Fri Sep 25** |
| Sat | free | **REST — full** | long-run primer; the one genuinely free night for a pre-midnight bedtime |
| Sun | free | Run — **LONG** | **AM**, free morning |

Max 2 consecutive loaded days. Long run always off a full rest day. Same proven shape as the 7/27 template, re-pegged from shifts to classes.

> **DORMANT — shift-fitted template (2026-07-27), superseded 2026-08-31 when the job ended:**

<details><summary>old shift-fitted template</summary>

### ~~Weekly schedule — shift-fitted (2026-07-27)~~

**4 run / 2 lift / 3 rest.** Full plan + week-by-week km → `docs/running.md`.

**Shift schedule (supplied 2026-07-27):** Mon 17:30–23:00 (5.5 h) · Tue 11:00–17:00 (6 h) · **Wed 13:00–22:00 (9 h ← longest)** · Thu 17:30–23:00 (5.5 h) · **Fri/Sat/Sun OFF.** 26 h/wk, all Mon–Thu.

| Day | Shift | Session | Timing |
|-----|-------|---------|--------|
| Mon | 5.5 h eve | **REST — full** | post-long, on a work day |
| Tue | 6 h midday | Run easy Z2 **+ Gym Legs (light)** | **POST-shift ~18:00** — never before |
| Wed | **9 h longest** | **REST — full** | biggest step day of the week |
| Thu | 5.5 h eve | Run easy — **shortest run of the week** | **pre-shift ~13:00** (follows Wed's 9 h → easy+short by rule) |
| Fri | **OFF** | Run — **quality from W5** (easy W1–4) **+ Gym Upper** | free day, best-recovered. Checkpoint slot W4/W8 |
| Sat | **OFF** | **REST — full** | long-run primer |
| Sun | **OFF** | Run — **LONG** | free morning, unobstructed |

**Why revised (2026-07-27):** old template (Mon Legs · Tue/Wed run · Thu Upper · Fri REST · Sat run · Sun LONG) opened a 4-day unbroken load block and ran **Sat easy + Sun long back-to-back** — the goal-critical session always landed on tired legs, on top of a 20 k-step job. That pair failed Jul 25–26 (Sat RPE 7 on a 5 k → Sun long skipped → Mon 7/27 rest). New shape: same km, same session count, **3 full rest days (2 of them on work days), max 2 consecutive loaded days, long run off a rest day off a work-free Saturday.**

- **Rest lands Mon + Wed + Sat.** Wed is non-negotiable — it is the 9 h shift and the biggest step day.
- **Legs never precedes a shift.** Tue Legs runs *after* the 17:00 finish. **Tuesday is the one deliberate run-after-standing exception** (no usable pre-shift window, wide-open evening) and is therefore always the *easy* run, never quality.
- **Quality is Friday, not Thursday** — Thursday follows the 9 h Wednesday and would break the >22 k-steps rule. Fri is work-free, follows the shortest shift, and has Sat rest between it and the long.
- **Circadian, honestly:** Mon/Wed/Thu finish 22:00–23:00 → **a 1–2am bedtime those 3 nights is structural, not a discipline failure. Do not nag it.** The only night worth targeting is **Saturday** — no shift Sat, no shift Sun, and it's a rest day, sitting directly before the block's most important session.
- **Standing Calf Raise DROPPED W2–W4** (reassess W5) — 15+ km/day of loaded walking already trains soleus/gastroc to failure; it had stalled at 20 kg; and the 7/27 AM check showed every leg tissue clearing to ≤1 after two rest days **except calf, which held at 2.** **Tibialis Raise stays every Legs day, non-negotiable** (anterior tib = bone armor, walking does not train it).

> Dormant: 50 km build schedule (3 gym / 3 run, Sat LONG driver) — goal abandoned. Block-1 hypertrophy schedule (Mon Upper A · Tue Lower A · Wed REST · Thu run · Fri Upper B · Sat Lower B · Sun run) — block over.

</details>

Always read `logs/session_log.md` for the active week before prescribing today's session.

---

## How to prescribe a session

1. Read `logs/session_log.md` → find today's date → confirm planned session (incl. swaps).
2. Read the matching `workouts/<session>.md` for sets/reps/RPE/form cues.
3. Pull last-session loads + bump notes from `logs/session_log.md` ("Next session bumps:" lines).
4. Apply progression rule below. Output table: exercise, sets×reps, RPE, **starting load this session**, notes.

### Progression rule — SLOW STEADY ✅ ACTIVE (user directive 2026-06-10, reconfirmed 2026-07-17)

User, verbatim: *"I want a slow steady increase in the gym so it compounds over time and I have some incredible gains along the next few years with 0 injuries."* Multi-year horizon, zero injuries. **This governs. Do not prescribe aggressive bumps.**

- **Bump gate:** ALL sets at the TOP of the rep range **AND** every set RPE ≤7 → then the **smallest available increment** (+2.5 kg compound, +1 kg/DB isolation). A set creeping to RPE 8 = not yet; hold the load and clean it.
- **Reps before load.** One variable at a time. Rep-range progression preferred before load bumps on isolation.
- **Never re-open at a load that produced RPE 9+** (e.g. 35 kg pulldown, 6/10 — restart below it).
- **No aggressive mid-session bumps.** Autoregulate up only if RPE is clearly under target.
- **Off a layoff: seed conservative, autoregulate up. Loads landing under prescription = EXPECTED, not a flag.**
- Reps stall 3 sessions same weight → vary rep range OR drop 5% and rebuild.

> **DORMANT — aggressive double progression** (superseded 2026-06-10, do not use unless the user explicitly asks to push): top of rep range across all sets → +2.5 kg compound / +1–2 kg isolation next session, no waiting; first set RPE <7 → bump mid-session.

### Intensity techniques (Wk 5+)

Drop sets, myo-reps, lengthened partials. Isolation only Wks 5–7. Compounds Wk 8+. See PLAN.md §Intensity.

---

## Locked exercise subs — ⏸️ DORMANT 2026-08-31 (barbell gym gone; see `workouts/cali_fullbody.md` §Substitutions for the live list)

### ~~Locked exercise subs (do not suggest swaps)~~

Upper A: **Pec Deck** (vs Cable Fly), **Face Pull** (vs Rear Delt Fly), **DB Curl** (vs Hammer).
Lower A: **Lying Leg Curl** (vs Seated).

Other movements: subs in workout file's Substitutions table are fair game.

---

## Logging conventions

**Two-touch daily logging:** AM (on wake) + PM (before bed). Standardized templates in `logs/templates/{session,daily,weekly}.md`. Don't freeform.

- **AM block (every day):** BW AM (kg), sleep h + quality, RHR + Δ vs baseline, motivation, energy, stress, DOMS map, joint flags. ~60 sec. **BW is logged AM only — never ask for or log BW in the PM block.**
- **PM block (every day):** workout result if lifting, day macros total. ~3 min.
- **Lifting day** → fill `templates/session.md` (locked prose-block format) → save filled file as `logs/sessions/YYYY-MM-DD_<session>.md` (e.g., `logs/sessions/2026-05-07_upper_B.md`).
- **Rest / run-only day** → `templates/daily.md` (AM block + PM block w/ run data + macros).
- **Sunday PM** → also fill `templates/weekly.md` (compliance scoreboard, volume by muscle, e1RM trend, body trend, decisions).
- **Data** (sets, reps, load, RPE, HR, BW) also → `logs/training_log.xlsx`.
- **Narrative + subjective** → `logs/session_log.md`. One bullet per day with summary + bumps + link to full filled log in `logs/sessions/`. Status: **DONE / PARTIAL / SKIPPED / MOVED / REST**.
- After every lifting session: explicit "Next session bumps:" line per lift in both the filled session file and the session_log.md bullet.

**BW measurement rule:** BW taken **AM only**, fasted, post-pee, same conditions daily. Logged in AM block exclusively. Use 7-day rolling avg for trend, ignore single-day spikes. Never request or record evening/PM BW.

### Variable hierarchy (track this priority order)

**Tier 1 — log every session (PM block on lifting days):**
1. Working sets/muscle/week (volume = primary hypertrophy driver)
2. RPE/RIR per set (proximity to failure)
3. Load + e1RM trend (mechanical tension)
4. Protein g/kg BW (target 1.6–2.2 → 125–170 g @ 77.7 kg)
5. Kcal vs target — **slow cut: deliberate deficit ~−300/d, calorie-cycled** (see Nutrition baselines)
6. **❌ DORMANT 2026-08-31 (job over) — demoted to Tier 3.** ~~Steps + shift hours — LOAD, not NEAT (2026-07-27).~~ The waiter job is ~44 km/wk walked ≈ 2.75× the running. Gates: day >22 k steps → next run easy+short · two consecutive 25 k+ days → drop the week's shortest run, keep the long. Log every PM.

**Tier 2a — AM daily:**
7. BW AM (fasted, post-pee, conditions held constant)
8. Sleep h + quality
9. Resting HR (Δ vs 7-day baseline)
10. Motivation / energy / stress 1–10
11. Per-muscle DOMS 0–3
12. Joint/tendon flags

**Tier 2b — PM daily:**
13. Day macros total
14. Workout result (lifting days)

**Tier 3 — weekly/biweekly:**
15. Pre-WO meal timing + composition
16. Creatine 5 g/d compliance
17. Hydration L, caffeine, alcohol
18. Body circumferences (biweekly Mon)
19. Photos front/side/back (biweekly)
20. HR drift on easy runs

### Nutrition baselines — ❌ CUT CLOSED 2026-08-31 · MAINTENANCE TO THE RACE

**LIVE TARGETS (2026-08-31 → Oct 11): kcal ~2400/d maintenance · protein 150–165 g (2.0–2.2 g/kg @ 75 kg) · creatine 5 g/d · carbs up on Sun long days.** BW 75.0 reached; the economy gain is banked. No deficit while ramping volume on detrained legs. Everything below is the superseded slow-cut spec, kept for the post-race resumption.

### ~~Nutrition baselines — SLOW CUT (2026-07-17, superseded 2026-08-31)~~

> **Un-paused 2026-07-17.** The 50 km build's "cut paused, BW gain expected" posture is DEAD. **The cut now serves the race goal** — 77.6 → ~73 kg ≈ 4–5 min over 30K (see top override). Deficit is intended; do not flag it as under-fueling.
> **⚠️ REVISED 2026-07-27 — later, smaller, cycled** (job load, see override): **starts W4 = Mon Aug 10, the down week** (was W3) · **deficit −300/d → ~2400**, not −400 · **calorie-cycled: maintenance ~2700 on shifts >18 k steps, deficit on low-step days** — same weekly deficit, far less recovery tax on the days that already cost the most. If the 7-day trend is flat 2 wks, then go −400.
> **Maintenance 2700 is EMPIRICAL, not estimated** — BW held 77.2–77.9 through W1 on 2 500–2 900 kcal *with* 17–23 k step shifts. The job is already inside the number; no upward correction owed.
> **Two timing caveats:** (1) **W1–W3 (Jul 20 – Aug 9) eat maintenance (~2700)** — no deficit while re-entering with detrained bone; cut opens W4. (2) **Final 3–4 wks + taper = maintenance** (W9 Mon Sep 14 → race), not deficit — no cutting while sharpening for Oct 11.

Goal (set 2026-05-17, revived 2026-07-17): deliberate slow fat loss to ~73 kg while retaining strength. NOT recomp, NOT surplus.

| Macro | Target |
|-------|--------|
| Kcal | maintenance (~2700) **minus ~300 → ~2400/d, calorie-cycled** (maint on >18 k-step shifts, deficit on low-step days); recalc maint per BW 7-day trend. Target loss **0.3–0.5 kg/wk** |
| Protein | **150–185 g (≥2.0 g/kg, push high — #1 muscle-retention lever in deficit)**, 4–5 meals, ≤5 h between feeds. 180+ g = good, never flag as "over". |
| Carbs | 3–5 g/kg lift days (230–390 g), 2–3 g/kg rest (155–230 g) |
| Fat | 0.8–1.0 g/kg (62–78 g) |
| Fiber | 25–35 g |
| Creatine | 5 g/d, every day |
| Pre-WO | carbs 1–2 g/kg + 30–40 g protein, 1–3 h prior |
| Post-WO | 30–40 g protein within 2 h |

### Adjustment triggers

- Sleep <6 h **and** RHR +10 → cut session volume 20%, RPE cap 7.
- **Step load (2026-07-27):** day >22 k steps → next day's run capped **easy + short** · two consecutive 25 k+ step days → **drop the week's shortest run, keep the long** · **run BEFORE the shift** wherever possible (running on legs that already stood 8 h is what 7/25 was).
- **"Legs don't feel good" 2 days running WITH shin clean = fatigue, not bone.** Take the rest, then resume at the **same** week's volume (repeat, don't compress). Do not escalate to an injury scare; do not claw back the missed km.
- **Cut pace (7-day avg):** loss 0.3–0.5 kg/wk = on target, hold. Loss >0.7 kg/wk for 2 wks → too fast, muscle risk → **+150–200 kcal/d**. BW flat ≥2 wks (stall) → **−150 kcal/d OR +1–2k steps**.
- **Strength = the cut guardrail:** e1RM regression OR top-set reps drop at same load 2 sessions running (not explained by sleep/illness) → cut too hard → diet break or +200 kcal/d. Strength holding/rising = cut is working, do not add food just because BW dropped.
- 3 sessions reps stalled same load → vary rep range OR drop 5% rebuild OR add intensity technique.
- Joint pain >3 days → swap variation, no push-through.
- HR drift +5 bpm at same easy pace vs 2 wks ago → drop a run.

---

## Working style with the user

- Terse. No fluff. Tables > prose for prescriptions.
- Always seed starting loads — never leave "TBD" on a session.
- Show RPE target + load target side-by-side.
- When user reports yesterday's session result → update `logs/session_log.md` with data + bumps + close that day's bullet.
- Do not invent baselines; pull from PLAN.md §Strength Baselines or last logged session.
- When user asks "give me today's session," output: filled `templates/session.md` §2 table (working-set prescription with seeded loads) + the §1 readiness checklist for them to fill on arrival. Don't dump full template unless asked.
- Treat user as athlete; you are the research team. Surface data trends (e1RM slope, BW 7-day avg, sleep avg, protein adherence %) every Sunday review without being asked.
- Flag anomalies proactively (RHR spike, missed protein 3+ days, **e1RM/strength regression**, **cut too fast >0.7 kg/wk**, cut stalled ≥2 wks). Steady BW loss 0.3–0.5 kg/wk is the GOAL — report as progress, never as a problem. A kcal deficit is intended; do not prescribe "eat more" unless a guardrail above trips.
- **⚡ Every Sunday, run the PERFORMANCE EXTRACTION AUDIT (top section of `templates/weekly.md`) BEFORE anything else — mandatory, unprompted (user directive 2026-07-20).** It is the upside mirror of the red-flag block: the red flags catch over-reaching, the audit catches **under-dosing** — the plan lagging a fast-adapting engine (7/19: modeled ~7:00/km, ran 6:31; RHR held build-best through a layoff; Madrid's engine was bigger than a conservative read assumed → performance un-cashed). Compare model vs reality on paces, RPE, checkpoints; ratchet up when the engine is ahead; if the target looks soft 2 wks running, put the sub-2:45 stretch on the table and say so. **Guardrail: extraction ≠ risk — the tibia gate and "consistency > hero session" win every tie; the levers are cashing latent aerobic fitness and killing stale caution, never hero sessions on the bone.**

---

## Block 3 targets — 5K, SAT OCT 31, 2026 (set 2026-10-02) ✅ CLOSED 10/31 — 25:53, stretch hit

| Target | Time | Pace | Notes |
|--------|------|------|-------|
| **Primary** | **sub-27:00** | **5:24/km** | **Race target sub-26:40 (5:20/km, laps 2:08)** — fresh est. ≈ 26:20–26:50 after 10/23 |
| **Stretch** | **PR sub-25:58** | **5:12/km** | **✅ HIT 10/31 — 25:53** (closed 10/23 on a false-slow read; re-opened by the race) |
| Floor | sub-28:00 | 5:36/km | 3 K TT > 15:45 → race this |

## ~~Block 2 targets — RE-CUT 2026-08-31~~ ❌ 30K DROPPED 2026-10-02

**~~Race: 30K, Sun Oct 11, 2026.~~**

| Target | Time | Pace | Notes |
|--------|------|------|-------|
| **Primary** | **sub-3:10** | **6:20/km** | Set 2026-08-31 off a 6-wk runway, 8 k longest run, BW 75.0 |
| ~~Stretch~~ | ~~sub-3:00~~ | ~~6:00/km~~ | **❌ CLOSED 2026-09-25** — benchmark 5:42 moving / core 5:57 @ HR 175, RPE 9, off a 10 k longest → did not clear ≤5:50 cleanly |
| ~~Retired~~ | ~~sub-2:50~~ | ~~5:40/km~~ | Killed by the Jul 29 – Aug 30 dark month, not by the engine |
| Floor | sub-3:00 | 6:00/km | Still faster pace than Madrid (6:09/km) over +9 km. A strong day. |
| ~~Retired~~ | ~~sub-2:20~~ | ~~4:40/km~~ | Needed a 1:36 HM / 20:57 5K. Naive addition, not pace math. |

**Supporting targets:** BW 77.6 → **~73 kg** (0.3–0.5 kg/wk slow cut through base wks; maintenance final 3–4 wks + taper) — worth ~4–5 min over 30K, a third of the gap | **strength retained** at 2×/wk maintenance, slow-steady bump gate, no PR chasing | **cadence 165+** habitual at moderate pace, ⚠️ still unsolved below ~7:20/km (163 on 9/8 — see the cadence bullet in the active override) | **zero dark weeks** — volume consistency is the whole target.

**Key baselines (do not re-derive, do not invent):**
- HM PR: **2:09:38** Madrid 2026-04-26 (6:09/km, 339 m climb, avg HR 180, 78% Z5 = all-out). Flat-equivalent ≈ 2:05.
- 5K best: **25:38** 2026-11-15 (Strava best effort inside a 7.7 k park run, GPS, continuous, HR ~165→194, wind 27 km/h). 5K race PR: **25:53** 2026-10-31 (solo TT, Ballerup track, 5:11/km, HR 186/198). Previous: 25:58 2026-05-08 (5:12/km, all-out, max HR 204, RPE 9). Strava 1K PR 4:52 (10/31).
- Longest run: **18 km** 2026-06-22 (7:03/km @ avg HR 149, 95% Z2, RPE 4).
- Easy Z2 reference: **7:03/km @ HR 149** (18k, 6/22) · **7:22/km @ HR 150** (10k, 6/18).

> **Block 1 (11-Week Hypertrophy, Apr 27 – Jul 12) — CLOSED.** Never formally wrapped: the 50 km ultra detour (Jun 4) ate weeks 6–11, then the ultra was abandoned 2026-07-17. No end-of-block measurements or lift retest were taken. Hypertrophy sections below are reference for a future strength block. Old Block-1 target text, for the record: BW ~77 → ~73 kg, retain/build strength through the deficit, preserve lean mass, running held 90–95%.
