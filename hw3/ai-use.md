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

**How I checked it:** The checks were run by Claude and reported to me with
their output: `torch.cuda.is_available()` is True on the RTX 2060, the library
versions match the ones the assignment pins, and the setup A–B outputs match
the expected outputs printed in the notebook. The AI policy in AGENTS.md is the
one I gave Claude (AI use is allowed, but I must be able to defend every
decision).

**Outcome:** Used the environment, the local/GPU split and the agent files.
The .gitignore was later extended at my request (model weights, editor files,
secrets).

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
earns 0). These checks were run by Claude; I saw the results.

**Outcome:** Kept as written. Because I had already seen the code, I decided
to keep it rather than rewrite it, and to focus on understanding it well
enough to defend it. The Problem 1–3 outputs in the notebook were produced
with this code. The first-run save cell was kept, because it lets me evaluate
the first training run on my laptop.

## [2026-12-06 19:40]

**Context:** Problem 1 results (the ② Diagnose and ④ Check again outputs),
before writing the Problem 1 answers.

**Prompt/request:** Go over the results so I know how to start Problem 1.

**What Claude did:** Computed summary statistics from my saved outputs
(stray pipes in most common answers 27/50 to 0/50, real tool names only 23/50
to 50/50, mean chain length 8.8 to 3.1 tools, distinct most common answers
25 to 33). Pointed to the evidence for each question and explained the
concept behind Q2 (zero rewards give zero advantages and zero gradient).
Corrected its own earlier mistake about which requests the 3 first-prompt
correct rollouts came from. Did not write the answers.

**How I checked it:** Checked the statistics against the printed outputs when
writing and reviewing my answers (see the next entry).

**Outcome:** The walkthrough covered all three questions at once, which was too
much to work from; I asked Claude to go one question at a time instead (next
entry). I used the statistics in my answers after checking them.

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

## [2026-12-07 20:35]

**Context:** Problem 3 answers, Problem 4 (Q4 discussion), Problem 5 reward
design (`my_score`), prediction, and the check cell; planning the GPU session.

**Prompt/request:** Work through Problem 3 and Problem 4 Q4 with guiding
questions; design and write `my_score` together; review my prediction; run the
Problem 5 check cell for me; write a runbook for the GPU session.

**What Claude did:** Asked guiding questions for Problem 3 (group means,
centered values, standard deviations; why dividing erases the 8x gap) and
Problem 4 Q4 (what the lower learning rate, warmup and KL term each prevent,
and the one-change run that would test each). Explained the KL term. Gave a
cost-benefit comparison of keeping my reward design versus changing it to
discourage shortcuts; I chose to keep it. Reviewed each version of my
`my_score` and pointed out bugs: `runs(completion)` instead of `runs(chain)`,
the kind check comparing tool names instead of output values, and a wrong
chain being able to reach 1.0. Gave me the length-cutoff lines and the
output-kind line when I asked for them. Listed every possible score total to
find a tie between different combinations of parts; I chose the final weights
(length 0.26, last tool 0.2, kind 0.04). Reviewed my prediction for
contradictions (single-chain collapse vs. learning request words; entropy vs.
`frac_reward_zero_std`) and suggested checkable sentences, three of which
I completed myself. Fixed typos in my prediction cell at my request. Ran the
Problem 5 check cell in a scratch copy (all assertions pass; MY_EXAMPLE
earns 0.370). Wrote RUNBOOK.md for the GPU session and local evaluation.
One mistake: Claude first described the 8x gap without the division as
matching "the reward gap"; the best rewards differ by 4x, and the 8x is the
gap between each best rollout and the rest of its group. Claude corrected this
when reviewing my Problem 3 answer.

**How I checked it:** Worked through Problem 3 step by step: I computed the
means and centered values myself, Claude showed the standard deviation
calculation, and the results match the notebook's printed advantages.
MY_EXAMPLE's score worked out by hand (0.2 + 0.04 + 0.13 = 0.37) matches the
check output Claude ran. The
table of all possible score totals confirmed that the final weights give
16 distinct totals with a maximum of 0.5 for a wrong chain. The check cell
will be run in the notebook during the GPU session.

**Outcome:** I designed the reward, chose its weights, and wrote the
prediction; Claude reviewed and supplied specific lines on request. Final
weights are mine.

## [2026-12-09 05:20]

**Context:** GPU portal session setup (RUNBOOK.md sections 1–2).

**Prompt/request:** Walk me through the runbook on the portal; fix the hw3
`.venv` kernel not showing in VS Code; make the runbook say explicitly not to
run the notebook top to bottom.

**What Claude did:** Checked the portal state (GPU, uv, git, notebook cells)
and listed which cells to run and which to skip, by first line. Diagnosed the
missing kernel: `.venv` and `ipykernel` were fine, but VS Code was not finding
the environment, so Claude registered it as a Jupyter kernel
(`ipykernel install --user --name hw3`). Edited RUNBOOK.md sections 2 and 4 to
forbid Run All / Run Above / Run Below and require running only the marked
cells one at a time, because rerunning seeded sampling cells would overwrite
the outputs my Problems 1–3 answers cite.

**How I checked it:** Not yet checked.

**Outcome:** Not yet decided.

## [2026-12-09 06:10]

**Context:** GPU portal session: running the RUNBOOK section 2 cells and the
three training runs (first_try, problem4, problem5).

**Prompt/request:** Execute the runbook cells for me instead of running them by
hand in VS Code (after the VS Code kernel kept getting disposed), and tell me how
long it will take.

**What Claude did:** Wrote a script (nbclient, hw3 `.venv` kernel) that ran only
the runbook's "Run" cells, in order, one at a time, and left every skipped
cell untouched. The temporary `runs` function and the GPU check were sent to the
kernel instead of being added as notebook cells. The script compared each check cell
(`score`, `TOOL_LIST`, `make_prompt`, `progress_score`) with its committed output
and would have stopped before training on a mismatch. All four matched.
Monitored the run: one transient CUDA OOM warning at the start of the problem4
trainer (the allocator recovered, no error), 60 steps in 147 s, then 800 steps in
about 20 min for each long run. Claude's mistake: the script ran its temporary
snippets with notebook index 0, so the GPU-check code overwrote the title
markdown cell. Claude found this by diffing against the last commit and restored
the cell; every cell source and id now matches the commit, and only the run
cells' outputs changed.

**How I checked it:** Not yet checked.

**Outcome:** Not yet decided.

## [2026-12-09 06:25]

**Context:** Evaluation (Result section and the Problem 5 counts), run on the
portal instead of the laptop.

**Prompt/request:** Run the evaluation on the portal since no code was left to
write.

**What Claude did:** Confirmed no "Your code" cells were left unfinished, then
ran the runbook section 4 cells with a fixed script: definitions (the four
check cells matched the committed outputs again), `load_run("problem4")`, the
three Result cells, then the memory-free plus `load_run("problem5")` and the two
Problem 5 count cells. Temporary snippets ran in a cell appended at the end and
removed afterwards; the notebook was checked against the last commit (same
cells, ids and sources; only the five evaluation outputs changed).

**How I checked it:** Not yet checked.

**Outcome:** Not yet decided.
