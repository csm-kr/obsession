# Example: a local film lab (started 2026-12-09)

The case this skill was generalized from. One workstation GPU, an open video model, and the goal of making short films people can't tell from real ones and that actually move them.

| Skill section | In the film lab |
|---|---|
| 1 Bigger goal | "Use the video model well" → "build a film lab on this PC that trains itself; make films people can't tell from real ones and that move them; grow a YouTube channel. The best commercial models are the baseline to beat, not the goal." The owner asked "bigger" twice before this came out |
| Main metric | Weekly net subscribers. Companions: blind win rate on a golden bench, bench gain per GPU hour |
| 2 Answer sheet | A: keyframes painted over the original frame (owner's reference episode), dialogue spoken directly by the model in casual speech. B: three episodes built on ID-photo faces (all deleted for low quality), a grade tuned by numbers to match film trailers ("too hazy") |
| 3 Judge | The B cases showed "numbers pass, eyes fail", so the judge became the first key variable: agreement measured on ~40 takes the owner had already judged, plus a 5-minute daily blind board |
| Bench | 24 fixed shot briefs (8 types × 3), re-shot daily with the same seeds and compared with yesterday |
| Noise floor | Measured earlier: a speed LoRA moved results +2~11%, changing only the seed moved them −14~+58%. Picking seeds mattered more than the technique |
| 4 Explore | Scout cards from X, arXiv, Hugging Face. E.g. confirming open trainers support LoRA for the model opened rung 5 (training weights) |
| 5 Loop | A night queue (`nightly.sh`): agents fill it during the day, it runs one line at a time at night (video model, training and rendering can't share host RAM) |
| 6 Ladder | 1 prompt wording → 2 keyframe procedure ("background first") → 4 reward model → 5 preference and photoreal-texture LoRA → 6 build 3D worlds and have the model re-film them |
| Won't do | Train a base model from scratch (one GPU), spiking nets (no evidence for video quality), training on other people's films. Each with evidence and a revisit condition |
| 8 Rhythm | Commit daily, a yesterday-vs-today comparison clip daily, a blind arena |

`nightly.sh`, the queue runner:

```bash
#!/usr/bin/env bash
# Run queue/night.txt top to bottom, one line at a time; never two at once.
L=$(cd "$(dirname "$0")/.." && pwd); Q=$L/queue/night.txt; mkdir -p $L/logs
LOG=$L/logs/night-$(date +%F).log; LOCK=$L/queue/.running
[ -e "$LOCK" ] && kill -0 "$(cat $LOCK)" 2>/dev/null && exit 0
echo $$ > $LOCK; trap 'rm -f $LOCK' EXIT
while :; do
  line=$(grep -v -e '^\s*#' -e '^\s*$' "$Q" 2>/dev/null | head -1); [ -z "$line" ] && break
  grep -v -x -F -- "$line" "$Q" > "$Q.tmp"; mv "$Q.tmp" "$Q"   # remove first so a failure can't loop forever
  bash -lc "$line" >> $LOG 2>&1; echo "$(date +%F\ %T) rc=$? $line" >> $L/queue/done.txt
  [ "$(date +%H)" -ge 9 ] && [ "$(date +%H)" -lt 23 ] && break   # daytime: leave the rest for tonight
done
```
