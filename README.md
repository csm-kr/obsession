# obsession

[한국어](README.ko.md)

A Claude Code skill for work that shouldn't end after one pass.

Most "make it better" prompts improve something once. You get a plan, maybe a fix, and the next session starts from zero. obsession treats a big goal like a training run: a loss function, a forward pass, backprop, and a way out of local minima. It keeps going, and it keeps its state in files so the next session picks up where the last one stopped.

| Training a net | obsession |
|---|---|
| loss function | a judge that agrees with your eye, plus one main metric |
| forward pass | actually run one hypothesis |
| backprop | judge it, keep or revert, write what you learned into a skill, script, dataset or weights |
| momentum | measure gain per GPU hour / token / human minute, and fix the loop when it slows |
| escaping a local minimum | detect the plateau and jump up a lever: prompt → pipeline → tools → data and judge → train weights → reframe the problem |

## What's different

- **Judge first.** If your automated score disagrees with what you actually like, every overnight run optimizes the wrong thing. The skill checks agreement against things you already judged before it lets anything run unattended.
- **Noise floor before claims.** Re-run the unchanged baseline a few times. In the project this came from, changing only the seed moved results more than the technique did. Gains smaller than the noise don't count.
- **No limits by opinion.** "One GPU can't do that" isn't an answer. A one-hour feasibility test is.
- **Outside × inside.** Scout X, arXiv, Hugging Face and GitHub for new stuff every week, then combine it with what only you have: your logs, your past picks, your calibrated judge. That combination is the part nobody can copy.
- **Honest about what grows.** The agent can't change its own weights. Skills, memory, tools, judges, data and models you train can. Every kept improvement gets written into one of those, or it's gone next session.

It also includes [goal-lens](https://github.com/csm-kr/goal-lens) (main metric, answer sheet, one key variable) and be-ambitious (what would the best people in the field do here), so you only need this one.

## Install

```sh
git clone https://github.com/csm-kr/obsession ~/.claude/skills/obsession
```

Then say something like "keep improving this until it plateaus", "self-improving loop", "break the limit on X", or call `/obsession <goal>`.

## Files

- `SKILL.md` — the procedure (English). `SKILL.ko.md` is the Korean version.
- `templates/` — a lab folder: `GOAL.md`, `scoreboard.csv`, `cards.md` (scout cards), `ledger.md` (one line per cycle, rejections included), `daily.md`. Korean in `templates/ko/`.
- `references/explore.md` — where and how to scout.
- `references/example-film-lab.md` — the original case: a local film lab on one GPU, plus its night-queue runner.

## License

MIT
