# Re-run comparison (2026-12-09 vs. original runs)

Original = the trial `report` uses per (language, model, mode, run) in `results/trials.jsonl` (2026-10-27 to 2026-12-07). Re-run = `results/rerun-20261209/trials.jsonl` (2026-12-09), 10 runs each, same prompts, efforts and token budgets (16,000; Carbon thinking 64,000). Both sets were re-scored with one scorer (HEAD build, current `data/` vectors); no score changed.

p = Welch's t-test on the scored runs; q = Benjamini–Hochberg over all 128 comparisons. Word overlap = share of the re-run's scored words that also appear among the original run's scored words. Providers are listed only where they changed.

## Summary

| Language | Arm | Models | Mean Δ (re-run − original) | Down | Up |
|---|---|---:|---:|---:|---:|
| en | no-thinking | 32 | -0.04 | 16 | 16 |
| en | thinking | 32 | +0.69 | 12 | 20 |
| ja | no-thinking | 32 | +0.30 | 13 | 19 |
| ja | thinking | 32 | +0.07 | 17 | 15 |
| all | all | 128 | +0.26 | 58 | 70 |

p < 0.05: 10 of 128 (about 6.4 expected by chance). Smallest q: 0.120.

## English

| Arm | Model | Original (mean ± SD, n) | Re-run (mean ± SD, n) | Δ | p | q | Word overlap | Reasoning tokens | Providers |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| no-thinking | meta/muse-wonder | 79.94 ± 3.86 (10) | 77.66 ± 3.42 (10) | -2.29 | 0.178 | 0.769 | 69% | 162 → 119 | Meta 10 → Google 6, Meta 4 |
| no-thinking | x-ai/grok-4.20 | 73.53 ± 1.87 (10) | 71.56 ± 2.53 (10) | -1.96 | 0.066 | 0.695 | 97% | 0 → 0 |  |
| no-thinking | x-ai/grok-4.5 | 77.12 ± 4.40 (10) | 75.24 ± 4.76 (10) | -1.88 | 0.371 | 0.913 | 67% | 378 → 374 |  |
| no-thinking | google/gemini-3.5-flash | 88.04 ± 2.00 (10) | 86.28 ± 2.47 (10) | -1.76 | 0.098 | 0.707 | 59% | 0 → 0 |  |
| no-thinking | google/gemini-3.6-flash | 87.76 ± 4.14 (10) | 86.19 ± 2.45 (10) | -1.57 | 0.318 | 0.879 | 60% | 0 → 0 |  |
| no-thinking | openai/gpt-5.6-sol | 82.67 ± 2.88 (10) | 81.52 ± 3.55 (10) | -1.15 | 0.437 | 0.913 | 61% | 0 → 0 |  |
| no-thinking | openai/gpt-5.6-luna | 82.18 ± 2.48 (10) | 81.46 ± 2.33 (10) | -0.72 | 0.511 | 0.913 | 74% | 0 → 0 |  |
| no-thinking | sakana/fugu-ultra-v2 | 80.89 ± 1.75 (10) | 80.29 ± 1.47 (10) | -0.59 | 0.422 | 0.913 | 81% | 327 → 336 |  |
| no-thinking | google/gemini-3.8-flash | 87.64 ± 2.97 (10) | 87.12 ± 1.91 (10) | -0.52 | 0.646 | 0.923 | 64% | 962 → 1192 |  |
| no-thinking | google/gemini-3.7-flash | 87.10 ± 2.90 (10) | 86.59 ± 3.37 (10) | -0.51 | 0.721 | 0.932 | 57% | 757 → 777 |  |
| no-thinking | google/gemini-4-carbon | 86.88 ± 2.66 (10) | 86.46 ± 2.77 (10) | -0.42 | 0.737 | 0.932 | 64% | 76 → 157 |  |
| no-thinking | anthropic/claude-opus-5.5 | 87.34 ± 0.34 (10) | 87.05 ± 0.82 (10) | -0.30 | 0.309 | 0.873 | 97% | 0 → 0 |  |
| no-thinking | anthropic/claude-haiku-5.5 | 84.91 ± 2.50 (10) | 84.67 ± 2.73 (10) | -0.24 | 0.838 | 0.950 | 71% | 0 → 0 | Claude Platform on AWS 10 → Claude Platform on AWS 9, Google 1 |
| no-thinking | google/gemini-4-hydrogen | 86.44 ± 2.67 (10) | 86.20 ± 2.25 (10) | -0.24 | 0.832 | 0.950 | 76% | 782 → 707 | Google 10 → Google 9, Google AI Studio 1 |
| no-thinking | openai/gpt-5.6-terra | 78.12 ± 3.17 (10) | 78.01 ± 2.32 (10) | -0.11 | 0.932 | 0.975 | 70% | 0 → 0 |  |
| no-thinking | x-ai/grok-4.3 | 72.25 ± 3.70 (10) | 72.19 ± 4.27 (10) | -0.06 | 0.975 | 0.975 | 81% | 0 → 0 |  |
| no-thinking | meta/muse-glimmer-30b | 73.66 ± 2.10 (10) | 73.72 ± 2.95 (10) | +0.07 | 0.953 | 0.975 | 83% | 177 → 452 | DeepInfra 10 → ModelRun 5, Together 3, DeepInfra 2 |
| no-thinking | x-ai/grok-4.20-multi-agent | 76.86 ± 4.08 (10) | 76.95 ± 2.93 (10) | +0.08 | 0.959 | 0.975 | 71% | 8738 → 7624 |  |
| no-thinking | anthropic/claude-fable-5.1 | 85.89 ± 2.32 (10) | 85.99 ± 1.68 (10) | +0.10 | 0.911 | 0.975 | 84% | 0 → 0 | Anthropic 10 → Anthropic 6, Azure 2, Google 2 |
| no-thinking | anthropic/claude-fable-5 | 84.84 ± 0.11 (10) | 85.01 ± 1.24 (10) | +0.16 | 0.687 | 0.932 | 31% | 13 → 13 | Anthropic 10 → Claude Platform on AWS 10 |
| no-thinking | openai/gpt-6-astra | 86.31 ± 2.51 (10) | 86.66 ± 2.09 (10) | +0.35 | 0.736 | 0.932 | 71% | 101 → 95 |  |
| no-thinking | meta/muse-spark-1.3 | 75.52 ± 4.09 (10) | 75.98 ± 2.18 (10) | +0.46 | 0.759 | 0.945 | 89% | 136 → 153 | Meta 10 → Meta 6, Google 4 |
| no-thinking | sakana/fugu-ultra | 79.54 ± 1.24 (10) | 80.01 ± 3.40 (10) | +0.47 | 0.690 | 0.932 | 77% | 280 → 309 |  |
| no-thinking | x-ai/grok-4.6 | 79.73 ± 2.56 (10) | 80.35 ± 2.83 (10) | +0.62 | 0.617 | 0.923 | 70% | 697 → 579 |  |
| no-thinking | x-ai/grok-4.7 | 77.99 ± 3.19 (10) | 78.62 ± 1.99 (10) | +0.62 | 0.608 | 0.923 | 60% | 426 → 429 |  |
| no-thinking | anthropic/claude-sonnet-5.5 | 86.13 ± 2.95 (10) | 86.81 ± 1.39 (10) | +0.68 | 0.520 | 0.913 | 71% | 0 → 0 |  |
| no-thinking | google/gemini-4-argon | 86.35 ± 1.69 (10) | 87.16 ± 2.45 (10) | +0.80 | 0.406 | 0.913 | 70% | 0 → 0 |  |
| no-thinking | openai/gpt-6.1-sol | 85.24 ± 2.40 (10) | 86.23 ± 2.28 (10) | +0.99 | 0.357 | 0.913 | 86% | 102 → 85 |  |
| no-thinking | google/gemini-4-neon | 87.87 ± 1.88 (10) | 88.92 ± 1.11 (10) | +1.05 | 0.149 | 0.727 | 60% | 912 → 964 |  |
| no-thinking | sakana/fugu-max | 86.54 ± 3.77 (10) | 87.73 ± 2.67 (10) | +1.18 | 0.430 | 0.913 | 47% | 1667 → 1316 |  |
| no-thinking | meta/muse-spark-open | 76.45 ± 2.71 (10) | 77.80 ± 3.43 (10) | +1.35 | 0.343 | 0.913 | 70% | 290 → 246 | Together 10 → BaseTen 4, Modal 3, Together 3 |
| no-thinking | google/gemini-3.5-flash-lite | 80.63 ± 2.86 (10) | 84.79 ± 3.05 (10) | +4.15 | 0.006 | 0.265 | 66% | 0 → 0 |  |
| thinking | anthropic/claude-haiku-5.5 | 82.73 ± 2.03 (10) | 81.08 ± 2.71 (10) | -1.65 | 0.144 | 0.727 | 67% | 564 → 577 | Claude Platform on AWS 10 → Claude Platform on AWS 9, Anthropic 1 |
| thinking | google/gemini-3.8-flash | 89.17 ± 2.84 (10) | 87.73 ± 2.51 (10) | -1.44 | 0.245 | 0.775 | 70% | 9499 → 9172 | Google 8, Google AI Studio 2 → Google 10 |
| thinking | google/gemini-4-hydrogen | 88.18 ± 1.30 (10) | 86.87 ± 2.25 (10) | -1.30 | 0.134 | 0.707 | 76% | 2322 → 2327 | Google 10 → Google 9, Google AI Studio 1 |
| thinking | google/gemini-4-carbon | 92.95 ± 1.29 (8) | 92.01 ± 1.51 (10) | -0.94 | 0.175 | 0.769 | 66% | 28890 → 34826 |  |
| thinking | openai/gpt-5.6-luna | 80.86 ± 2.80 (10) | 79.97 ± 2.41 (10) | -0.89 | 0.457 | 0.913 | 77% | 286 → 240 |  |
| thinking | anthropic/claude-fable-5.1 | 86.08 ± 1.55 (10) | 85.20 ± 2.11 (10) | -0.88 | 0.301 | 0.870 | 71% | 335 → 220 | Anthropic 10 → Google 4, Anthropic 3, Azure 3 |
| thinking | x-ai/grok-4.3 | 74.57 ± 2.11 (10) | 73.77 ± 3.52 (10) | -0.80 | 0.549 | 0.923 | 74% | 972 → 880 |  |
| thinking | meta/muse-wonder | 85.31 ± 3.43 (10) | 84.69 ± 2.56 (10) | -0.62 | 0.652 | 0.923 | 51% | 3068 → 3005 | Meta 10 → Google 7, Meta 3 |
| thinking | google/gemini-4-argon | 90.30 ± 1.58 (9) | 89.95 ± 1.44 (10) | -0.35 | 0.618 | 0.923 | 69% | 5598 → 3877 | Google 10 → Google 9, Google AI Studio 1 |
| thinking | anthropic/claude-opus-5.5 | 88.07 ± 1.44 (10) | 87.73 ± 2.55 (10) | -0.34 | 0.721 | 0.932 | 83% | 287 → 221 |  |
| thinking | anthropic/claude-sonnet-5.5 | 86.62 ± 2.26 (10) | 86.39 ± 1.18 (10) | -0.24 | 0.774 | 0.945 | 70% | 0 → 0 |  |
| thinking | openai/gpt-6.1-sol | 87.33 ± 2.03 (10) | 87.10 ± 2.14 (10) | -0.23 | 0.808 | 0.950 | 63% | 398 → 425 |  |
| thinking | x-ai/grok-4.20-multi-agent | 75.69 ± 2.29 (10) | 75.87 ± 3.31 (10) | +0.19 | 0.885 | 0.971 | 79% | 33358 → 33471 |  |
| thinking | google/gemini-4-neon | 90.19 ± 2.16 (10) | 90.61 ± 1.65 (10) | +0.42 | 0.635 | 0.923 | 59% | 3366 → 3781 | Google 10 → Google 9, Google AI Studio 1 |
| thinking | sakana/fugu-max | 87.43 ± 2.09 (10) | 87.87 ± 2.28 (10) | +0.45 | 0.654 | 0.923 | 54% | 1561 → 1505 |  |
| thinking | google/gemini-3.5-flash | 84.05 ± 2.74 (10) | 84.67 ± 3.10 (10) | +0.62 | 0.644 | 0.923 | 54% | 2153 → 2466 |  |
| thinking | sakana/fugu-ultra-v2 | 80.34 ± 1.65 (10) | 81.01 ± 1.87 (10) | +0.67 | 0.408 | 0.913 | 76% | 297 → 353 |  |
| thinking | sakana/fugu-ultra | 78.20 ± 2.02 (10) | 78.93 ± 2.76 (10) | +0.73 | 0.508 | 0.913 | 81% | 319 → 298 |  |
| thinking | meta/muse-glimmer-30b | 72.56 ± 2.91 (10) | 73.32 ± 2.80 (10) | +0.76 | 0.559 | 0.923 | 79% | 938 → 778 | DeepInfra 10 → Together 6, ModelRun 2, DeepInfra 2 |
| thinking | openai/gpt-5.6-terra | 77.31 ± 2.60 (10) | 78.18 ± 1.61 (10) | +0.87 | 0.383 | 0.913 | 81% | 20 → 40 |  |
| thinking | google/gemini-3.7-flash | 87.68 ± 1.20 (10) | 89.04 ± 1.22 (10) | +1.36 | 0.022 | 0.360 | 57% | 2108 → 2288 |  |
| thinking | x-ai/grok-4.6 | 80.47 ± 2.71 (10) | 82.06 ± 3.29 (10) | +1.59 | 0.254 | 0.775 | 46% | 1981 → 2246 |  |
| thinking | x-ai/grok-4.20 | 74.93 ± 2.74 (10) | 76.60 ± 3.45 (10) | +1.67 | 0.247 | 0.775 | 67% | 1882 → 1843 |  |
| thinking | x-ai/grok-4.7 | 78.77 ± 3.41 (10) | 80.46 ± 2.35 (10) | +1.69 | 0.214 | 0.775 | 50% | 1859 → 1361 |  |
| thinking | anthropic/claude-fable-5 | 84.79 ± 1.66 (10) | 86.69 ± 2.62 (10) | +1.90 | 0.071 | 0.695 | 64% | 67 → 120 | Anthropic 10 → Claude Platform on AWS 10 |
| thinking | meta/muse-spark-open | 79.65 ± 3.00 (10) | 81.59 ± 3.27 (10) | +1.94 | 0.184 | 0.769 | 79% | 2038 → 1956 | Together 9, BaseTen 1 → Together 5, BaseTen 3, Modal 2 |
| thinking | google/gemini-3.6-flash | 86.61 ± 2.13 (10) | 88.55 ± 2.97 (10) | +1.94 | 0.112 | 0.707 | 69% | 2660 → 2772 |  |
| thinking | google/gemini-3.5-flash-lite | 84.15 ± 3.57 (10) | 86.14 ± 2.89 (10) | +1.99 | 0.188 | 0.769 | 47% | 1818 → 1832 |  |
| thinking | openai/gpt-6-astra | 86.41 ± 1.47 (10) | 88.63 ± 0.85 (10) | +2.22 | 0.001 | 0.120 | 73% | 444 → 498 |  |
| thinking | openai/gpt-5.6-sol | 83.59 ± 3.34 (10) | 86.09 ± 3.47 (10) | +2.50 | 0.117 | 0.707 | 63% | 205 → 283 |  |
| thinking | meta/muse-spark-1.3 | 76.16 ± 2.60 (10) | 79.27 ± 1.72 (10) | +3.11 | 0.006 | 0.265 | 63% | 4899 → 4166 | Meta 10 → Google 7, Meta 3 |
| thinking | x-ai/grok-4.5 | 74.85 ± 3.76 (10) | 80.07 ± 4.17 (10) | +5.21 | 0.009 | 0.283 | 56% | 749 → 810 |  |

## Japanese

| Arm | Model | Original (mean ± SD, n) | Re-run (mean ± SD, n) | Δ | p | q | Word overlap | Reasoning tokens | Providers |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| no-thinking | google/gemini-4-carbon | 82.66 ± 1.73 (10) | 81.20 ± 2.27 (10) | -1.45 | 0.126 | 0.707 | 57% | 189 → 486 | Google 8, Google AI Studio 2 → Google 10 |
| no-thinking | google/gemini-3.8-flash | 82.82 ± 2.62 (10) | 81.68 ± 1.47 (10) | -1.14 | 0.250 | 0.775 | 40% | 474 → 438 |  |
| no-thinking | meta/muse-spark-open | 77.92 ± 1.66 (10) | 77.24 ± 2.70 (10) | -0.68 | 0.508 | 0.913 | 61% | 383 → 450 | Together 8, Makora 1, Nebius 1 → BaseTen 6, Together 4 |
| no-thinking | x-ai/grok-4.3 | 74.64 ± 3.52 (10) | 74.09 ± 3.21 (10) | -0.54 | 0.723 | 0.932 | 74% | 0 → 0 |  |
| no-thinking | google/gemini-4-argon | 83.52 ± 2.03 (10) | 83.07 ± 1.88 (10) | -0.45 | 0.614 | 0.923 | 57% | 0 → 0 |  |
| no-thinking | openai/gpt-6.1-sol | 81.61 ± 0.89 (10) | 81.17 ± 1.43 (10) | -0.43 | 0.429 | 0.913 | 61% | 189 → 214 |  |
| no-thinking | google/gemini-3.5-flash-lite | 77.72 ± 2.65 (10) | 77.35 ± 3.78 (10) | -0.37 | 0.803 | 0.950 | 51% | 0 → 0 |  |
| no-thinking | meta/muse-wonder | 77.50 ± 3.62 (10) | 77.16 ± 3.30 (10) | -0.34 | 0.831 | 0.950 | 74% | 237 → 230 | Meta 10 → Meta 8, Google 2 |
| no-thinking | google/gemini-3.5-flash | 76.56 ± 2.57 (10) | 76.23 ± 2.49 (10) | -0.33 | 0.774 | 0.945 | 79% | 0 → 0 |  |
| no-thinking | google/gemini-3.6-flash | 78.27 ± 1.60 (10) | 77.97 ± 3.25 (10) | -0.30 | 0.796 | 0.950 | 49% | 0 → 0 |  |
| no-thinking | anthropic/claude-haiku-5.5 | 78.17 ± 2.06 (10) | 77.87 ± 1.95 (10) | -0.30 | 0.741 | 0.932 | 63% | 0 → 0 | Claude Platform on AWS 10 → Claude Platform on AWS 9, Anthropic 1 |
| no-thinking | openai/gpt-5.6-terra | 75.57 ± 1.60 (10) | 75.36 ± 2.50 (10) | -0.21 | 0.829 | 0.950 | 70% | 0 → 0 |  |
| no-thinking | google/gemini-4-hydrogen | 80.02 ± 2.56 (10) | 79.88 ± 1.88 (10) | -0.14 | 0.887 | 0.971 | 63% | 666 → 546 |  |
| no-thinking | anthropic/claude-opus-5.5 | 79.73 ± 1.44 (10) | 79.76 ± 1.88 (10) | +0.03 | 0.971 | 0.975 | 74% | 0 → 0 |  |
| no-thinking | x-ai/grok-4.6 | 77.79 ± 1.54 (10) | 77.87 ± 0.76 (10) | +0.08 | 0.888 | 0.971 | 70% | 811 → 566 |  |
| no-thinking | x-ai/grok-4.20-multi-agent | 76.68 ± 2.23 (10) | 76.81 ± 2.02 (10) | +0.13 | 0.894 | 0.971 | 81% | 12316 → 12348 |  |
| no-thinking | anthropic/claude-fable-5 | 79.53 ± 2.49 (10) | 79.68 ± 2.42 (10) | +0.15 | 0.894 | 0.971 | 80% | 10 → 23 | Anthropic 10 → Claude Platform on AWS 10 |
| no-thinking | google/gemini-4-neon | 80.52 ± 1.36 (10) | 80.85 ± 1.44 (10) | +0.33 | 0.610 | 0.923 | 73% | 830 → 931 |  |
| no-thinking | anthropic/claude-sonnet-5.5 | 80.50 ± 1.64 (10) | 80.97 ± 2.02 (10) | +0.47 | 0.577 | 0.923 | 71% | 0 → 0 |  |
| no-thinking | sakana/fugu-max | 77.57 ± 1.83 (10) | 78.07 ± 1.04 (10) | +0.50 | 0.467 | 0.913 | 74% | 2092 → 1485 |  |
| no-thinking | anthropic/claude-fable-5.1 | 78.24 ± 1.67 (10) | 78.84 ± 2.93 (10) | +0.60 | 0.581 | 0.923 | 77% | 0 → 0 | Anthropic 10 → Anthropic 4, Azure 4, Google 2 |
| no-thinking | openai/gpt-5.6-sol | 78.00 ± 2.32 (10) | 78.63 ± 1.13 (10) | +0.63 | 0.452 | 0.913 | 80% | 0 → 0 |  |
| no-thinking | x-ai/grok-4.20 | 75.58 ± 2.03 (10) | 76.30 ± 1.63 (10) | +0.72 | 0.391 | 0.913 | 84% | 0 → 0 |  |
| no-thinking | openai/gpt-6-astra | 81.60 ± 1.74 (10) | 82.39 ± 1.49 (10) | +0.79 | 0.289 | 0.854 | 71% | 181 → 186 |  |
| no-thinking | sakana/fugu-ultra | 77.79 ± 2.08 (10) | 78.89 ± 1.86 (10) | +1.10 | 0.229 | 0.775 | 57% | 653 → 549 |  |
| no-thinking | sakana/fugu-ultra-v2 | 78.27 ± 1.73 (10) | 79.39 ± 1.27 (10) | +1.12 | 0.119 | 0.707 | 81% | 408 → 312 |  |
| no-thinking | openai/gpt-5.6-luna | 79.61 ± 0.97 (9) | 80.81 ± 1.81 (10) | +1.19 | 0.090 | 0.707 | 59% | 0 → 0 |  |
| no-thinking | meta/muse-glimmer-30b | 74.82 ± 1.71 (10) | 76.19 ± 2.04 (10) | +1.37 | 0.121 | 0.707 | 76% | 290 → 908 | DeepInfra 10 → Together 6, ModelRun 3, DeepInfra 1 |
| no-thinking | x-ai/grok-4.5 | 77.02 ± 2.38 (10) | 78.56 ± 2.98 (10) | +1.53 | 0.220 | 0.775 | 41% | 704 → 453 |  |
| no-thinking | x-ai/grok-4.7 | 77.02 ± 2.31 (10) | 78.59 ± 2.07 (10) | +1.56 | 0.128 | 0.707 | 61% | 753 → 767 |  |
| no-thinking | meta/muse-spark-1.3 | 75.07 ± 3.77 (10) | 76.95 ± 3.07 (10) | +1.88 | 0.239 | 0.775 | 63% | 279 → 294 | Meta 10 → Google 5, Meta 5 |
| no-thinking | google/gemini-3.7-flash | 80.57 ± 1.68 (10) | 82.58 ± 2.16 (10) | +2.01 | 0.033 | 0.468 | 50% | 479 → 472 |  |
| thinking | google/gemini-3.5-flash | 81.28 ± 1.46 (10) | 78.96 ± 2.11 (10) | -2.33 | 0.011 | 0.285 | 41% | 2518 → 2246 |  |
| thinking | openai/gpt-6-astra | 82.00 ± 1.50 (10) | 80.17 ± 2.54 (10) | -1.83 | 0.069 | 0.695 | 59% | 1127 → 1095 |  |
| thinking | x-ai/grok-4.20 | 76.74 ± 1.81 (10) | 75.22 ± 2.11 (10) | -1.52 | 0.101 | 0.707 | 69% | 2367 → 2542 |  |
| thinking | openai/gpt-5.6-luna | 77.68 ± 1.45 (10) | 76.48 ± 1.44 (10) | -1.20 | 0.080 | 0.707 | 69% | 908 → 740 |  |
| thinking | meta/muse-spark-1.3 | 77.72 ± 2.20 (9) | 77.01 ± 2.46 (9) | -0.72 | 0.525 | 0.913 | 52% | 7140 → 6808 | Meta 10 → Meta 5, Google 5 |
| thinking | google/gemini-4-hydrogen | 81.28 ± 2.65 (10) | 80.59 ± 1.40 (10) | -0.69 | 0.479 | 0.913 | 70% | 6229 → 5677 |  |
| thinking | anthropic/claude-haiku-5.5 | 79.70 ± 1.24 (10) | 79.02 ± 1.35 (10) | -0.68 | 0.255 | 0.775 | 64% | 801 → 764 | Claude Platform on AWS 10 → Claude Platform on AWS 9, Anthropic 1 |
| thinking | openai/gpt-5.6-sol | 80.56 ± 1.95 (10) | 79.91 ± 1.41 (10) | -0.65 | 0.401 | 0.913 | 69% | 924 → 684 |  |
| thinking | x-ai/grok-4.7 | 80.08 ± 2.25 (10) | 79.43 ± 3.40 (10) | -0.64 | 0.625 | 0.923 | 46% | 3262 → 7246 |  |
| thinking | meta/muse-spark-open | 78.05 ± 2.32 (10) | 77.45 ± 1.38 (10) | -0.60 | 0.490 | 0.913 | 59% | 2103 → 1516 | Together 9, Modal 1 → BaseTen 4, Modal 3, Together 2, Fireworks 1 |
| thinking | google/gemini-4-neon | 80.94 ± 2.18 (10) | 80.40 ± 0.70 (10) | -0.54 | 0.472 | 0.913 | 71% | 5885 → 6404 |  |
| thinking | meta/muse-glimmer-30b | 78.35 ± 1.85 (10) | 77.81 ± 2.11 (10) | -0.53 | 0.556 | 0.923 | 64% | 2150 → 2080 | DeepInfra 10 → ModelRun 5, Together 3, DeepInfra 2 |
| thinking | google/gemini-3.5-flash-lite | 77.86 ± 2.64 (10) | 77.56 ± 2.66 (10) | -0.31 | 0.798 | 0.950 | 46% | 1311 → 1534 |  |
| thinking | x-ai/grok-4.5 | 76.69 ± 1.34 (10) | 76.39 ± 1.43 (10) | -0.30 | 0.634 | 0.923 | 61% | 1069 → 1116 |  |
| thinking | anthropic/claude-opus-5.5 | 79.59 ± 1.31 (10) | 79.35 ± 1.50 (10) | -0.24 | 0.711 | 0.932 | 81% | 354 → 404 |  |
| thinking | x-ai/grok-4.3 | 74.23 ± 2.14 (10) | 74.13 ± 2.06 (10) | -0.10 | 0.915 | 0.975 | 74% | 1143 → 1250 |  |
| thinking | meta/muse-wonder | 80.46 ± 1.42 (10) | 80.42 ± 1.51 (10) | -0.04 | 0.955 | 0.975 | 53% | 4179 → 4664 | Meta 10 → Google 6, Meta 4 |
| thinking | sakana/fugu-ultra | 78.91 ± 2.13 (10) | 78.95 ± 2.72 (10) | +0.04 | 0.970 | 0.975 | 49% | 840 → 635 |  |
| thinking | anthropic/claude-fable-5 | 79.45 ± 2.28 (10) | 79.53 ± 2.13 (10) | +0.08 | 0.938 | 0.975 | 91% | 256 → 364 | Anthropic 10 → Claude Platform on AWS 10 |
| thinking | anthropic/claude-sonnet-5.5 | 79.64 ± 1.98 (10) | 79.92 ± 1.40 (10) | +0.28 | 0.723 | 0.932 | 66% | 124 → 150 |  |
| thinking | x-ai/grok-4.20-multi-agent | 77.18 ± 1.37 (10) | 77.48 ± 1.70 (10) | +0.29 | 0.676 | 0.932 | 79% | 49833 → 47258 |  |
| thinking | x-ai/grok-4.6 | 77.02 ± 2.13 (10) | 77.62 ± 1.93 (10) | +0.60 | 0.520 | 0.913 | 47% | 3044 → 3753 |  |
| thinking | sakana/fugu-max | 78.15 ± 2.27 (10) | 78.76 ± 1.41 (10) | +0.61 | 0.482 | 0.913 | 67% | 1396 → 2039 |  |
| thinking | openai/gpt-6.1-sol | 80.74 ± 1.94 (10) | 81.49 ± 1.78 (10) | +0.75 | 0.382 | 0.913 | 74% | 1064 → 1017 |  |
| thinking | openai/gpt-5.6-terra | 78.07 ± 2.08 (10) | 78.84 ± 2.74 (10) | +0.77 | 0.486 | 0.913 | 51% | 500 → 520 |  |
| thinking | google/gemini-3.6-flash | 80.74 ± 2.26 (10) | 81.78 ± 1.42 (10) | +1.04 | 0.238 | 0.775 | 46% | 2989 → 2323 |  |
| thinking | sakana/fugu-ultra-v2 | 79.03 ± 1.48 (10) | 80.08 ± 1.69 (10) | +1.05 | 0.155 | 0.729 | 70% | 680 → 581 |  |
| thinking | google/gemini-4-argon | 80.49 ± 1.78 (6) | 81.78 ± 1.74 (5) | +1.29 | 0.256 | 0.775 | 51% | 8723 → 12033 | Google 10 → Google 9, Google AI Studio 1 |
| thinking | anthropic/claude-fable-5.1 | 80.46 ± 2.15 (10) | 82.32 ± 1.45 (10) | +1.86 | 0.038 | 0.477 | 70% | 524 → 569 | Anthropic 10 → Google 5, Azure 3, Anthropic 2 |
| thinking | google/gemini-3.8-flash | 81.53 ± 1.89 (10) | 83.42 ± 1.47 (10) | +1.90 | 0.023 | 0.360 | 41% | 8087 → 11092 |  |
| thinking | google/gemini-3.7-flash | 81.14 ± 1.87 (10) | 83.21 ± 1.79 (10) | +2.07 | 0.021 | 0.360 | 46% | 2708 → 3009 |  |
| thinking | google/gemini-4-carbon | 80.08 (1) | 82.69 ± 1.35 (9) | +2.61 | – | – | 19% | 16779 → 40674 |  |

