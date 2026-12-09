# HW3 Runbook: GPU training, then local evaluation

Cells are named by section heading and their first line. "Skip" means do not
run: the cell already has the outputs your answers cite, and rerunning would
change the numbers.

The rule of thumb: **define everything, sample nothing from before Problem 4,
train and save on the GPU, measure on the laptop.**

---

## 0. Before the session (laptop)

- [ ] `my_score` final, prediction final (it cannot change after training).
- [ ] Save the notebook and commit.

## 1. Portal setup

1. Copy the `hw3/` folder to the portal **without** `.venv/` or `grpo-chains/`.
2. In `hw3/`: `uv sync --locked`
3. Open `hw3.ipynb`, select the `.venv` kernel.
4. Check in a scratch cell (delete it after):
   `import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))`
   → `True` and a 20 GB GPU.

The first run downloads Qwen3-0.6B (about 1.5 GB). Run one notebook at a time.

## 2. GPU session: which cells to run

> **Do not use Run All, Run Above, or Run Below.** Run only the cells marked
> "Run" below, **one at a time** (click each cell, Shift+Enter or the cell's ▷),
> going down the notebook in order. Anything not marked "Run" stays untouched:
> rerunning a sampling cell (e.g. a `torch.manual_seed(0)` cell before
> Problem 4) would overwrite the outputs your Problems 1–3 answers cite with
> different random results.

| Section | Cell (first line) | Run? |
|---|---|---|
| Before You Start | `%pip install …` | **Skip** (uv has everything) |
| Setup A | `import re` | Run |
| Setup A | `def run_chain(…)` | Run |
| Setup A | the three `run_chain(…)` / `for chain in …` examples | Optional (same output) |
| Setup B | `TEST_TEXTS = [` | Run |
| Setup B | `TASKS = [` | Run |
| Setup B | `import random` (the split) | Run |
| Setup B | `for request, solution in TEST_TASKS:` | Optional (same output) |
| Setup C | `def extract_chain(…)` | Run |
| Setup C | `def score(…)` | Run |
| Setup C | `score` check cell | Run (same output) |
| Setup D | `import torch` (tokenizer) | Run |
| Setup D | `model = AutoModelForCausalLM…` | **Skip** (base model not needed) |
| Setup D | `def sample_chains(…)` | Run |
| Setup D | `from collections import Counter` (`measure`) | Run |
| Problem 1 ① | `TOOL_LIST = …` | Run (same output) |
| Problem 1 ② | both `torch.manual_seed(0)` cells | **Skip** |
| Problem 1 ③ | `EXAMPLES = [` | Run |
| Problem 1 | `def make_prompt(…)` | Run |
| Problem 1 | `make_prompt` check cell | Run (same output) |
| Problem 1 ④ | all three `torch.manual_seed(0)` cells | **Skip** |
| Problem 2 ② | `torch.manual_seed(0)` (the ten groups) | **Skip** |
| Problem 2 ③ | `def steps_of(…)` | Run |
| Problem 2 | `def progress_score(…)` | Run |
| Problem 2 | `progress_score` check cell | Run (same output) |
| Problem 2 ④ | `for solution, texts in groups:` | **Skip** |
| Problem 2 ④ | `def runs(chain):` | **Skip**, see note below |
| — | **temporary cell** with `runs` (see note) | Run, then delete |
| Problem 3 | both advantage cells | Optional (same output) |
| Problem 4 ① | `from datasets import Dataset` | Run |
| Problem 4 ① | `def progress_reward(…)` | Run |
| Problem 4 ① | `from trl import …` (`make_config`) | Run |
| Problem 4 ① | `import os` (`save_run` / `load_run`) | Run |
| Problem 4 ① | `first_try = GRPOTrainer(` | **Run: training, 60 steps** |
| Problem 4 ① | `first_try_log = save_run(first_try, …)` | **Run: saves `first_try`** |
| Problem 4 ② | `log = first_try_log` (table) | Run (seconds) |
| Problem 4 ② | `torch.manual_seed(0)` (8 rollouts) | Run (seconds) |
| Problem 4 ③ | `import gc` (frees memory) | Run |
| Problem 4 ④ | `trainer = GRPOTrainer(` | **Run: training, 800 steps** |
| Problem 4 ④ | `log = save_run(trainer, "problem4")` | **Run: saves `problem4`** + table |
| Result | all three `torch.manual_seed(0)` cells | **Skip**, done on the laptop |
| Problem 5 | `def my_score(…)` | Run |
| Problem 5 | `my_score` check cell | Run (should end `0.370 … words \| unique \| count`) |
| Problem 5 ③ | `import gc` (reads problem4 log, frees memory) | Run |
| Problem 5 ③ | `def my_reward(…)` / `my_trainer = …` | **Run: training, 800 steps** |
| Problem 5 ④ | `my_log = save_run(my_trainer, "problem5")` | **Run: saves `problem5`** + table |
| Problem 5 ④ | `pd.DataFrame({` (side by side) | Run (seconds) |
| Problem 5 ④ | both `torch.manual_seed(0)` cells | **Skip**, done on the laptop |

**Note on `runs`:** its cell defines `runs` and then loops over `groups`, which
only exists if the Problem 2 sampling ran. Running it would raise an error and
replace the output your Problem 2 answer cites. Instead, add a temporary cell
just above `def my_score`, run it, and delete it after the session:

```python
def runs(chain):
    try:
        for text in TEST_TEXTS:
            run_chain(chain, text)
        return True
    except Exception:
        return False
```

Expected GPU time: about 1–1.5 h for the three runs. Peak memory is about 14 GB.
The optional extension (extra credit) is not being done, so skip everything
under "Optional Extension".

## 3. Bring back

- [ ] `hw3.ipynb` (saved, with the training outputs)
- [ ] `grpo-chains/`: `first_try-*`, `problem4-*`, `problem5-*`, about 1.5 GB
      per run

Put both in your local `hw3/`. `grpo-chains/` is git-ignored.

## 4. Laptop: evaluation (RTX 2060)

1. Open the returned notebook with the local `.venv` kernel.
2. Same rule as section 2: **no Run All / Run Above / Run Below**; run cells
   one at a time. Run the same "Run" definition cells as in section 2, but **no training
   cells, no save cells, no memory-free cells**, and use the temporary `runs`
   cell again.
3. **Result:** add a temporary cell above the Result section:
   ```python
   log, trained = load_run("problem4")
   ```
   Then run the three Result cells (training count, held-out count, misses).
4. **Problem 5:** add a temporary cell above the two Problem 5 count cells:
   ```python
   trained = None; import gc; gc.collect(); torch.cuda.empty_cache()
   my_log, my_trained = load_run("problem5")
   ```
   Then run both `torch.manual_seed(0)` count cells.
5. Delete the temporary cells and save.

Expect a few minutes per 50-request count on the 2060.

## 5. Write-up and submit

- [ ] Answers: Problem 4, Result, Problem 5 (Q1–Q3). Leave the extension's
      answer cell as it is.
- [ ] Your own `README.md` (replace the course one): setup, run steps, and the
      hardware split (portal GPU for training, RTX 2060 for Problems 1–3 and
      evaluation)
- [ ] `ai-use.md`: fill in "How I checked it" / "Outcome" on every entry
- [ ] `stevens_shea_hw3.zip` with only `hw3.ipynb`, `README.md`, `ai-use.md`.
      No `grpo-chains/`, no `.venv`.
