# Should Jigsaw own an any-game learning loop? (2026-11-30)

William asked (through the mtw2 session) whether Jigsaw should use or become a framework that builds
fast-learning systems for any game. This note records the scan and the decision.

## What exists today

- **Jigsaw** routes decisions: cheap rungs first, a model only when the gate says so, every decision
  logged. Parley uses `Gate`, `Ladder` and `DecisionLog`. It doesn't use distilled rules or cadence.
- **mtw2 `sim/`** is where Parley actually learns. `sim/train.py` (950 lines) runs a strategy-settings
  search on a Python copy of the campaign: mutate/wide/cross over a `Strategy`, every candidate on the
  same seeds (common random numbers), paired z against the champion, a held-out curve, resumable run
  state, and a judge that calls EVAL once the best tries do no better than luck (`luck_z`, Blom).
  `sim/tactics.toml` keeps a backlog of new strategy choices; one stays only if it wins a paired A/B.
  Venice went 0.36 -> 1.50 in about four days. The clearly game-free parts (`paired_z`, `Run`,
  `_evaluate`, `stale_rounds`, `luck_z`, `judge`, `status`) are about 180 of its 950 lines; `run()`
  (about 190 more) is mostly game-free too.
- **Missing links:** the sim champion never reaches the live rulers or the ladder rungs, and nothing
  learns from `DecisionLog` outcomes.

## Prior art (checked 2026-11-30)

| Candidate | What | Stars / last push / licence | Verdict |
|---|---|---|---|
| OpenEvolve (algorithmicsuperintelligence/openevolve) | LLM proposes code edits, an evaluator scores them, island + MAP-Elites search | 7.9k / 2026-11-30 / Apache-2.0 | Automates the step a person does at EVAL today: writing new strategy choices. Belongs in the pack (it calls models). |
| ShinkaEvolve (SakanaAI/ShinkaEvolve) | Same idea, more sample-efficient; ships a 2048 policy example and Claude Code skills | 1.6k / 2026-11-30 / Apache-2.0 | Same role as OpenEvolve; pick by a trial. |
| FAMOU (arXiv 2606.10389) | Co-evolves opponents and adds "hierarchical deep evaluation" for game strategies evolved by LLMs | paper | Confirms the paired, statistically checked evaluation in `sim/` is the right idea; worth reading for the opponent pool. |
| Nevergrad (facebookresearch) | Black-box optimiser, ask/tell, noisy optimisers (NoisyOnePlusOne, NoisyDE, bandits) | 4.2k / 2026-11-26 / MIT | Can replace hand-written mutate/wide/cross. CRN is done by giving a batch one seed list, which ask/tell allows. |
| Optuna, pycma | Hyperparameter search; CMA-ES | 15k, 1.4k / active | Alternatives to Nevergrad; Optuna's pruning is less useful for whole-game scores. |
| Gymnasium | `reset`/`step` environment interface | 12.9k / active / MIT | Wrong shape for this loop: the search scores whole games under fixed settings, not single steps. |
| OpenSpiel | Game-theory algorithms, mostly board games | 5.6k / active / Apache-2.0 | Grand strategy isn't its strength (CivRealm found the same for full Freeciv). |
| Vox Deorum (vox-deorum/vox-deorum) | Civ V: LLM sets grand strategy every 5 turns, the game's AI executes; CivBench Elo | 113 / active | The closest finished system, one game, no learning loop. Copy its benchmark idea. |
| SerpentAI, Cradle | Any-game agents from the screen | archived 2022; stale 2024 | Not fit. |

Nothing found joins an LLM agent, a game copy, a settings search and a path back into the live agent.

## Decision

**Yes, Jigsaw takes the game-free half of the loop, and adopts libraries for the rest.** Three pieces:

1. **`jigsaw.tune`: settings search on a copy.** The pack supplies one function,
   `score(settings, seed) -> float`, and the bounds of each setting. Jigsaw owns the paired-seed
   rounds, `paired_z`, the held-out curve, the resumable run folder, the STOP file and lock, and the
   `luck_z` judge. Nevergrad's ask/tell proposes candidates in place of hand-written mutation
   (keep the current operators as a fallback until a run shows Nevergrad matches them).
   The interface is a plain Protocol, not Gymnasium.
2. **`jigsaw.tune.ab`: the tactics backlog.** A tactic is a new setting; it stays when a paired A/B
   on held-out seeds beats the champion. The backlog file format moves to Jigsaw; the tactics stay
   in the pack.
3. **The bridge: champions into rungs.** A rung decider that reads a champion file (settings plus
   the run and held-out score that earned them), and logs that champion's id in each `Decision` row,
   so `DecisionLog` outcomes can say whether the sim champion holds up in the real game. That's
   the first step toward learning from the log.

**Out of Jigsaw, in the pack:** the copy itself (rules, measured constants, the bridge into the real
game), and any LLM code evolution (OpenEvolve or ShinkaEvolve) that writes new strategy choices,
because PRODUCT.md keeps model calls out of the engine. Thermal and host scheduling stay in mtw2
unless a second game needs them.

**Why not wait for a second game:** the loop is already proven on one game, the generic part is
small and statistical, and keeping it inside mtw2 means the missing bridge (champion -> rung) can't
be built in the library that owns the rungs.

**What would change this:** a trial where OpenEvolve or ShinkaEvolve, driving mtw2's copy directly,
beats the settings search plus hand-written tactics at equal compute. Then Jigsaw's tuner shrinks to
the evaluator and judge, and the search belongs to that library.

## Next steps

1. Spec `jigsaw.tune` in `docs/specs/` (brainstorm with William first).
2. Port from mtw2 in a Jigsaw worktree. The contract is mtw2's `tests/test_sim.py` (train, judge,
   ab, mutate, held-out) and `tests/test_sim_tactics.py`. The pack interface needs a version or
   fingerprint hook: runs resume from `runs/sim/<name>/state.json` and refuse a version mismatch.
3. Ask mtw2 to switch `sim/train.py` to `jigsaw.tune` after a tag, and to trial ShinkaEvolve on one
   faction's copy at EVAL. Don't ask while a live run (venice-1130a on 2026-11-30) is still
   searching: wait until it judges EVAL, or tell mtw2 first so it stops the run cleanly.

Sources: github.com/algorithmicsuperintelligence/openevolve, github.com/SakanaAI/ShinkaEvolve,
arxiv.org/abs/2606.10389, github.com/facebookresearch/nevergrad, github.com/vox-deorum/vox-deorum,
github.com/BAAI-Agents/Cradle, github.com/SerpentAI/SerpentAI, arxiv.org/html/2401.10568v2.
