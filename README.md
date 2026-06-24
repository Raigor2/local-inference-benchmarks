# Local Inference Benchmark — NVIDIA GeForce RTX 3090

Head-to-head benchmark of three open-weight **Turbo** image-generation models running
locally in ComfyUI on a single **NVIDIA GeForce RTX 3090** (24 GB). Identical prompt, seed, and
resolution across all models; throughput and GPU telemetry captured automatically.

**Live site:** _enable GitHub Pages, then your URL appears here_
(`https://<username>.github.io/local-inference-benchmarks/`)

## Results (mean of 10 clean runs each, 1024²)

| Model | Steps | it/s | Time/img | Img/min | Mean peak VRAM |
|---|---|---|---|---|---|
| Z-Image Turbo | 8 | 1.309 | 7.62 s | 7.88 | 21.7 GB |
| Boogu Turbo | 4 | 1.101 | 5.54 s | 10.82 | 20.58 GB |
| Krea 2 Turbo | 8 | 0.65 | 14.75 s | 4.07 | 18.75 GB |

- **Throughput (it/s)** is per-step engine speed, measured over the sampling window.
- **Time/img** is the real-world wait — fewer steps can win even on a bigger model.
- **VRAM** is the mean of each run's peak; all three fit under the 24 GB ceiling.

## Method

Each model was driven through the ComfyUI HTTP API with an identical prompt and a
fixed comparison seed (run 0), then random seeds for variety. Execution was timed
over the websocket progress stream; VRAM/util/temp/power were sampled in the
background per run. One warmup run per model was discarded.

**Note:** the warmup and the fixed-seed comparison run shared seed 42, which
triggered a ComfyUI execution-cache hit on run 0. Those cache-hit runs are excluded
from all aggregates here; the per-model numbers are computed from the remaining clean runs.

## Files

- `index.html` — landing page
- `dashboard.html` — interactive performance charts (Plotly)
- `report.html` — image comparison + per-model variety grids
- `images/` — generated images referenced by the report

## Prompt

> A weathered fisherman repairing a fishing net on a harbor dock at golden hour, holding the net in both hands, a wooden sign reading "HARBOR 7" on the wall behind him, photorealistic, cinematic lighting

## Licensing

Z-Image Turbo and Boogu Turbo are Apache-2.0. **Krea 2 Turbo** images are subject to the
**Krea 2 Community License Agreement** (attribution to Krea.ai; content filtering for
deployed applications). This repository is a personal benchmark, not affiliated with any
model author.
