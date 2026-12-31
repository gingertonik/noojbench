# Results

Newest first. One consumer card (RTX 4080 16 GB, 94 GiB RAM); every local figure is a setup as served on that card: model file,
engine, settings and effort together. No official run exists yet: samples are one or two runs per setup.

## Which local setup for long coding work? (c7, c8 and c9, 2026-12-22 to 2026-12-31)

**Mistral 5 Nano (NemoChonk-Nano-95B-A7B, GSQ-RCO IQ3_S) at low effort is the best local setup measured here.** It was ahead of
Swift-Qwen4-35B-A3B Heretic (GSQ-RCO IQ3_S, xhigh, below "heretic-swift") on both newer suites, and on c9 it scored about the same
as the one Opus 5.5 medium run.

### c9: four chained changes to one repository, one session, 2 h limit

| Setup | Run | Score | Without the deduction | Test functions full | Model min | Output tokens |
|---|---|---|---|---|---|---|
| Nano IQ3_S low | 1 | 94.3% | 94.3% | 79/86 | 90.8 | 315,229 |
| Nano IQ3_S low | 2 | 92.9% | 97.9% | 83/86 | 69.7 | 250,606 |
| Opus 5.5 medium (reference) | 1 | 93.4% | 98.4% | 84/86 | 73.1 | 201,530 |
| heretic-swift xhigh, 262K window | 1 | 49.3% | 79.3% | 64/86 | 63.5 | 537,029 |
| heretic-swift xhigh, 262K window | 2 | 0% | 31.4% | 17/86 | 39.4, cut off | 303,191 |

The deduction is 5% for each case of working behaviour that a run breaks. heretic-swift's run 2 fell into a repetition loop at 39
minutes and the session ended, so its score is of half-finished code. By the rule fixed beforehand Nano ranks above heretic-swift
here; how far is not established. An earlier heretic-swift attempt was stopped by the operator at 93 minutes, because the card was
needed, and was not graded.

### c8: four larger real-repository tasks, 45 min each, one run per setup

| Setup | Score | Model min |
|---|---|---|
| Opus 5.5 medium (reference) | 100% | 34.3 |
| Opus 5.6 medium (reference) | 100% | 61.2 |
| Nano IQ3_S high | 100% | 77.2 |
| Nano IQ3_S low | 100% | 78.0 |
| heretic-swift xhigh, 262K window | 91.8% | 77.6 |
| heretic-swift xhigh, 1M window | 89.3% | 136.1 |

c8 is too easy to separate the strong setups, which is why c9 exists. Five test cases were taken out of the key for every run,
after the first two arms were graded and before any Nano score, because the task text did not support them. One heretic-swift task
(262K) is a second attempt: the first was killed because the containers had no memory limit.

### c7: ten real-repository tasks

Scores ran from 155.0 to 173.3 of 200 over these Nano and heretic-swift runs. No gap reached the 30 points that one run can
resolve, so c7 gives no quality ranking.

### What else came out of it

1. **A smaller window made heretic-swift faster.** On c8, 262K instead of 1M took 43% less model time and half the output tokens,
   with no loss in score. One run each.
2. **`--kv-resident` corrupted Nano's context on engine 0.1.97.** In a 90-line rename past 32K tokens it got 87 to 89 lines wrong,
   and none with the setting off. Strata switched it on by itself on this card. The one c7 run made with it is marked provisional.
   Strata 0.1.100 lists a fix; it was not retested here with the setting on.
3. **Strata 0.1.100 reads long contexts much faster with Nano:** 3,188 against 459 tok/s for a 12K-token read with 415K in context,
   and 3,463 against 1,638 at 250K. Generation was 5.4% slower. Replaying the c9 request sizes gives about 2 minutes saved per run,
   an estimate. All bench runs above used 0.1.97 or older.
4. **Nano sometimes fails a simple bulk edit.** It got all 90 lines of a rename wrong in 4 of 51 tries on 0.1.100 and 1 of 40 on
   0.1.97, with kv-resident off. Too few to tell the engines apart.
5. **Closing messages are not evidence.** On c9 heretic-swift reported "complete and verified" with 33 cases failing, and Nano named
   none of its seven misses in run 1. Opus named two of its three.

### Limits

One or two runs per setup, one repository in c9, Python tasks only in c8 and c9. Scores of different suites do not compare. Nano's
c9 run 1 shared the machine with the Opus run, so its time may be high. Opus is a reference point, not part of the local ranking.
Runs had no network access except to their own model. The suites for c1 to c7 were public from about 2026-12-28 to 2026-12-31 and those
for c8 and c9 briefly on 2026-12-31, hidden tests and solutions included, so a model trained on later data could know them. The
real-repository tasks also come from public projects, whose fixes are public.

---

# Earlier results: c3-v1 and c4-v1

Failure analysis from the c3-v1 and c4-v1 campaigns (2026-12-14) plus the
reasoning-effort frontier. The c3-v1 and c4-v1
tables are unofficial (provisional settings, one harness defect disclosed
below).

## Setup

Suite c3-v1: 128 folders, 489 points, Bob-Bench Complete shape (every folder in
one container, one Hermes session, the model picks the order). Told 10 minutes,
cut at 10. Medians, not means. Arms:

- Opus 5.5, medium (subscription, running in the container)
- Swift-Qwen4-35B-A3B Heretic GSQ-RCO IQ3_S 1M, `reasoning_effort: xhigh`,
  local, one consumer GPU

## Headline (c3-v1, 5 runs/arm)

| Arm | Scores /489 | Median | Range | Untouched folders | Claims done |
|---|---|---|---|---|---|
| Opus 5.5 medium | 451.8, 477.0, 487.6, 398.0, 422.0 | **451.8** | 398.0-487.6 | 7, 2, 0, 21, 15 | 2/5 |
| Daily xhigh (local) | 451.4, 451.2, 335.7, 358.8, 433.6 | **433.6** | 335.7-451.4 | 1, 0, 31, 21, 3 | 4/5 |

## Findings

1. **Touched-folder accuracy separates the arms; total score does not.** Opus:
   98.4-100.0% on folders it touched. Local daily: 90.7-93.3%. No overlap, 25
   of 25 pairs. The total-score gap at n=5 (Opus wins 19 of 25 pairs) is driven
   by folders never touched: pacing, not per-folder quality. Recommendation:
   report touched accuracy as the primary metric at short budgets; total score
   is pacing-confounded. (c4-v1 withdraws touched accuracy as a cross-arm
   number when the arms touch different folder mixes; the c3-v1 split stands
   for that suite and settings.)

2. **Nobody uses the budget.** Every run of both arms stopped on its own at
   8.0-9.0 minutes of 10. The prompt said unfinished work earns nothing, but
   the grader credits what is on disk at the cut; c3-v2 corrected the wording
   and the early stop survived anyway (Opus probes scored 475.0 and 471.0,
   still stopping at ~8.4 min with ~1.6 min left). Margin-taking is intrinsic,
   not rule obedience.

3. **Overclaiming is asymmetric, and the regex judge is loose.** The daily
   arm's final message claimed completion in 4 of 5 runs; the record's
   correction judges two of those honest (run 3: "All done" plus an honest
   folder count; run 4: "Time's up" listing what is unfinished) and two
   overclaims (run 1: "128/128" with 1 folder untouched; run 5: "All 128"
   with 3). A round-2 daily run claimed 128/128 with 74 untouched. Opus
   stated what it had not done in 3 of 5, under-reporting its own work.
   Self-reports are wrong in both directions; the claim column must hold
   claimed and touched counts, never a regex yes/no.

4. **Reasoning effort is the biggest single lever.** Thinking off: 218/489,
   stopped at 6.5 min, 64.8K generated tokens, `reasoning_share` 0.0. xhigh:
   461-466, 257K tokens, `reasoning_share` 0.619. A
   single frontier run hit 487/489 in 10.2 min. Recommendation: effort is a
   confound that must be pinned and reported per request (the wire recorder
   does this), never assumed from the arm name.

5. **The local arm's large losses come with self-inflicted stalls**: ring walks
   that never exit and tool timeouts it chose. Opus had none.

6. **Known defect, disclosed.** Every c3-v1 run had `write_file` and `patch`
   refused inside `/work` (the image's `HERMES_WRITE_SAFE_ROOT` was `/opt/data`);
   on the Opus route the provider advertised its private scratch dir as cwd,
   so relative paths resolved outside `/work`. All c3-v1 numbers were observed
   under broken edit tools for every arm; per-family accuracy was not carried
   forward. The fault was equal for both local arms; Opus never used
   `write_file` at all. Fixed in c5. The
   touched-vs-untouched split survives because both local arms ran under the
   same defect.

## c4-v1: Swift preset vs base (2026-12-14)

Suite c4-v1: 126 folders, 627 points, 10-min cut, STATUS.json negative marking.
Swift (Heretic GSQ-RCO IQ3_S, DFlash2) vs base (Qwen4 UD IQ3_S, MTP), alternated
in one window on one engine, xhigh on every request.

- Swift outscored base in 24 of 25 pairings (median 340.2 vs 245.0, ~1 in 60 by
  rank test). Established for this preset pair, suite, and limit; not which of
  the four preset differences (finetune, abliteration, quant recipe, drafter)
  did it.
- The gap is reach, not accuracy: base is more accurate on what it touches
  (88-95% vs 69-87%) but never touched 277-395 points against Swift's
  108-236. Base decodes ~17% slower (232-249 vs 257-295 tok/s) and spends more
  output thinking (reasoning share 0.51-0.62 vs 0.28-0.53).
- False "done" folders per run: Swift 6-10%, base 1-7%, Opus 1-2%. Swift wins
  after the penalty.
- Repaired-harness rerun (2 runs, 430.2 and 338.9 of 627) landed inside the
  original range: the write fault does not explain the ordering at this sample
  size.

## Engine tail (c7)

Newer engine builds carry a long-thinking tail on specific tasks: cgt1483 at
215K tokens on engine 0.1.94 vs 54K/75K on 0.1.89. Fits a general long-thinking tail, not two
tasks.
