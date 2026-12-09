---
name: obsession
description: Obsession loop. Pick one big goal and keep improving toward it on your own until it's done, not just once. Folds in be-ambitious (raise the problem), goal-lens (main metric, answer sheet of graded past results, one key variable), then builds a judge that agrees with the human eye, fuses outside resources (X, arXiv, Hugging Face, GitHub, release notes) with inside assets (your logs, the user's picks, skills, memory), and runs hypothesis → real run → judge → keep or revert → write it into an asset, again and again. When it stalls at a local optimum it jumps to a higher lever (tools, data, judge, training weights, reframing the problem) and also measures the loop's own acceleration. State lives in a lab folder so it survives across sessions. Use for "keep improving", "improve itself", "self-improving", "grind it down", "break the limit", "quantum jump", "until local minimum", "autonomous lab", "obsession", "계속 개선", "스스로 발전", "자가 개선", "끝까지 깎아", "한계를 뚫자", "퀀텀 점프", "집착 루프", or any work that should run for days or weeks pushing a number up rather than a single fix. For a one-off goal check use goal-lens; to deepen one prompt use be-ambitious.
---

# Obsession loop

goal-lens aligns a goal once. be-ambitious deepens a request once. This skill contains both and turns them into a **loop that doesn't stop**. It has the same shape as training a neural net.

| Training | This skill |
|---|---|
| Loss function | A judge calibrated to the human eye + the main metric |
| Forward pass | Actually run one hypothesis |
| Backprop | Judge → keep or revert → write it into a rule or asset |
| Learning rate / momentum | Measure acceleration (metric gain per unit of resource), fix the loop itself |
| Escaping a local optimum | Detect the plateau → jump to a higher lever, pull in outside resources |

**Honest limit:** an agent can't change its own weights. What grows is skills, memory, tools, judges, data, and any model we train ourselves (LoRA etc.). So every adopted improvement gets written into one of these. An improvement that isn't written down is gone next session.

Answer in the user's language.

## 0. Read the lab first

- Find the goal folder (lab): `GOAL.md`, `scoreboard.csv`, `cards.md` (scout cards), `ledger.md` (cycle log), `queue/`, `daily/`. If it exists, read it and continue. Don't re-ask a goal or metric that's already set.
- If not, create it from `templates/`, inside the project (e.g. `<repo>/lab/`) or as its own repo. Unless the user's instructions say otherwise, have the project's instruction file (CLAUDE.md, AGENTS.md) point at the lab's `GOAL.md`.
- **Pick what wakes the loop.** A skill only runs when called. Without a wake mechanism the loop moves one step each time someone calls it. Pick one and write it in `GOAL.md`: `/loop` (self-paced inside a session), a queue runner called by host crontab (runs `queue/` one line at a time, lock file so nothing runs twice; see `nightly.sh` in the example), or a cloud scheduled task (`/schedule`). Detach long runs so they outlive the session. Never automate an account or site whose rules forbid it; there the human is the wake mechanism.
- If the project already has a `GOAL.md` (goal-lens format), use it as the lab's goal and add only the other files.

## 1. Re-set the goal one size bigger (be-ambitious)

- Name the field and answer four questions. (1) What would the best people in this field (frontier lab, top studio) do here that nobody asked for? (2) The rawest material: source data, code, weights, logs, not summaries. (3) Named methods and tools. (4) What, other than us, would show it's right (an outside judge)?
- **Don't draw limits in advance.** Don't kill an idea with opinions like "one GPU can't do that" or "only labs do that". "It can't be done" is only ever the result of a **small feasibility test (an hour or less)**. There are only five real walls: rights and safety, the user's money, permission for anything that goes outside, measured physical resources (RAM, disk, time), and quality constraints written in the goal file (e.g. zero critical errors).
- Three rungs: (1) do the requested task well, (2) fix the cause so it doesn't come back, (3) change the flow itself so the loop does what a human used to patch by hand. This skill starts at rung 3.
- Ask "why do this?" then "so what's good about that?" twice to find the real goal. If the context answers it, don't ask; mark it as an assumption. Otherwise ask at most 1–3 questions at a time.
- One goal sentence: whose state, by when, by how much. One main metric (measured by an outside judge) + two companion numbers (quality, acceleration) + constraints.

## 2. Focus (goal-lens)

- **Answer sheet:** what we actually did + the real result + the conditions. Both wins (A) and failures (B). Start from raw material: logs, what the user actually said, what they picked and threw away, public reactions.
- **Key variable:** up to three candidates (evidence, counterexample, can we change it, cost) → pick one. Concrete, actionable now, moves the result the most. Separate correlation from causation and never declare "the only cause". Write down in advance what would make you drop it.
- When stuck, make the goal 10x or cut the time to 1/10 (you start looking for a chainsaw instead of an axe, and only the core survives).
- **Choosing work:** if you can't connect "this task → the variable it moves → main metric, quality or acceleration" in one line, don't do it. Offer two or more options with the counter-argument. Better, not bigger: more output, features or analysis is not improvement.

## 3. Judge first (the loss function)

If the judge disagrees with the human eye, automation grinds in the wrong direction. Every answer-sheet failure where the numbers passed but the human said "no" is proof.

- Judge v0: existing automated checks + a rubric (VLM/LLM grader etc.) + human blind picks.
- **Measure agreement on past results the human already labeled.** Until it's ≥ 80% (suggested) on unseen cases, don't run overnight automation. Until then, open a board where the human picks blind for 5 minutes a day. Those picks are calibration labels for the judge and later preference-training data.
- **Fixed bench:** a set of problems that never changes (same inputs, same seeds). "Better than yesterday" only becomes a number if every round uses the same bench.
- **Measure the noise floor first.** Before the first cycle, run the unchanged baseline 3+ times (different seeds/runs) and see how much the score wobbles. Only adopt gains bigger than that wobble, and set the plateau ε from it. Adopting a single run means adopting noise (one seed often moves the result more than one technique).
- The judge is part of the loop too. Every time it disagrees with the human, fix it and re-measure agreement.

## 4. Explore: fuse outside and inside

**Outside resources fuel the quantum jumps.** New capabilities (models, papers, tools, other people's measurements) land every week, and most have never been tried on our problem (capability overhang). Scout on a schedule.

- Where: X latest posts, arXiv methods sections, new Hugging Face weights, new GitHub repos and issues, official docs and release notes, YouTube and blog measurements. Tools on this machine are in `references/explore.md`.
- Keep **scout cards** (`cards.md`): claim · source (original link) · evidence level (measured / claimed / rumor) · cost · which bottleneck it touches · quantum-jump potential. Downgrade claims from promo sites to "claimed".
- Test only the top 1–2 cards that touch the bottleneck. Untested cards just stay in the pile.

**Inside assets are our moat.** What nobody else has: our answer sheet, the user's pick history, a calibrated judge, accumulated skills, memory and scripts, models we trained. Anyone can grab an outside technique; only we can make **outside technique × our data and judge**.

- On every card, write one line: "combined with our assets, this becomes…"
- Lock every adopted improvement into an asset: a skill rule (with the evidence number), a script, a dataset, trained weights, memory. Anything done three times becomes a new skill.

## 5. The loop: one cycle

1. **Pick** the lowest-scoring bench item, or a card that touches the key variable.
2. **One hypothesis:** "changing X raises Y by Z, otherwise drop it." One thing changes; write down what stays fixed.
3. **Actually run it.** A cycle that's only a plan isn't a cycle. It counts when a result file and a number exist. Long runs go in `queue/` and run in order when resources free up (sequential if two would fight over resources).
4. **Judge** with the same bench and judge. Write expected and observed separately.
5. **Ratchet:** keep it if it beats the noise floor and no constraint got worse; otherwise revert. Only kept changes become the next baseline.
6. **Write it down:** kept changes into an asset (section 4), rejections as one line in `ledger.md`. Never test the same failure twice.
7. **Scoreboard:** one line in `scoreboard.csv`.

Small and fast cycles. Many cycles a day beat one big attempt.

## 6. Detect the plateau, then jump

- **Local optimum:** N rejections in a row (suggested 5), or gains < ε (noise floor) over the last M cycles (suggested 10). Then record "local optimum reached: value, date, what was tried" in `GOAL.md`. Don't hide it.
- **Lever ladder.** Higher rungs move more at once. Go at least one rung above where you're stuck.
  1. Settings, prompts, wording
  2. Procedure and pipeline (step order, review gates, how inputs are made)
  3. Swap tools or models (from scout cards)
  4. Data and judge (a better loss function lifts everything)
  5. Grow the weights yourself (LoRA, fine-tuning, preference training, using the judge as the training signal)
  6. Reframe the problem (different representation, medium, distribution; e.g. stitching clips → build a world and film it)
- **Portfolio:** most cycles (suggested 70%) grind the current rung, some (20%) test outside cards, the rest (10%) are feasibility tests for a **moonshot** on a higher rung. Always keep one moonshot running even before a plateau; starting after you stall is too late.
- Jump candidates are judged on the same bench with the same judge. "It looked big" is not a verdict.

## 7. Improve the loop itself (meta)

- **Acceleration:** weekly, measure metric/bench gain per unit of resource (GPU hours, tokens, human time). If it drops, fix the loop, not the output: judge agreement, manual steps that aren't automated, scouting cadence, cycle size.
- **Cut human time:** find judgments the human keeps repeating and move them into the judge. The human does 5 minutes of blind picks a day and sets direction.
- Re-read `GOAL.md` weekly; keep, edit or drop the key variable. If the main metric rises while the real goal suffers, move the focus.

## 8. Daily rhythm and reporting

- Every day `daily/<date>.md`: where we are, **yesterday vs today on the same bench**, kept and rejected, plateau status, tomorrow's cycles. If the user's instructions say so, commit the day's changed assets (push or publish only inside an approved format).
- Report numbers, not "done": main metric moved this much, bench this much, acceleration this much, and when the unmeasured parts get measured. If you fall short, give the real number. An honest failure beats a dressed-up success.
- Anything that goes outside (posting, sending, paying, deleting, remote changes) needs its own permission. Once a format is approved, repeating inside that format is fine.

## 9. The map itself evolves (categories × tracks)

A big goal is never one number. Split it into **categories** (e.g. image, video, audio, story, weights, channels, loop) and each category into **tracks**. Every track has the same shape: metric → judge → current champion → version table (one change, score before/after, verdict, commit). `tracks/README.md` is the map; `templates/TRACK.md` is the shape.

- **The map changes too.** Weekly (and whenever the user names something new), review the map and log every change in `tracks/CHANGES.md`:
  - **Add** a track when the user asks for something new, a new outside capability appears, or a new bottleneck shows up.
  - **Split** a track when one metric hides two problems that need different judges.
  - **Merge** tracks that share a judge and a lever.
  - **Retire** a track whose metric saturated or no longer moves the main metric (keep the file, mark it retired, say why).
  - **Re-rank** categories by gain per resource unit.
- **Taste ledger.** For anything judged by taste (design, voice, thumbnails), keep `TASTE.md` per track: the user's exact words with a date, and the rule each one implies. The next version obeys every rule; on conflict the newest words win. Reference styles are measured from real frames, not described from memory.
- **Resource split.** With one scarce resource (one GPU), run one queue in order. Start with a share per category, then each week move +5%p toward the category with the most gain per GPU hour and −5%p from plateaued ones, never below a small exploration floor. The user's own production pre-empts the lab. Write it down (`GPU.md`).
- **Show the climb.** Outward channels are tracks too. Post the day's winning cycle (before/after, real numbers) inside the approved format, and track followers, views and retention like any other metric.

## Output (first setup)

1. Re-set goal: one sentence, main metric, companion numbers, constraints, what we won't do (with evidence and when to revisit)
2. Answer sheet and key variable
3. Judge v0 and bench, agreement target, noise floor
4. First 3–5 scout cards (outside × our assets)
5. Current rung on the lever ladder and the first moonshot
6. First cycle: hypothesis, run command, adoption criterion
7. Files left in the lab and the wake mechanism, then run the first cycle right away

When continuing, read the lab and start from step 6 (next cycle). Worked example: `references/example-film-lab.md`.
