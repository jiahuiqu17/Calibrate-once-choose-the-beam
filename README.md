# Calibrate Once, Choose the Beam

**A pre-deployment compute-allocation rule for same-LM multimodal search.**

This repository is a lightweight landing page for the ICML 2026 SCALE workshop paper:

> Jiahui Qu, Yifang Qin, Boyang Zheng, Ziyi Zhou.  
> *Calibrate Once, Choose the Beam: A Pre-Deployment Compute-Allocation Rule for Same-LM Multimodal Search.*

Full experiment code is coming soon. For now, this repo contains the paper PDF, the method summary, and the exact reproduction protocol needed to rebuild the main measurements.

## Links

- [Paper PDF](paper/SCALE_ICML2026_CameraReady_Qu_et_al.pdf)
- [Main result figure](assets/fig1_teaser.png)
- [Design map figure](assets/fig2_design_map.png)

![One calibration scalar transfers across model size, modality, and task.](assets/fig1_teaser.png)

## Method

The deployment question is whether a fixed inference budget should buy more independent full-trajectory samples or a managed search frontier. The method calibrates the deployed language model once as its own pruning verifier, then uses that scalar to choose a beam width before running a sweep.

During calibration, a task oracle labels candidate successor states as true-improving or not. In mazes, the oracle label is whether exact BFS distance to the goal strictly decreases. The LM evaluator scores each successor; its pruning precision on endorsed successors is

```text
p = P(successor is true-improving | LM endorses successor).
```

Given mean optimal horizon `Lbar` and beam width `k`, the frontier-survival score is

```text
A_k = [1 - (1 - p)^k]^Lbar.
```

For a target success rate `tau`, choose the smallest affordable beam width whose score clears the target:

```text
k* = min { k : A_k >= tau }.
```

Equivalently, the required precision threshold for a fixed beam is

```text
p_req(k, Lbar, tau) = 1 - (1 - tau^(1 / Lbar))^(1 / k).
```

In new deployments, use the Wilson lower endpoint `p_low` instead of the point estimate when the calibration split is small.

## Reproduction Protocol

The core text-maze benchmark contains 100 guaranteed-solvable mazes: 34 easy `4x4`, 33 medium `5x5`, and 33 hard `6x6`, with mean optimal path length `Lbar = 7.98`. The disjoint holdout has 50 mazes with `Lbar = 7.96`.

1. **Calibration split.** Use 24 mazes, balanced across difficulty and disjoint from the evaluation sets.
2. **Run same-LM guided search.** Use the same checkpoint for proposer and pruning verifier. The calibration run uses `k = 2`.
3. **Label successors.** Label each successor with the local oracle. For mazes, a successor is positive iff BFS distance to the goal decreases.
4. **Measure deployment scalars.** Record pruning precision `p`, proposer recall `r`, mean horizon `Lbar`, and fallback/parser-rescue rate.
5. **Choose the beam.** Compute `A_k` or `p_req` for feasible widths, preferably using `p_low`.
6. **Confirm once.** Deploy the smallest affordable `k` that clears the target and confirm on one holdout width. Do not tune by a full beam sweep.

Reported text-maze calibration:

| Model | Calibration rows | p | Wilson 95% CI | Proposer recall |
| --- | ---: | ---: | ---: | ---: |
| Qwen2.5-7B-Instruct | 160 labeled successors | 0.816 | [0.749, 0.868] | 0.724 |
| Qwen2.5-3B-Instruct | same protocol | 0.755 | not reported here | 0.536 |

For `Qwen2.5-7B-Instruct`, `p = 0.816` and `Lbar = 7.96` predict `A_3 = 0.951`, placing the useful regime at `k = 3`. On matched single-A100 hardware, guided search solves `98/100` text mazes at `k = 3` in 14.4 seconds per maze, while SC-10 solves `9/100` in 17.7 seconds per maze.

## Parameters

| Component | Setting |
| --- | --- |
| Text models | Qwen2.5-7B-Instruct, Qwen2.5-3B-Instruct |
| Visual model | Qwen2.5-VL-7B |
| Proposer samples | up to `n = 3` legal successors per frontier state |
| Proposer temperature | `1.0` |
| Proposer max tokens | `10` for maze moves |
| Evaluator temperature | `0.1` |
| Evaluator max tokens | `50` for maze ratings |
| Endorsed ratings | `sure` or `likely` |
| Rating map | `sure -> 10`, `likely -> 1`, `impossible -> 0.1` |
| Pruning rule | keep the top `k` evaluator-ranked states at each layer |
| Self-consistency baseline | sample complete trajectories; accept if the full path is legal and reaches the goal |

## Prompt Templates

Braces mark runtime substitutions.

### Maze proposer

Temperature `1.0`, `max_tokens = 10`.

```text
You are navigating a maze.

Maze:
{maze}

Legend: S=start, E=end, .=path, #=wall
Current position: row {row}, col {col}
Path so far: {path}

Choose ONE direction to move toward E:
- U (up, row-1)
- D (down, row+1)
- L (left, col-1)
- R (right, col+1)

Avoid walls and visited positions.
If at E, say DONE.

Your move (U/D/L/R or DONE):
```

### Maze pruning verifier

Baseline evaluator variant E0. Temperature `0.1`, `max_tokens = 50`.

```text
Evaluate this maze-solving state.

Maze:
{maze}

Position: row {row}, col {col}
Path taken: {path}
Goal: reach E

Rate this position:
- "sure" if making progress toward E
- "likely" if reasonable but uncertain
- "impossible" if stuck or wrong direction

Rating:
```

Endorsed successors are those rated `sure` or `likely`. Pruning precision `p` is the fraction of endorsed successors whose oracle BFS distance to the goal strictly decreases.

### Gomoku probe

The board is rendered as a `9x9` ASCII grid using `X`, `O`, and `.`. The proposer emits a single coordinate `(row,col)` at temperature `1.0` with `max_tokens = 16`. The evaluator uses the same `sure` / `likely` / `impossible` scale on a two-ply continuation board with `max_tokens = 64`.

### Visual maze probe

For Qwen2.5-VL, each maze is rendered as a `512x512` PNG: black walls, white passable cells, green start, red goal, and blue current position. The proposer and evaluator receive the rendered image plus a short path-history text. Output formats and ordinal ratings match the text-maze prompts above.

## Additional Diagnostics

- **Hard-horizon stress split:** 50 disjoint winding-corridor mazes, `Lbar = 26.0`; separate 12-maze calibration gives `p = 2/3`. The IID rule refuses to certify `k <= 5` at `tau = 0.95`, while observed success reaches `50/50` at `k = 3`. This is the intended conservative failure mode.
- **Visual mazes:** branch-complete visual calibration on 24 rendered mazes gives `p_VL = 0.658` over 1032 visual successors, predicting `A_3 = 0.722`; observed holdout accuracy is `40/50 = 0.80`.
- **Gomoku:** same-LM two-ply guided search wins `100/100` games against same-LM Greedy and SC-5 opponents under matched call budgets.
- **Prompt stability:** four non-degenerate evaluator variants keep 7B precision in `[0.789, 0.878]`.
- **Learned-verifier probe:** leave-one-maze-out logistic regression with cheap surface features reaches precision `0.767`; adding Manhattan-distance features raises precision to `0.986`.

## Code Status

Code coming soon.

The release will include:

- MazeBench generation and splits.
- Calibration logging with oracle labels.
- Same-LM proposer/pruner guided search.
- Self-consistency baselines.
- Visual-maze rendering and Qwen2.5-VL evaluation.
- Gomoku probe scripts.
- Figure and table reproduction scripts.

## Repository Layout

```text
.
├── README.md
├── assets/
│   ├── fig1_teaser.png
│   ├── fig2_design_map.png
│   └── fig3_hard_stress_appendix.png
├── paper/
│   └── SCALE_ICML2026_CameraReady_Qu_et_al.pdf
└── code/
    └── README.md
```

## Citation

```bibtex
@inproceedings{qu2026calibrate,
  title = {Calibrate Once, Choose the Beam: A Pre-Deployment Compute-Allocation Rule for Same-LM Multimodal Search},
  author = {Qu, Jiahui and Qin, Yifang and Zheng, Boyang and Zhou, Ziyi},
  booktitle = {ICML 2026 SCALE Workshop},
  year = {2026}
}
```
