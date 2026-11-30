# Advice and overrides: carrying trained settings into live play (2026-11-30)

## Intent

Parley's simulator search finds strong strategy settings for a faction (Venice went from 0.36 to 1.50
in about four days), but nothing carries them into live play. William chose (2026-11-30) to deliver
them two ways at once:
- as exact numbers wherever code already makes that decision (the steward's backfill);
- as labelled advice in the LLM ruler's prompt everywhere else.

He also asked that the ruler may go against a piece of advice if it gives a reason, and that the
reason be recorded for later analysis.

The aim is to learn three things from live play:
- whether the trained settings help;
- where the ruler knows better than they do;
- where the simulator copy is wrong.

## Goals

- Every logged decision says which advice version was in force.
- A ruler can override a named advice item with a reason, and the reason is stored with the
  decision it explains.
- A deviation the pack detects but the ruler didn't explain is recorded as a silent deviation, not
  counted as followed.
- A report shows, per advice item:
  - how often it was followed, overridden and silently deviated from;
  - the outcomes in each group, with counts;
  - the override reasons grouped by category.

## Non-goals

- Jigsaw doesn't write advice text, call a model or know any game. The pack renders advice, parses
  overrides and detects silent deviations (PRODUCT.md non-goals).
- No automatic changes to settings from override data. A promising override becomes a candidate
  tactic for the simulator's paired A/B, which a person or session adds.
- No porting of `sim/train.py`. That's the later "next game is cheap" track
  (docs/research/2026-11-30-any-game-learning-loop.md).

## Anti-goals (would make this a failure even if it works)

- **Reading the followed vs overridden outcome split as proof.** Rulers override in unusual
  situations, so that comparison is biased. The report says so, and shows counts so small groups are
  obvious. The causal test is the simulator A/B.
- **Treating no data as agreement.** No override and no deviation check on a row counts as "unknown",
  not "followed". (This comes from clinical alert systems, where missing feedback is unknown.)
- **Rationalised reasons nobody reads.** Reasons are free text plus a category from a fixed list, so
  they can be counted and sorted.

## Prior art

- **Clinical decision support alert overrides.**
  - Free-text override comments found broken rules in 26% of active rules ("Cranky comments",
    JAMIA 2019).
  - AHRQ's CDS work uses a taxonomy of override reasons, version control on rules, and tracking of
    outcomes after overrides.
  - LLMs are now used to summarise override comments.
  - We copy the reason category plus free text, the versioned advice, outcome tracking, and
    "missing = unknown".
- **"Why Do AI Agents Break Rules?"** (arXiv 2608.12323): 96% of LLM violations mention the rule in
  their stated reasoning. So stated reasons are usually there, but they may be after-the-fact, which
  is why outcomes matter more than the text.
- **Evidence-gated overrides** (arXiv 2611.05390): an override is accepted only when a structured
  record checks out against task data. That's a later step for us (the ruler cites report facts the
  pack verifies). It isn't in v1.
- No game-AI system was found that logs an LLM's reasons for overriding trained advice.

## Approaches considered

1. **Advice only:** labelled prompt lines. Cheap and covers every setting, but the LLM may ignore them.
2. **Exact numbers only:** the steward uses `keep` and `floor`. Exact, but only 2 of 16 settings.
3. **Both, every decision tagged with the advice version. Chosen by William.** Exact where code
   decides, advice elsewhere, one log schema for both.

## Design

### Jigsaw (this repo)

**New module `jigsaw.advice`:**
- **`AdviceItem`**: `id` (str, e.g. "margin"), `value` (any JSON), `text` (the sentence a model
  rung sees; may be empty for code-only items).
- **`Advice`**: `source` (str, e.g. "sim:venice-1130a"), `version` (str, unique per published set),
  `items` (list of `AdviceItem`, ids unique). `Advice.load(path)` and `Advice.save(path)` read and
  write JSON. A duplicate id or an empty version raises at construction.
- **`OverrideCategory`**, a fixed string enum:
  - `situation_not_covered`: the advice doesn't fit this case;
  - `newer_information`: the ruler sees facts the advice predates;
  - `advice_wrong`: the ruler thinks the setting is simply bad;
  - `higher_priority`: another goal outranks it;
  - `other`.
- **`Override`**:
  - `advice` (item id);
  - `why` (str);
  - `category` (`OverrideCategory`);
  - `silent` (bool, default False).
  
  An explained override needs a non-empty `why`. A silent deviation has `silent=True`, an empty
  `why` and category `other`, and is created by the pack's detector.

**`Decision` (schema 6, migration adds three columns):**
- `advice_version: str | None`: the version in force, None when no advice was given;
- `overrides: list[Override]`: stored as JSON, empty by default;
- `advice_checked: list[str]`: item ids the pack checked on this decision.

  `advice_checked` is how "followed" is told apart from "unknown". An item counts as followed on a
  row only when it's in `advice_checked` and has no override.

**Report: `jigsaw.report.advice_report(log, game=None, version=None)`.** Per item it gives:
- the counts followed, overridden, silent and unknown;
- the outcome counts in each group (the outcome column as it is);
- the overrides listed with turn, actor, category and why.

The report text states that the comparison is observational. A CLI subcommand
`jigsaw advice <db> [--game G] [--version V]` prints it.

### Parley / mtw2 (requested there, not built here)

- **Export:** a sim champion goes to an `Advice` JSON, with items for each setting and prompt
  sentences written by mtw2. The version is the run name plus the round.
- **Steward:** backfill reads `keep` and `floor` from the advice when present.
- **Prompt and orders:**
  - the ruler's prompt lists the advice items by id;
  - `Orders` gains `overrides: [{advice, why, category, order?}]`;
  - an override tied to an order index goes on that order's row, and a turn-wide one goes on every
    row of that turn.
- **Silent-deviation detector:** for checkable items (`margin` on attacks, `floor` on spending), it
  fills in `advice_checked` and adds silent overrides.
- **Closing the loop:** a reviewed, recurring override becomes a `tactics.toml` entry for the A/B.

## Constraints

- The engine stays game-agnostic (`tests/test_engine_game_agnostic.py`).
- Pyright strict and the CI matrix (3.11–3.13) stay green.
- Old logs (schema 1–5) migrate forward and keep their rows.
- Parley pins a tag, so it sees this only after a release and a pin bump. Run `just contract`
  before tagging.

## Settled after the builder check (Claude's calls, 2026-11-30)

- **Attaching after the fact:** `DecisionLog.annotate(decision_id, *, advice_version, overrides,
  advice_checked)` updates a recorded row. `Ladder` records before it returns
  (`ladder.py:503-545`), and the deviation detector runs after the choice, so both paths need this.
  Packs that build their own `Decision` rows can also set the fields directly.
- **Where the item list comes from:** the report takes the `Advice` set(s) as input,
  `advice_report(log, advice=[...])`. For a version, unknown = rows carrying that version where the
  item is neither in `advice_checked` nor overridden.
- **Grouping:** always per (version, item), never pooled across versions, because a value can
  differ between versions. `--version` only filters.
- **Several overrides for one item on one row:** keep them all. The row counts once as overridden
  for that item, and category totals count overrides.
- **Columns:** three columns: `advice_version` TEXT, `overrides` TEXT (JSON), `advice_checked` TEXT
  (JSON).

## Left to the builder

- Exact report layout and the CLI flag names beyond those above.
- Whether `advice_report` lives in `report.py` or `advice.py` (prefer `report.py` beside the
  existing reports).
