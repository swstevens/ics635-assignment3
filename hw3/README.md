# ICS 635 — Homework 3 student materials

1. Read **ASSIGNMENT.pdf** for the requirements and grading.
2. Open **hw3.ipynb** and work through it in order. Cells marked **Your code**
   hold the functions you write; each is followed by a check cell. For the
   first four the notebook gives the output the check should print. Problem 5's
   output depends on the reward you design.
3. Write your analysis in Markdown cells beside the relevant notebook results.
4. Follow **Files to submit** in the assignment when creating your final archive.

## Set up Python with uv

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then open
a terminal in the extracted `hw3` folder and run:

```sh
uv sync --locked
```

This installs Python 3.13 if needed and creates a local `.venv` using the
package versions pinned in `uv.lock`. Dependencies are listed in `pyproject.toml`.
Open `hw3.ipynb` in VS Code and select the `.venv` interpreter as its kernel, and
skip the notebook's `%pip install` cell: everything it installs is already in
`.venv`.

If you do not use uv, select a kernel whose PyTorch can use the GPU
(`torch.cuda.is_available()` returns `True`), then run the notebook's first
cell. It installs the other packages with pip into that environment.

Run this on a 20 GB VRAM system you reach through the GPU Gateway: training
allocates about 14 GB of GPU memory at its peak, and PyTorch's cache holds up
to 19.7 GB, more than the 10 GB systems have. The first
run downloads the Qwen3-0.6B weights, about 1.5 GB, into your Hugging Face cache,
and the notebook saves each full training run to `grpo-chains/`, about 1.5 GB
each: leave at least 5 GB of disk free. Run one notebook at a time, so that no
second kernel competes for the GPU's memory.

## Sources

- Model: [`Qwen/Qwen3-0.6B`](https://huggingface.co/Qwen/Qwen3-0.6B).
  License: Apache-2.0.
