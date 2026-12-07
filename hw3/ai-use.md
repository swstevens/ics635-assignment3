# AI Use — ICS 635 Homework 3

## Tools used

- Claude Code (Claude Opus 5.5)

## Log

## [2026-12-06 18:51]

**Context:** Before starting: environment setup and planning for the whole
assignment.

**Prompt/request:** Stage the assignment: sanity-check the setup,
cross-reference ASSIGNMENT.pdf against the materials for missing deliverables,
explain the assignment, and split the work between my laptop (RTX 2060, 6 GB)
and the rented 20 GB GPU. Also bring over the AI-agent guidelines from
Homework 2.

**What Claude did:** Ran `uv sync --locked` and checked that torch sees the GPU
and the pinned trl/transformers/datasets versions are installed. Ran the setup
A–B cells in a script and compared them with the notebook's expected outputs
(they match). Loaded Qwen3-0.6B on the laptop GPU and sampled from it (about
2 GB peak). Ran a 2-step CPU smoke test of the notebook's `make_config`,
`GRPOTrainer` and `save_run` code on a tiny random model with stub rewards
(none of my graded functions were written). Explained the assignment and
proposed a local/GPU split. Adapted AGENTS.md, ai-logging.md and CLAUDE.md
from Homework 2 to Homework 3 and added a .gitignore.

**How I checked it:** Not yet checked.

**Outcome:** Not yet decided.

## [2026-12-06 19:10]

**Context:** Setup C (`score`), Problem 1 (`make_prompt`), Problem 2
(`progress_score`), Problem 3 (`advantages_5_1`, `advantages_no_division`);
Problem 4 first-run save.

**Prompt/request:** Start working: write the code cells, then run Setup to
Problem 3 locally.

**What Claude did:** Claude-authored code: wrote the four specified
"Your code" functions from the notebook's descriptions. Added a cell after the
Problem 4 first training run that saves it with `save_run(first_try,
"first_try")`, and changed the two diagnosis cells and the memory-free cell to
use the saved log and model, so the first run can be reloaded with `load_run`
and evaluated on my laptop. Ran Setup to Problem 3 on my laptop GPU
(RTX 2060, 6 GB) with outputs saved in the notebook. Did not write `my_score`
or any analysis answers.

**How I checked it:** All five check cells print exactly the expected output
from the notebook. Extra edge cases also behaved as specified: empty reply,
backticks, chain on the last line after text, no spaces, a longer chain with
the same result, text after the chain, and a chain that matches leading steps
and then fails on a kind error (scores 0, since a chain that does not run
earns 0).

**Outcome:** Not yet reviewed.
