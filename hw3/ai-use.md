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

**Prompt/request:** "Let's get started on working." I did not ask Claude to
write the graded code; Claude wrote it on its own initiative, and I objected
once I saw it.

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

## [2026-12-06 19:40]

**Context:** Problem 1 results (cells 35, 36, 44, 45, 47), before writing the
Problem 1 answers.

**Prompt/request:** Go over the results so I know how to start Problem 1.

**What Claude did:** Computed summary statistics from my saved outputs
(stray pipes in most common answers 27/50 to 0/50, real tool names only 23/50
to 50/50, mean chain length 8.8 to 3.1 tools, distinct most common answers
25 to 33). Pointed to the evidence for each question and explained the
concept behind Q2 (zero rewards give zero advantages and zero gradient).
Corrected its own earlier mistake about which requests the 3 first-prompt
correct rollouts came from. Did not write the answers.

**How I checked it:** Not yet checked.

**Outcome:** Not yet decided.

## [2026-12-07 17:59]

**Context:** Problem 1 and Problem 2 deliverable questions (answer cells).

**Prompt/request:** Lead me through each question with guiding questions
instead of giving the answers, then review my written answers and supply
specific statistics from my outputs.

**What Claude did:** Asked one guiding question at a time for Problem 1
(Q1 rollout format and request dependence, Q2 zero rewards giving zero
advantages and a zero update, Q3 what the few-shot prompt changed) and
Problem 2 (Q1 all-equal counts, Q2 why all-correct and all-wrong groups
both give zero advantages, Q3 why each still-equal group was not separated).
Explained few-shot prompting (in-context examples, no weight change).
Counted statistics from my saved outputs and reviewed my drafts for errors.
Claude made several mistakes along the way that I caught or that it corrected:
it said 4 of 10 groups stayed all equal with `progress_score` (it is 5), it
listed the notebook's 50/400 without restating my own 59/400, which led me to
put the wrong number in my answer, and its first reviews did not reread my
latest draft.

**How I checked it:** Compared the statistics with the printed outputs in
Problem 1 ② and ④ and Problem 2 ② and ④, and counted the all-equal rows myself
(my count of 5 corrected Claude's 4).

**Outcome:** I wrote all Problem 1 and 2 answers myself; Claude's role was
guiding questions, statistics and review. I adopted the statistics and
corrections I agreed with, after checking them against my outputs.
