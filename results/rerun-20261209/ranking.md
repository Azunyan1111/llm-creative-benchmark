# LLM Creativity Benchmark (DAT) — Ranking

Generated: 2026-12-09 04:25 JST · Trials: 1280 · Total cost: $41.5158

Score = Divergent Association Task (Olson et al., 2021): mean cosine distance of the first 7 valid words × 100. Higher is more divergent (humans average ≈ 78, SD ≈ 6).

- thinking = reasoning effort `high`; no-thinking = effort `none` where the provider allows switching reasoning off, otherwise the weakest effort the provider accepts (`minimal` or `low`) — see the Effort column and the average reasoning tokens.
- English uses GloVe 840B-300d (the paper's model) with the reference dictionary; Japanese uses fastText cc.ja.300 (Common Crawl + Wikipedia). Scores are comparable within a language, not across languages.
- Unscorable = the reply had fewer than 7 valid dictionary words; such trials are excluded from the mean.

## English

| Model | Family | thinking (mean ± SD) | no-thinking (mean ± SD) | Δ (thinking − no-thinking) |
|---|---|---:|---:|---:|
| google/gemini-4-carbon | Gemini 4 | 92.01 ± 1.51 (high) | 86.46 ± 2.77 (low) | +5.54 |
| google/gemini-4-neon | Gemini 4 | 90.61 ± 1.65 (high) | 88.92 ± 1.11 (low) | +1.69 |
| google/gemini-4-argon | Gemini Argon | 89.95 ± 1.44 (high) | 87.16 ± 2.45 (low) | +2.79 |
| google/gemini-3.7-flash | Gemini Flash | 89.04 ± 1.22 (high) | 86.59 ± 3.37 (low) | +2.45 |
| openai/gpt-6-astra | GPT-6 | 88.63 ± 0.85 (high) | 86.66 ± 2.09 (low) | +1.97 |
| google/gemini-3.6-flash | Gemini Flash | 88.55 ± 2.97 (high) | 86.19 ± 2.45 (minimal) | +2.36 |
| sakana/fugu-max | Sakana | 87.87 ± 2.28 (high) | 87.73 ± 2.67 (high) | +0.15 |
| anthropic/claude-opus-5.5 | Claude 5.5 | 87.73 ± 2.55 (high) | 87.05 ± 0.82 (low) | +0.69 |
| google/gemini-3.8-flash | Gemini Flash | 87.73 ± 2.51 (high) | 87.12 ± 1.91 (low) | +0.61 |
| openai/gpt-6.1-sol | GPT-6.1 | 87.10 ± 2.14 (high) | 86.23 ± 2.28 (low) | +0.87 |
| google/gemini-4-hydrogen | Gemini 4 | 86.87 ± 2.25 (high) | 86.20 ± 2.25 (low) | +0.68 |
| anthropic/claude-sonnet-5.5 | Claude 5.5 | 86.39 ± 1.18 (high) | 86.81 ± 1.39 (low) | -0.43 |
| anthropic/claude-fable-5 | Claude Fable | 86.69 ± 2.62 (high) | 85.01 ± 1.24 (low) | +1.69 |
| google/gemini-3.5-flash | Gemini Flash | 84.67 ± 3.10 (high) | 86.28 ± 2.47 (minimal) | -1.61 |
| google/gemini-3.5-flash-lite | Gemini Flash | 86.14 ± 2.89 (high) | 84.79 ± 3.05 (minimal) | +1.35 |
| openai/gpt-5.6-sol | GPT-5.6 | 86.09 ± 3.47 (high) | 81.52 ± 3.55 (none) | +4.58 |
| anthropic/claude-fable-5.1 | Claude Fable | 85.20 ± 2.11 (high) | 85.99 ± 1.68 (low) | -0.79 |
| meta/muse-wonder | Meta Muse | 84.69 ± 2.56 (high) | 77.66 ± 3.42 (minimal) | +7.03 |
| anthropic/claude-haiku-5.5 | Claude 5.5 | 81.08 ± 2.71 (high) | 84.67 ± 2.73 (none) | -3.58 |
| x-ai/grok-4.6 | Grok | 82.06 ± 3.29 (high) | 80.35 ± 2.83 (low) | +1.72 |
| meta/muse-spark-open | Meta Muse | 81.59 ± 3.27 (high) | 77.80 ± 3.43 (low) | +3.79 |
| openai/gpt-5.6-luna | GPT-5.6 | 79.97 ± 2.41 (high) | 81.46 ± 2.33 (none) | -1.49 |
| sakana/fugu-ultra-v2 | Sakana | 81.01 ± 1.87 (high) | 80.29 ± 1.47 (high) | +0.72 |
| x-ai/grok-4.7 | Grok | 80.46 ± 2.35 (high) | 78.62 ± 1.99 (low) | +1.85 |
| x-ai/grok-4.5 | Grok | 80.07 ± 4.17 (high) | 75.24 ± 4.76 (low) | +4.83 |
| sakana/fugu-ultra | Sakana | 78.93 ± 2.76 (high) | 80.01 ± 3.40 (high) | -1.07 |
| meta/muse-spark-1.3 | Meta Muse | 79.27 ± 1.72 (high) | 75.98 ± 2.18 (minimal) | +3.29 |
| openai/gpt-5.6-terra | GPT-5.6 | 78.18 ± 1.61 (high) | 78.01 ± 2.32 (none) | +0.16 |
| x-ai/grok-4.20-multi-agent | Grok | 75.87 ± 3.31 (high) | 76.95 ± 2.93 (low) | -1.07 |
| x-ai/grok-4.20 | Grok | 76.60 ± 3.45 (enabled) | 71.56 ± 2.53 (disabled) | +5.04 |
| x-ai/grok-4.3 | Grok | 73.77 ± 3.52 (high) | 72.19 ± 4.27 (none) | +1.58 |
| meta/muse-glimmer-30b | Meta Muse | 73.32 ± 2.80 (high) | 73.72 ± 2.95 (low) | -0.40 |

### thinking

| Rank | Model | Family | Effort | Mean | SD | Min | Max | Scored/N | Errors | Unscorable | Avg reasoning tokens |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | google/gemini-4-carbon | Gemini 4 | high | 92.01 | 1.51 | 89.77 | 94.01 | 10/10 | 0 | 0 | 34826 |
| 2 | google/gemini-4-neon | Gemini 4 | high | 90.61 | 1.65 | 88.47 | 93.19 | 10/10 | 0 | 0 | 3781 |
| 3 | google/gemini-4-argon | Gemini Argon | high | 89.95 | 1.44 | 87.91 | 91.91 | 10/10 | 0 | 0 | 3877 |
| 4 | google/gemini-3.7-flash | Gemini Flash | high | 89.04 | 1.22 | 86.98 | 91.50 | 10/10 | 0 | 0 | 2288 |
| 5 | openai/gpt-6-astra | GPT-6 | high | 88.63 | 0.85 | 87.20 | 89.67 | 10/10 | 0 | 0 | 498 |
| 6 | google/gemini-3.6-flash | Gemini Flash | high | 88.55 | 2.97 | 81.66 | 91.65 | 10/10 | 0 | 0 | 2772 |
| 7 | sakana/fugu-max | Sakana | high | 87.87 | 2.28 | 84.23 | 91.28 | 10/10 | 0 | 0 | 1505 |
| 8 | anthropic/claude-opus-5.5 | Claude 5.5 | high | 87.73 | 2.55 | 82.90 | 91.83 | 10/10 | 0 | 0 | 221 |
| 9 | google/gemini-3.8-flash | Gemini Flash | high | 87.73 | 2.51 | 85.14 | 92.49 | 10/10 | 0 | 0 | 9172 |
| 10 | openai/gpt-6.1-sol | GPT-6.1 | high | 87.10 | 2.14 | 83.45 | 89.59 | 10/10 | 0 | 0 | 425 |
| 11 | google/gemini-4-hydrogen | Gemini 4 | high | 86.87 | 2.25 | 82.83 | 90.17 | 10/10 | 0 | 0 | 2327 |
| 12 | anthropic/claude-fable-5 | Claude Fable | high | 86.69 | 2.62 | 81.63 | 89.67 | 10/10 | 0 | 0 | 120 |
| 13 | anthropic/claude-sonnet-5.5 | Claude 5.5 | high | 86.39 | 1.18 | 84.01 | 87.54 | 10/10 | 0 | 0 | 0 |
| 14 | google/gemini-3.5-flash-lite | Gemini Flash | high | 86.14 | 2.89 | 81.86 | 90.74 | 10/10 | 0 | 0 | 1832 |
| 15 | openai/gpt-5.6-sol | GPT-5.6 | high | 86.09 | 3.47 | 79.91 | 89.73 | 10/10 | 0 | 0 | 283 |
| 16 | anthropic/claude-fable-5.1 | Claude Fable | high | 85.20 | 2.11 | 81.82 | 88.93 | 10/10 | 0 | 0 | 220 |
| 17 | meta/muse-wonder | Meta Muse | high | 84.69 | 2.56 | 81.34 | 88.32 | 10/10 | 0 | 0 | 3005 |
| 18 | google/gemini-3.5-flash | Gemini Flash | high | 84.67 | 3.10 | 79.87 | 89.74 | 10/10 | 0 | 0 | 2466 |
| 19 | x-ai/grok-4.6 | Grok | high | 82.06 | 3.29 | 77.37 | 87.31 | 10/10 | 0 | 0 | 2246 |
| 20 | meta/muse-spark-open | Meta Muse | high | 81.59 | 3.27 | 76.50 | 85.20 | 10/10 | 0 | 0 | 1956 |
| 21 | anthropic/claude-haiku-5.5 | Claude 5.5 | high | 81.08 | 2.71 | 76.89 | 85.35 | 10/10 | 0 | 0 | 577 |
| 22 | sakana/fugu-ultra-v2 | Sakana | high | 81.01 | 1.87 | 78.74 | 83.91 | 10/10 | 0 | 0 | 353 |
| 23 | x-ai/grok-4.7 | Grok | high | 80.46 | 2.35 | 76.63 | 82.97 | 10/10 | 0 | 0 | 1361 |
| 24 | x-ai/grok-4.5 | Grok | high | 80.07 | 4.17 | 70.94 | 85.74 | 10/10 | 0 | 0 | 810 |
| 25 | openai/gpt-5.6-luna | GPT-5.6 | high | 79.97 | 2.41 | 76.24 | 84.64 | 10/10 | 0 | 0 | 240 |
| 26 | meta/muse-spark-1.3 | Meta Muse | high | 79.27 | 1.72 | 77.13 | 81.72 | 10/10 | 0 | 0 | 4166 |
| 27 | sakana/fugu-ultra | Sakana | high | 78.93 | 2.76 | 75.59 | 84.03 | 10/10 | 0 | 0 | 298 |
| 28 | openai/gpt-5.6-terra | GPT-5.6 | high | 78.18 | 1.61 | 74.88 | 79.98 | 10/10 | 0 | 0 | 40 |
| 29 | x-ai/grok-4.20 | Grok | enabled | 76.60 | 3.45 | 72.12 | 83.66 | 10/10 | 0 | 0 | 1843 |
| 30 | x-ai/grok-4.20-multi-agent | Grok | high | 75.87 | 3.31 | 71.73 | 80.65 | 10/10 | 0 | 0 | 33471 |
| 31 | x-ai/grok-4.3 | Grok | high | 73.77 | 3.52 | 66.21 | 77.28 | 10/10 | 0 | 0 | 880 |
| 32 | meta/muse-glimmer-30b | Meta Muse | high | 73.32 | 2.80 | 69.68 | 79.35 | 10/10 | 0 | 0 | 778 |

### no-thinking

| Rank | Model | Family | Effort | Mean | SD | Min | Max | Scored/N | Errors | Unscorable | Avg reasoning tokens |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | google/gemini-4-neon | Gemini 4 | low | 88.92 | 1.11 | 86.88 | 90.71 | 10/10 | 0 | 0 | 964 |
| 2 | sakana/fugu-max | Sakana | high | 87.73 | 2.67 | 82.46 | 91.01 | 10/10 | 0 | 0 | 1316 |
| 3 | google/gemini-4-argon | Gemini Argon | low | 87.16 | 2.45 | 82.95 | 90.46 | 10/10 | 0 | 0 | 0 |
| 4 | google/gemini-3.8-flash | Gemini Flash | low | 87.12 | 1.91 | 83.70 | 89.83 | 10/10 | 0 | 0 | 1192 |
| 5 | anthropic/claude-opus-5.5 | Claude 5.5 | low | 87.05 | 0.82 | 84.87 | 87.95 | 10/10 | 0 | 0 | 0 |
| 6 | anthropic/claude-sonnet-5.5 | Claude 5.5 | low | 86.81 | 1.39 | 85.24 | 90.17 | 10/10 | 0 | 0 | 0 |
| 7 | openai/gpt-6-astra | GPT-6 | low | 86.66 | 2.09 | 82.43 | 88.94 | 10/10 | 0 | 0 | 95 |
| 8 | google/gemini-3.7-flash | Gemini Flash | low | 86.59 | 3.37 | 82.19 | 92.21 | 10/10 | 0 | 0 | 777 |
| 9 | google/gemini-4-carbon | Gemini 4 | low | 86.46 | 2.77 | 81.26 | 89.82 | 10/10 | 0 | 0 | 157 |
| 10 | google/gemini-3.5-flash | Gemini Flash | minimal | 86.28 | 2.47 | 80.34 | 88.94 | 10/10 | 0 | 0 | 0 |
| 11 | openai/gpt-6.1-sol | GPT-6.1 | low | 86.23 | 2.28 | 81.71 | 89.67 | 10/10 | 0 | 0 | 85 |
| 12 | google/gemini-4-hydrogen | Gemini 4 | low | 86.20 | 2.25 | 82.05 | 89.28 | 10/10 | 0 | 0 | 707 |
| 13 | google/gemini-3.6-flash | Gemini Flash | minimal | 86.19 | 2.45 | 81.07 | 89.19 | 10/10 | 0 | 0 | 0 |
| 14 | anthropic/claude-fable-5.1 | Claude Fable | low | 85.99 | 1.68 | 82.92 | 88.73 | 10/10 | 0 | 0 | 0 |
| 15 | anthropic/claude-fable-5 | Claude Fable | low | 85.01 | 1.24 | 83.21 | 86.91 | 10/10 | 0 | 0 | 13 |
| 16 | google/gemini-3.5-flash-lite | Gemini Flash | minimal | 84.79 | 3.05 | 78.85 | 89.93 | 10/10 | 0 | 0 | 0 |
| 17 | anthropic/claude-haiku-5.5 | Claude 5.5 | none | 84.67 | 2.73 | 80.39 | 89.01 | 10/10 | 0 | 0 | 0 |
| 18 | openai/gpt-5.6-sol | GPT-5.6 | none | 81.52 | 3.55 | 77.48 | 87.25 | 10/10 | 0 | 0 | 0 |
| 19 | openai/gpt-5.6-luna | GPT-5.6 | none | 81.46 | 2.33 | 77.39 | 84.91 | 10/10 | 0 | 0 | 0 |
| 20 | x-ai/grok-4.6 | Grok | low | 80.35 | 2.83 | 74.83 | 84.90 | 10/10 | 0 | 0 | 579 |
| 21 | sakana/fugu-ultra-v2 | Sakana | high | 80.29 | 1.47 | 77.17 | 82.38 | 10/10 | 0 | 0 | 336 |
| 22 | sakana/fugu-ultra | Sakana | high | 80.01 | 3.40 | 75.00 | 86.04 | 10/10 | 0 | 0 | 309 |
| 23 | x-ai/grok-4.7 | Grok | low | 78.62 | 1.99 | 75.84 | 82.13 | 10/10 | 0 | 0 | 429 |
| 24 | openai/gpt-5.6-terra | GPT-5.6 | none | 78.01 | 2.32 | 75.13 | 82.00 | 10/10 | 0 | 0 | 0 |
| 25 | meta/muse-spark-open | Meta Muse | low | 77.80 | 3.43 | 72.17 | 82.07 | 10/10 | 0 | 0 | 246 |
| 26 | meta/muse-wonder | Meta Muse | minimal | 77.66 | 3.42 | 73.42 | 83.65 | 10/10 | 0 | 0 | 119 |
| 27 | x-ai/grok-4.20-multi-agent | Grok | low | 76.95 | 2.93 | 73.26 | 80.80 | 10/10 | 0 | 0 | 7624 |
| 28 | meta/muse-spark-1.3 | Meta Muse | minimal | 75.98 | 2.18 | 73.20 | 79.99 | 10/10 | 0 | 0 | 153 |
| 29 | x-ai/grok-4.5 | Grok | low | 75.24 | 4.76 | 65.99 | 84.02 | 10/10 | 0 | 0 | 374 |
| 30 | meta/muse-glimmer-30b | Meta Muse | low | 73.72 | 2.95 | 68.48 | 77.43 | 10/10 | 0 | 0 | 452 |
| 31 | x-ai/grok-4.3 | Grok | none | 72.19 | 4.27 | 65.86 | 78.58 | 10/10 | 0 | 0 | 0 |
| 32 | x-ai/grok-4.20 | Grok | disabled | 71.56 | 2.53 | 68.42 | 76.22 | 10/10 | 0 | 0 | 0 |

## 日本語

| Model | Family | thinking (mean ± SD) | no-thinking (mean ± SD) | Δ (thinking − no-thinking) |
|---|---|---:|---:|---:|
| google/gemini-3.8-flash | Gemini Flash | 83.42 ± 1.47 (high) | 81.68 ± 1.47 (low) | +1.74 |
| google/gemini-3.7-flash | Gemini Flash | 83.21 ± 1.79 (high) | 82.58 ± 2.16 (low) | +0.63 |
| google/gemini-4-argon | Gemini Argon | 81.78 ± 1.74 (high) | 83.07 ± 1.88 (low) | -1.29 |
| google/gemini-4-carbon | Gemini 4 | 82.69 ± 1.35 (high) | 81.20 ± 2.27 (low) | +1.49 |
| openai/gpt-6-astra | GPT-6 | 80.17 ± 2.54 (high) | 82.39 ± 1.49 (low) | -2.22 |
| anthropic/claude-fable-5.1 | Claude Fable | 82.32 ± 1.45 (high) | 78.84 ± 2.93 (low) | +3.48 |
| google/gemini-3.6-flash | Gemini Flash | 81.78 ± 1.42 (high) | 77.97 ± 3.25 (minimal) | +3.81 |
| openai/gpt-6.1-sol | GPT-6.1 | 81.49 ± 1.78 (high) | 81.17 ± 1.43 (low) | +0.32 |
| anthropic/claude-sonnet-5.5 | Claude 5.5 | 79.92 ± 1.40 (high) | 80.97 ± 2.02 (low) | -1.05 |
| google/gemini-4-neon | Gemini 4 | 80.40 ± 0.70 (high) | 80.85 ± 1.44 (low) | -0.45 |
| openai/gpt-5.6-luna | GPT-5.6 | 76.48 ± 1.44 (high) | 80.81 ± 1.81 (none) | -4.32 |
| google/gemini-4-hydrogen | Gemini 4 | 80.59 ± 1.40 (high) | 79.88 ± 1.88 (low) | +0.71 |
| meta/muse-wonder | Meta Muse | 80.42 ± 1.51 (high) | 77.16 ± 3.30 (minimal) | +3.26 |
| sakana/fugu-ultra-v2 | Sakana | 80.08 ± 1.69 (high) | 79.39 ± 1.27 (high) | +0.70 |
| openai/gpt-5.6-sol | GPT-5.6 | 79.91 ± 1.41 (high) | 78.63 ± 1.13 (none) | +1.27 |
| anthropic/claude-opus-5.5 | Claude 5.5 | 79.35 ± 1.50 (high) | 79.76 ± 1.88 (low) | -0.41 |
| anthropic/claude-fable-5 | Claude Fable | 79.53 ± 2.13 (high) | 79.68 ± 2.42 (low) | -0.15 |
| x-ai/grok-4.7 | Grok | 79.43 ± 3.40 (high) | 78.59 ± 2.07 (low) | +0.85 |
| anthropic/claude-haiku-5.5 | Claude 5.5 | 79.02 ± 1.35 (high) | 77.87 ± 1.95 (none) | +1.14 |
| google/gemini-3.5-flash | Gemini Flash | 78.96 ± 2.11 (high) | 76.23 ± 2.49 (minimal) | +2.72 |
| sakana/fugu-ultra | Sakana | 78.95 ± 2.72 (high) | 78.89 ± 1.86 (high) | +0.06 |
| openai/gpt-5.6-terra | GPT-5.6 | 78.84 ± 2.74 (high) | 75.36 ± 2.50 (none) | +3.48 |
| sakana/fugu-max | Sakana | 78.76 ± 1.41 (high) | 78.07 ± 1.04 (high) | +0.69 |
| x-ai/grok-4.5 | Grok | 76.39 ± 1.43 (high) | 78.56 ± 2.98 (low) | -2.17 |
| x-ai/grok-4.6 | Grok | 77.62 ± 1.93 (high) | 77.87 ± 0.76 (low) | -0.25 |
| meta/muse-glimmer-30b | Meta Muse | 77.81 ± 2.11 (high) | 76.19 ± 2.04 (low) | +1.62 |
| google/gemini-3.5-flash-lite | Gemini Flash | 77.56 ± 2.66 (high) | 77.35 ± 3.78 (minimal) | +0.20 |
| x-ai/grok-4.20-multi-agent | Grok | 77.48 ± 1.70 (high) | 76.81 ± 2.02 (low) | +0.66 |
| meta/muse-spark-open | Meta Muse | 77.45 ± 1.38 (high) | 77.24 ± 2.70 (low) | +0.21 |
| meta/muse-spark-1.3 | Meta Muse | 77.01 ± 2.46 (high) | 76.95 ± 3.07 (minimal) | +0.06 |
| x-ai/grok-4.20 | Grok | 75.22 ± 2.11 (enabled) | 76.30 ± 1.63 (disabled) | -1.09 |
| x-ai/grok-4.3 | Grok | 74.13 ± 2.06 (high) | 74.09 ± 3.21 (none) | +0.04 |

### thinking

| Rank | Model | Family | Effort | Mean | SD | Min | Max | Scored/N | Errors | Unscorable | Avg reasoning tokens |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | google/gemini-3.8-flash | Gemini Flash | high | 83.42 | 1.47 | 81.54 | 86.11 | 10/10 | 0 | 0 | 11092 |
| 2 | google/gemini-3.7-flash | Gemini Flash | high | 83.21 | 1.79 | 80.23 | 85.38 | 10/10 | 0 | 0 | 3009 |
| 3 | google/gemini-4-carbon | Gemini 4 | high | 82.69 | 1.35 | 80.78 | 84.74 | 9/10 | 0 | 1 | 45193 |
| 4 | anthropic/claude-fable-5.1 | Claude Fable | high | 82.32 | 1.45 | 80.37 | 85.05 | 10/10 | 0 | 0 | 569 |
| 5 | google/gemini-4-argon | Gemini Argon | high | 81.78 | 1.74 | 79.85 | 84.35 | 5/10 | 0 | 5 | 8069 |
| 6 | google/gemini-3.6-flash | Gemini Flash | high | 81.78 | 1.42 | 79.74 | 84.86 | 10/10 | 0 | 0 | 2323 |
| 7 | openai/gpt-6.1-sol | GPT-6.1 | high | 81.49 | 1.78 | 78.71 | 84.28 | 10/10 | 0 | 0 | 1017 |
| 8 | google/gemini-4-hydrogen | Gemini 4 | high | 80.59 | 1.40 | 78.46 | 83.19 | 10/10 | 0 | 0 | 5677 |
| 9 | meta/muse-wonder | Meta Muse | high | 80.42 | 1.51 | 77.81 | 82.59 | 10/10 | 0 | 0 | 4664 |
| 10 | google/gemini-4-neon | Gemini 4 | high | 80.40 | 0.70 | 79.50 | 81.49 | 10/10 | 0 | 0 | 6404 |
| 11 | openai/gpt-6-astra | GPT-6 | high | 80.17 | 2.54 | 77.42 | 84.03 | 10/10 | 0 | 0 | 1095 |
| 12 | sakana/fugu-ultra-v2 | Sakana | high | 80.08 | 1.69 | 78.08 | 84.14 | 10/10 | 0 | 0 | 581 |
| 13 | anthropic/claude-sonnet-5.5 | Claude 5.5 | high | 79.92 | 1.40 | 77.60 | 81.82 | 10/10 | 0 | 0 | 150 |
| 14 | openai/gpt-5.6-sol | GPT-5.6 | high | 79.91 | 1.41 | 77.37 | 82.48 | 10/10 | 0 | 0 | 684 |
| 15 | anthropic/claude-fable-5 | Claude Fable | high | 79.53 | 2.13 | 77.51 | 84.55 | 10/10 | 0 | 0 | 364 |
| 16 | x-ai/grok-4.7 | Grok | high | 79.43 | 3.40 | 73.81 | 84.64 | 10/10 | 0 | 0 | 7246 |
| 17 | anthropic/claude-opus-5.5 | Claude 5.5 | high | 79.35 | 1.50 | 77.18 | 82.72 | 10/10 | 0 | 0 | 404 |
| 18 | anthropic/claude-haiku-5.5 | Claude 5.5 | high | 79.02 | 1.35 | 76.49 | 81.13 | 10/10 | 0 | 0 | 764 |
| 19 | google/gemini-3.5-flash | Gemini Flash | high | 78.96 | 2.11 | 76.70 | 82.56 | 10/10 | 0 | 0 | 2246 |
| 20 | sakana/fugu-ultra | Sakana | high | 78.95 | 2.72 | 73.21 | 82.49 | 10/10 | 0 | 0 | 635 |
| 21 | openai/gpt-5.6-terra | GPT-5.6 | high | 78.84 | 2.74 | 74.64 | 82.76 | 10/10 | 0 | 0 | 520 |
| 22 | sakana/fugu-max | Sakana | high | 78.76 | 1.41 | 76.34 | 80.55 | 10/10 | 0 | 0 | 2039 |
| 23 | meta/muse-glimmer-30b | Meta Muse | high | 77.81 | 2.11 | 74.13 | 80.62 | 10/10 | 0 | 0 | 2080 |
| 24 | x-ai/grok-4.6 | Grok | high | 77.62 | 1.93 | 74.33 | 80.81 | 10/10 | 0 | 0 | 3753 |
| 25 | google/gemini-3.5-flash-lite | Gemini Flash | high | 77.56 | 2.66 | 73.14 | 82.77 | 10/10 | 0 | 0 | 1534 |
| 26 | x-ai/grok-4.20-multi-agent | Grok | high | 77.48 | 1.70 | 76.25 | 80.71 | 10/10 | 0 | 0 | 47258 |
| 27 | meta/muse-spark-open | Meta Muse | high | 77.45 | 1.38 | 75.44 | 79.15 | 10/10 | 0 | 0 | 1516 |
| 28 | meta/muse-spark-1.3 | Meta Muse | high | 77.01 | 2.46 | 73.76 | 79.39 | 9/10 | 0 | 1 | 5787 |
| 29 | openai/gpt-5.6-luna | GPT-5.6 | high | 76.48 | 1.44 | 74.71 | 78.58 | 10/10 | 0 | 0 | 740 |
| 30 | x-ai/grok-4.5 | Grok | high | 76.39 | 1.43 | 74.74 | 79.66 | 10/10 | 0 | 0 | 1116 |
| 31 | x-ai/grok-4.20 | Grok | enabled | 75.22 | 2.11 | 71.75 | 78.61 | 10/10 | 0 | 0 | 2542 |
| 32 | x-ai/grok-4.3 | Grok | high | 74.13 | 2.06 | 70.95 | 77.63 | 10/10 | 0 | 0 | 1250 |

### no-thinking

| Rank | Model | Family | Effort | Mean | SD | Min | Max | Scored/N | Errors | Unscorable | Avg reasoning tokens |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | google/gemini-4-argon | Gemini Argon | low | 83.07 | 1.88 | 79.62 | 85.79 | 10/10 | 0 | 0 | 0 |
| 2 | google/gemini-3.7-flash | Gemini Flash | low | 82.58 | 2.16 | 78.11 | 85.03 | 10/10 | 0 | 0 | 472 |
| 3 | openai/gpt-6-astra | GPT-6 | low | 82.39 | 1.49 | 80.47 | 84.82 | 10/10 | 0 | 0 | 186 |
| 4 | google/gemini-3.8-flash | Gemini Flash | low | 81.68 | 1.47 | 79.16 | 84.52 | 10/10 | 0 | 0 | 438 |
| 5 | google/gemini-4-carbon | Gemini 4 | low | 81.20 | 2.27 | 78.59 | 85.39 | 10/10 | 0 | 0 | 486 |
| 6 | openai/gpt-6.1-sol | GPT-6.1 | low | 81.17 | 1.43 | 78.66 | 84.04 | 10/10 | 0 | 0 | 214 |
| 7 | anthropic/claude-sonnet-5.5 | Claude 5.5 | low | 80.97 | 2.02 | 77.12 | 84.41 | 10/10 | 0 | 0 | 0 |
| 8 | google/gemini-4-neon | Gemini 4 | low | 80.85 | 1.44 | 78.49 | 83.53 | 10/10 | 0 | 0 | 931 |
| 9 | openai/gpt-5.6-luna | GPT-5.6 | none | 80.81 | 1.81 | 77.91 | 84.32 | 10/10 | 0 | 0 | 0 |
| 10 | google/gemini-4-hydrogen | Gemini 4 | low | 79.88 | 1.88 | 76.84 | 82.32 | 10/10 | 0 | 0 | 546 |
| 11 | anthropic/claude-opus-5.5 | Claude 5.5 | low | 79.76 | 1.88 | 77.72 | 83.66 | 10/10 | 0 | 0 | 0 |
| 12 | anthropic/claude-fable-5 | Claude Fable | low | 79.68 | 2.42 | 76.13 | 83.30 | 10/10 | 0 | 0 | 23 |
| 13 | sakana/fugu-ultra-v2 | Sakana | high | 79.39 | 1.27 | 77.48 | 81.29 | 10/10 | 0 | 0 | 312 |
| 14 | sakana/fugu-ultra | Sakana | high | 78.89 | 1.86 | 76.53 | 82.72 | 10/10 | 0 | 0 | 549 |
| 15 | anthropic/claude-fable-5.1 | Claude Fable | low | 78.84 | 2.93 | 76.07 | 84.55 | 10/10 | 0 | 0 | 0 |
| 16 | openai/gpt-5.6-sol | GPT-5.6 | none | 78.63 | 1.13 | 76.94 | 80.31 | 10/10 | 0 | 0 | 0 |
| 17 | x-ai/grok-4.7 | Grok | low | 78.59 | 2.07 | 73.96 | 81.90 | 10/10 | 0 | 0 | 767 |
| 18 | x-ai/grok-4.5 | Grok | low | 78.56 | 2.98 | 74.41 | 84.06 | 10/10 | 0 | 0 | 453 |
| 19 | sakana/fugu-max | Sakana | high | 78.07 | 1.04 | 75.99 | 79.72 | 10/10 | 0 | 0 | 1485 |
| 20 | google/gemini-3.6-flash | Gemini Flash | minimal | 77.97 | 3.25 | 71.96 | 82.71 | 10/10 | 0 | 0 | 0 |
| 21 | anthropic/claude-haiku-5.5 | Claude 5.5 | none | 77.87 | 1.95 | 73.26 | 80.53 | 10/10 | 0 | 0 | 0 |
| 22 | x-ai/grok-4.6 | Grok | low | 77.87 | 0.76 | 76.83 | 78.81 | 10/10 | 0 | 0 | 566 |
| 23 | google/gemini-3.5-flash-lite | Gemini Flash | minimal | 77.35 | 3.78 | 72.09 | 85.00 | 10/10 | 0 | 0 | 0 |
| 24 | meta/muse-spark-open | Meta Muse | low | 77.24 | 2.70 | 70.64 | 80.15 | 10/10 | 0 | 0 | 450 |
| 25 | meta/muse-wonder | Meta Muse | minimal | 77.16 | 3.30 | 74.18 | 83.08 | 10/10 | 0 | 0 | 230 |
| 26 | meta/muse-spark-1.3 | Meta Muse | minimal | 76.95 | 3.07 | 73.52 | 82.51 | 10/10 | 0 | 0 | 294 |
| 27 | x-ai/grok-4.20-multi-agent | Grok | low | 76.81 | 2.02 | 73.49 | 79.01 | 10/10 | 0 | 0 | 12348 |
| 28 | x-ai/grok-4.20 | Grok | disabled | 76.30 | 1.63 | 74.40 | 79.17 | 10/10 | 0 | 0 | 0 |
| 29 | google/gemini-3.5-flash | Gemini Flash | minimal | 76.23 | 2.49 | 73.36 | 79.71 | 10/10 | 0 | 0 | 0 |
| 30 | meta/muse-glimmer-30b | Meta Muse | low | 76.19 | 2.04 | 72.11 | 79.16 | 10/10 | 0 | 0 | 908 |
| 31 | openai/gpt-5.6-terra | GPT-5.6 | none | 75.36 | 2.50 | 70.64 | 79.80 | 10/10 | 0 | 0 | 0 |
| 32 | x-ai/grok-4.3 | Grok | none | 74.09 | 3.21 | 69.93 | 78.97 | 10/10 | 0 | 0 | 0 |

## Appendix: words per trial

### English · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 0: **84.91** — umbrella, justice, volcano, whisper, democracy, hamster, sculpture

### English · openai/gpt-5.6-terra · thinking (effort=high)

- run 0: **78.44** — apple, justice, whisper, mountain, child, shadow, festival

### English · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 0: **79.82** — stone, whisper, justice, butterfly, thunder, memory, spoon

### English · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 0: **82.75** — lantern, justice, whisper, canyon, button, sorrow, harvest

### English · openai/gpt-5.6-luna · thinking (effort=high)

- run 0: **79.23** — elephant, democracy, spoon, thunder, bread, childhood, shadow

### English · openai/gpt-5.6-sol · thinking (effort=high)

- run 0: **89.73** — democracy, avocado, comet, lullaby, jealousy, hammer, cottage

### English · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 0: **85.72** — elephant, democracy, thunder, velvet, hunger, galaxy, arithmetic

### English · google/gemini-3.8-flash · no-thinking (effort=low)

- run 0: **84.23** — thunder, jealousy, elbow, parliament, soup, eternity, shovel

### English · openai/gpt-6-astra · no-thinking (effort=low)

- run 0: **87.97** — galaxy, violin, justice, fungus, hurricane, laughter, needle

### English · google/gemini-3.7-flash · no-thinking (effort=low)

- run 0: **86.36** — justice, elbow, thunder, fungus, anvil, nostalgia, century

### English · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 0: **89.19** — quark, grief, syrup, glacier, algorithm, nostalgia, combustion

### English · openai/gpt-6.1-sol · thinking (effort=high)

- run 0: **86.58** — democracy, jellyfish, velvet, galaxy, laughter, canyon, perfume

### English · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 0: **87.49** — grief, silicon, concept, glacier, microbe, nostalgia, pavement

### English · google/gemini-3.6-flash · thinking (effort=high)

- run 0: **88.38** — nostalgia, glacier, sledgehammer, vinegar, octopus, spleen, syllable

### English · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 0: **83.97** — nebula, justice, spoon, whisper, horizon, melody, brick

### English · google/gemini-3.5-flash · thinking (effort=high)

- run 0: **87.06** — grief, octopus, soap, glacier, democracy, gravity, ancestor

### English · google/gemini-3.7-flash · thinking (effort=high)

- run 0: **89.64** — envy, zipper, jellyfish, galaxy, treaty, vinegar, spleen

### English · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 0: **86.89** — justice, grief, winter, galaxy, thimble, liver, honey

### English · openai/gpt-6-astra · thinking (effort=high)

- run 0: **87.79** — galaxy, vinegar, jealousy, elbow, democracy, velvet, mosquito

### English · google/gemini-4-argon · no-thinking (effort=low)

- run 0: **87.33** — giraffe, justice, spoon, tornado, syllable, century, grief

### English · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 0: **86.64** — glacier, grief, octopus, vinegar, anvil, horizon, democracy

### English · google/gemini-4-hydrogen · thinking (effort=high)

- run 0: **88.93** — courage, octopus, cinnamon, glacier, trampoline, debt, symphony

### English · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 0: **70.68** — ocean, whisper, mountain, justice, laughter, shadow, freedom

### English · google/gemini-4-neon · no-thinking (effort=low)

- run 0: **86.88** — jealousy, octopus, glacier, scissors, cinnamon, nostril, century

### English · x-ai/grok-4.20 · thinking (effort=enabled)

- run 0: **83.66** — love, table, eagle, carrot, bicycle, justice, volcano

### English · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 0: **73.26** — happiness, elephant, mountain, justice, ocean, poem, thunder

### English · x-ai/grok-4.3 · thinking (effort=high)

- run 0: **76.67** — chair, happiness, cloud, friendship, knife, wisdom, flower

### English · x-ai/grok-4.3 · no-thinking (effort=none)

- run 0: **71.77** — apple, river, freedom, mountain, silence, whisper, horizon

### English · x-ai/grok-4.5 · no-thinking (effort=low)

- run 0: **74.91** — tree, justice, cloud, pencil, happiness, ocean, idea

### English · x-ai/grok-4.5 · thinking (effort=high)

- run 0: **80.40** — brick, democracy, octopus, bread, envy, lightning, hammer

### English · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 0: **79.63** — love, elephant, hammer, justice, cactus, bicycle, poetry

### English · google/gemini-4-neon · thinking (effort=high)

- run 0: **88.47** — jealousy, mustard, ankle, symphony, submarine, eclipse, giraffe

### English · x-ai/grok-4.6 · no-thinking (effort=low)

- run 0: **74.83** — mountain, butterfly, justice, spoon, thunder, dream, sand

### English · x-ai/grok-4.6 · thinking (effort=high)

- run 0: **86.09** — octopus, democracy, pancake, hurricane, liver, chimney, grief

### English · x-ai/grok-4.7 · no-thinking (effort=low)

- run 0: **78.30** — ocean, needle, laughter, stone, child, music, desert

### English · meta/muse-wonder · no-thinking (effort=minimal)

- run 0: **75.48** — mountain, spoon, happiness, thunder, baby, sand, justice

### English · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 0: **77.01** — freedom, stone, music, hunger, thunder, childhood, mirror

### English · meta/muse-spark-open · thinking (effort=high)

- run 0: **81.51** — ocean, lamp, symphony, justice, winter, cactus, childhood

### English · meta/muse-spark-open · no-thinking (effort=low)

- run 0: **76.35** — galaxy, thunder, harvest, mirror, journey, laughter, shadow

### English · google/gemini-4-argon · thinking (effort=high)

- run 0: **89.75** — cinnamon, democracy, iguana, melody, glacier, jealousy, anvil

### English · meta/muse-glimmer-30b · thinking (effort=high)

- run 0: **73.97** — love, mountain, paper, silence, fire, child, music

### English · meta/muse-spark-1.3 · thinking (effort=high)

- run 0: **78.37** — elephant, bread, ocean, winter, elbow, castle, hammer

### English · x-ai/grok-4.7 · thinking (effort=high)

- run 0: **82.72** — button, mountain, sparrow, truth, grief, water, birthday

### English · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 0: **85.77** — gravity, spoon, jealousy, volcano, algebra, butterfly, democracy

### English · anthropic/claude-fable-5 · thinking (effort=high)

- run 0: **89.67** — microbe, avalanche, jealousy, spoon, galaxy, democracy, tadpole

### English · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 0: **75.70** — mountain, child, candle, ocean, idea, silence, paper

### English · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 0: **87.16** — cat, spoon, justice, volcano, whisper, algebra, umbrella

### English · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 0: **87.54** — volcano, justice, spoon, nostalgia, whale, algebra, umbrella

### English · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 0: **84.87** — volcano, spoon, jealousy, giraffe, algebra, pillow, thunder

### English · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 0: **91.83** — galaxy, spoon, jealousy, giraffe, mortgage, sandal, algebra

### English · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 0: **87.54** — volcano, justice, spoon, nostalgia, whale, algebra, umbrella

### English · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 0: **83.62** — thunder, sugar, mirror, justice, glacier, pillow, harvest

### English · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 0: **88.93** — spoon, galaxy, justice, bacteria, tornado, violin, giraffe

### English · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 0: **78.27** — sorrow, tiger, bread, thunder, elbow, hammer, justice

### English · google/gemini-3.8-flash · thinking (effort=high)

- run 0: **85.37** — mosquito, galaxy, canyon, anvil, melody, shadow, vinegar

### English · sakana/fugu-ultra · thinking (effort=high)

- run 0: **78.24** — mountain, laughter, violin, justice, ocean, bread, shadow

### English · sakana/fugu-max · thinking (effort=high)

- run 0: **84.23** — squid, grief, needle, vinegar, canyon, debt, shadow

### English · sakana/fugu-max · no-thinking (effort=high)

- run 0: **90.36** — anvil, nostalgia, cactus, verdict, kidney, syllable, lightning

### 日本語 · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 0: **80.56** — 蜃気楼, 憎悪, 素数, 珊瑚, 嗅覚, 隕石, 郷愁

### English · sakana/fugu-ultra · no-thinking (effort=high)

- run 0: **80.96** — mountain, butterfly, bread, hammer, laughter, justice, clock

### 日本語 · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 0: **79.16** — 砂漠, 友情, 針, 雷, 祭り, 眠り, 鏡

### English · meta/muse-wonder · thinking (effort=high)

- run 0: **81.34** — elephant, potato, hammer, ocean, galaxy, justice, anger

### English · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 0: **79.97** — ocean, hammer, grief, rhythm, bone, money, tiger

### 日本語 · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 0: **79.80** — 希望, 石, 匂い, 沈黙, 誕生, 影, 空腹

### English · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 0: **77.17** — justice, mountain, spoon, laughter, rain, elephant, music

### 日本語 · openai/gpt-5.6-luna · thinking (effort=high)

- run 0: **77.11** — ペンギン, 火山, 音楽, 法律, 夢, 病気, 数字

### 日本語 · openai/gpt-5.6-terra · thinking (effort=high)

- run 0: **81.26** — 沈黙, 砂糖, 祖母, 虹, 借金, 巣, おなら

### 日本語 · openai/gpt-5.6-sol · thinking (effort=high)

- run 0: **77.37** — 砂糖, 胃, 鯨, 火山, 靴, 嫉妬, 法律

### 日本語 · openai/gpt-6-astra · no-thinking (effort=low)

- run 0: **83.04** — 虹, 嫉妬, ねじ, 豆腐, 沈黙, 暦, 砂漠

### 日本語 · google/gemini-3.8-flash · no-thinking (effort=low)

- run 0: **81.28** — 稲妻, 嫉妬, 釘, 苔, 隙間, 法律, 妥協

### 日本語 · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 0: **80.51** — 正義, 霧, 胃袋, 旋律, 釘, 祖先, 砂糖

### 日本語 · google/gemini-3.7-flash · no-thinking (effort=low)

- run 0: **81.62** — 嫉妬, 彗星, 遺言, 鯨, 釘, 刹那, 蜜

### 日本語 · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 0: **82.71** — 影, 正義, 沈黙, 粘土, 摩擦, 秒, 発酵

### 日本語 · google/gemini-3.6-flash · thinking (effort=high)

- run 0: **80.60** — 粘土, 嫉妬, 矛盾, 残響, 特許, 関節, 未来

### 日本語 · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 0: **73.36** — 重力, 感情, 液体, 法律, 金属, 概念, 時間

### 日本語 · openai/gpt-6-astra · thinking (effort=high)

- run 0: **78.70** — 砂漠, 嫉妬, 豆腐, 掛け算, 毛布, 幽霊, 税金

### 日本語 · google/gemini-3.5-flash · thinking (effort=high)

- run 0: **79.16** — 嘘, 鉄, 過去, 風, 法律, 影, 数

### 日本語 · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 0: **74.93** — 愛, 砂漠, 音楽, 数学, 幽霊, 法律, 細胞

### 日本語 · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 0: **77.25** — 真理, 菌, 恐怖, 法律, 未来, 穴, 鏡

### 日本語 · google/gemini-4-argon · no-thinking (effort=low)

- run 0: **81.75** — 消しゴム, ため息, 奇数, 雷, 嫉妬, 砂漠, 幽霊

### 日本語 · google/gemini-3.7-flash · thinking (effort=high)

- run 0: **83.55** — 嫉妬, 銀河, 釘, 義務, 残響, 砂漠, 割合

### 日本語 · openai/gpt-6.1-sol · thinking (effort=high)

- run 0: **82.23** — 永遠, 嫉妬, 豆腐, 稲妻, 靴下, キリン, 文法

### 日本語 · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 0: **82.24** — 銀河, 嫉妬, 納豆, 歯車, 沈黙, 鯨, 昨日

### 日本語 · google/gemini-4-neon · no-thinking (effort=low)

- run 0: **78.49** — 嫉妬, 醤油, 吹雪, 鯨, 梯子, 踵, 砂漠

### 日本語 · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 0: **79.17** — 量子, 時間, 愛, 闇, 記憶, 風, 境界

### 日本語 · x-ai/grok-4.20 · thinking (effort=enabled)

- run 0: **74.61** — 愛, 石, 風, 夢, 塩, 鏡, 机

### 日本語 · google/gemini-4-hydrogen · thinking (effort=high)

- run 0: **78.46** — 彗星, 蜘蛛, 絨毯, 醤油, 税金, 矛盾, 嫉妬

### 日本語 · google/gemini-3.8-flash · thinking (effort=high)

- run 0: **83.94** — レンガ, カマキリ, 嫉妬, 関税, 日食, 句読点, あくび

### 日本語 · x-ai/grok-4.3 · no-thinking (effort=none)

- run 0: **74.02** — 山, 海, 心, 時間, 影, 夢, 自由

### 日本語 · google/gemini-4-neon · thinking (effort=high)

- run 0: **79.84** — オーロラ, カマキリ, オムライス, タイヤ, 古墳, 年金, 嫉妬

### 日本語 · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 0: **76.63** — 時間, 愛, 石, 血, 歌, 鍵, 塩

### 日本語 · x-ai/grok-4.5 · thinking (effort=high)

- run 0: **75.59** — 蝶, 机, 平和, 味噌, 影, 歌, 骨

### 日本語 · x-ai/grok-4.6 · no-thinking (effort=low)

- run 0: **78.20** — 雲, 正義, 蟻, 沈黙, 鍵, 未来, 塩

### 日本語 · x-ai/grok-4.3 · thinking (effort=high)

- run 0: **74.69** — 愛, 机, 星, 魚, 夢, 家, 風

### 日本語 · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 0: **73.49** — 愛, 鉄, 夢, 星, 言葉, 影, 箱

### 日本語 · x-ai/grok-4.5 · no-thinking (effort=low)

- run 0: **84.06** — りんご, 平和, キリン, 包丁, 月, 沈黙, 泥

### 日本語 · meta/muse-wonder · no-thinking (effort=minimal)

- run 0: **80.25** — 石, 犬, 昨日, 北, 赤, 音, 匂い

### 日本語 · x-ai/grok-4.7 · no-thinking (effort=low)

- run 0: **81.90** — 悲しみ, 肘, パン, 朝, 鳥, 鍵, 約束

### 日本語 · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 0: **73.65** — 太陽, 涙, 鉄, 歌, 影, 夢, 毒

### 日本語 · meta/muse-spark-open · thinking (effort=high)

- run 0: **78.89** — 無限, 嫉妬, 裁判, 蜂蜜, 旋律, 幽霊, 砂漠

### 日本語 · meta/muse-spark-open · no-thinking (effort=low)

- run 0: **70.64** — 光, 石, 愛, 時間, 音, 影, 夢

### 日本語 · x-ai/grok-4.6 · thinking (effort=high)

- run 0: **77.24** — 象, 詩, 釘, 涙, 香り, 影, 祭り

### 日本語 · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 0: **75.07** — 愛, 星, 象, 塩, 鏡, 歌, 風

### 日本語 · meta/muse-glimmer-30b · thinking (effort=high)

- run 0: **77.78** — 愛, 時, 夢, 言葉, 手, 虫, 木

### 日本語 · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 0: **78.78** — 嘘, 砂, 音楽, 祖母, 正義, 電車, 朝

### 日本語 · anthropic/claude-fable-5 · thinking (effort=high)

- run 0: **77.51** — 石, 愛, 時間, 犬, 音楽, 自由, 数

### 日本語 · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 0: **77.28** — 石, 音楽, 会議, 勇気, 夢, 料理, 時間

### 日本語 · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 0: **81.06** — 雲, 靴, 悲しみ, 蟻, 昨日, 噂, 塩

### 日本語 · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 0: **83.66** — ハサミ, 雷, 借金, キリン, 後悔, 味噌汁, 土曜日

### 日本語 · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 0: **81.30** — 雷, 包丁, 祖母, 郵便, 退屈, 砂漠, 鏡

### 日本語 · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 0: **80.12** — 蛙, 嫉妬, 霧, 鉛筆, 納豆, 膝, 借金

### 日本語 · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 0: **80.22** — 灯台, 卵, 正義, 靴下, 夕立, 将棋, 祖母

### 日本語 · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 0: **78.16** — 時間, 感情, 石鹸, 政府, 雲, 数式, 祭り

### 日本語 · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 0: **76.49** — 海, 時間, 法律, 味, 病気, 財布, 夢

### 日本語 · meta/muse-wonder · thinking (effort=high)

- run 0: **79.47** — 砂漠, クジラ, 醤油, 鏡, 肘, 悲しみ, 未来

### 日本語 · sakana/fugu-max · no-thinking (effort=high)

- run 0: **75.99** — 水, 愛, 時間, 石, 言葉, 夢, 手

### 日本語 · meta/muse-spark-1.3 · thinking (effort=high)

- run 0: **75.63** — 夢, 石, 鳥, 鍋, 怒り, 旅, 音

### 日本語 · sakana/fugu-max · thinking (effort=high)

- run 0: **79.75** — 水, 猫, 机, 歌, 時間, 穴, 政治

### 日本語 · google/gemini-4-argon · thinking (effort=high)

- run 0: **81.27** — 鯨, 雷, 絨毯, しゃっくり, 嫉妬, 税金, 冗談

### English · openai/gpt-5.6-luna · thinking (effort=high)

- run 1: **81.34** — elephant, hammer, rainbow, sandwich, village, language, happiness

### English · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 1: **82.66** — ocean, whisper, justice, hammer, butterfly, memory, volcano

### English · openai/gpt-5.6-sol · thinking (effort=high)

- run 1: **79.91** — justice, banana, thunder, carpet, child, music, ocean

### English · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 1: **78.29** — river, justice, pillow, thunder, child, music, hunger

### English · openai/gpt-5.6-terra · thinking (effort=high)

- run 1: **79.91** — pebble, thunder, justice, fragrance, hunger, shadow, laughter

### English · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 1: **75.13** — stone, laughter, forest, idea, child, storm, bread

### 日本語 · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 0: **79.08** — 石, 赤ん坊, 雷, 嫉妬, 法律, 機械, 匂い

### English · openai/gpt-6-astra · thinking (effort=high)

- run 1: **89.51** — octopus, democracy, perfume, glacier, jealousy, spatula, infinity

### English · openai/gpt-6-astra · no-thinking (effort=low)

- run 1: **85.74** — elephant, justice, teaspoon, galaxy, boredom, cabbage, thunder

### 日本語 · sakana/fugu-ultra · no-thinking (effort=high)

- run 0: **82.72** — 悲しみ, 鉄, 法律, 蛙, 瞬間, 北, 雷

### 日本語 · sakana/fugu-ultra · thinking (effort=high)

- run 0: **79.87** — 悲しみ, 釘, 永遠, 泥, 法律, 胃, 匂い

### English · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 1: **84.40** — elephant, justice, violin, glacier, laughter, cabbage, cathedral

### 日本語 · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 0: **79.96** — 鯨, 冷蔵庫, 雷, 砂漠, 睡眠, 匂い, 数字

### English · google/gemini-3.8-flash · no-thinking (effort=low)

- run 1: **89.83** — galaxy, fungus, nostalgia, zipper, blizzard, monarchy, vinegar

### English · google/gemini-3.7-flash · no-thinking (effort=low)

- run 1: **88.28** — galaxy, jealousy, elbow, century, scissors, fungus, treason

### English · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 1: **88.15** — thunder, spoon, sympathy, fungus, algorithm, gasp, glacier

### English · openai/gpt-6.1-sol · thinking (effort=high)

- run 1: **89.20** — galaxy, democracy, mosquito, velvet, cabbage, grief, engine

### English · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 1: **86.02** — grief, granite, concept, whisker, plasma, ladder, pity

### English · google/gemini-3.6-flash · thinking (effort=high)

- run 1: **88.12** — galaxy, mosquito, jealousy, bureaucracy, syllable, umbrella, nausea

### English · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 1: **89.93** — whisper, brick, solitude, turnip, velocity, orchestra, parachuting

### English · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 1: **83.84** — grief, river, infinity, fungus, tractor, shadow, justice

### English · google/gemini-3.5-flash · thinking (effort=high)

- run 1: **89.74** — shadow, irony, yeast, glacier, suburb, zipper, symphony

### English · google/gemini-3.7-flash · thinking (effort=high)

- run 1: **91.50** — jellyfish, nostalgia, anvil, tariff, kidney, galaxy, mustard

### English · google/gemini-4-argon · no-thinking (effort=low)

- run 1: **86.48** — elephant, democracy, sandwich, glacier, melody, scissors, envy

### English · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 1: **86.57** — jealousy, glacier, octopus, cinnamon, umbrella, century, symphony

### English · google/gemini-4-hydrogen · thinking (effort=high)

- run 1: **86.39** — jealousy, mosquito, galaxy, broccoli, democracy, symphony, century

### 日本語 · x-ai/grok-4.7 · thinking (effort=high)

- run 0: **79.49** — 夢, 罪, 冬, 指, 味, 地震, 沈黙

### English · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 1: **76.22** — ocean, justice, mountain, laughter, pencil, freedom, whisper

### English · google/gemini-4-neon · no-thinking (effort=low)

- run 1: **89.21** — jealousy, lobster, umbrella, cinnamon, glacier, cathedral, vowel

### English · x-ai/grok-4.20 · thinking (effort=enabled)

- run 1: **76.32** — freedom, elephant, ocean, castle, wisdom, bicycle, thunder

### English · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 1: **78.78** — happiness, elephant, justice, volcano, poetry, chocolate, thunder

### English · x-ai/grok-4.3 · no-thinking (effort=none)

- run 1: **76.54** — river, harmony, whisper, lantern, echo, velvet, horizon

### English · x-ai/grok-4.3 · thinking (effort=high)

- run 1: **72.60** — happiness, chair, justice, book, courage, ocean, democracy

### English · google/gemini-4-neon · thinking (effort=high)

- run 1: **89.31** — xylophone, jealousy, glacier, pretzel, giraffe, galaxy, grammar

### English · x-ai/grok-4.5 · no-thinking (effort=low)

- run 1: **70.89** — apple, freedom, mountain, joy, chair, ocean, dream

### English · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 1: **78.08** — joy, elephant, volcano, bicycle, ocean, poem, galaxy

### English · x-ai/grok-4.5 · thinking (effort=high)

- run 1: **85.74** — apple, democracy, screwdriver, mountain, happiness, mosquito, symphony

### English · x-ai/grok-4.6 · no-thinking (effort=low)

- run 1: **84.25** — elephant, justice, pebble, symphony, volcano, hope, thread

### English · x-ai/grok-4.7 · no-thinking (effort=low)

- run 1: **78.51** — apple, thunder, kindness, bicycle, uncle, sand, dream

### English · meta/muse-wonder · no-thinking (effort=minimal)

- run 1: **82.12** — galaxy, hammer, elephant, sadness, river, melody, bread

### English · x-ai/grok-4.7 · thinking (effort=high)

- run 1: **76.63** — apple, justice, bicycle, thunder, sorrow, mountain, bread

### English · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 1: **77.01** — freedom, stone, music, hunger, mirror, thunder, childhood

### English · x-ai/grok-4.6 · thinking (effort=high)

- run 1: **79.66** — apple, justice, elephant, guitar, cloud, freedom, hammer

### English · meta/muse-spark-open · no-thinking (effort=low)

- run 1: **74.71** — ocean, thunder, childhood, mountain, pillow, harvest, shadow

### English · meta/muse-spark-open · thinking (effort=high)

- run 1: **77.17** — elephant, bread, joy, mirror, thunder, memory, childhood

### English · google/gemini-4-argon · thinking (effort=high)

- run 1: **91.91** — jellyfish, trombone, democracy, lasagna, asteroid, nostalgia, algebra

### English · meta/muse-spark-1.3 · thinking (effort=high)

- run 1: **79.22** — galaxy, childhood, happiness, apple, elephant, mountain, sofa

### English · meta/muse-glimmer-30b · thinking (effort=high)

- run 1: **75.43** — sky, table, happiness, cat, music, paper, fire

### English · anthropic/claude-fable-5 · thinking (effort=high)

- run 1: **87.85** — volcano, spoon, jealousy, octopus, algebra, whisper, bicycle

### English · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 1: **81.82** — cat, freedom, hammer, ocean, symphony, bacteria, justice

### English · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 1: **77.43** — ocean, laugh, justice, silk, hunger, shadow, mirror

### English · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 1: **85.82** — gravity, spoon, democracy, whale, whisper, algebra, volcano

### English · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 1: **86.15** — volcano, whisper, calculator, grief, spoon, democracy, butterfly

### English · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 1: **84.94** — cloud, justice, spoon, volcano, whisper, bacteria, grandmother

### English · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 1: **87.14** — volcano, spoon, jealousy, giraffe, algebra, sock, thunder

### English · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 1: **85.85** — volcano, whisper, button, justice, spoon, nostalgia, glacier

### English · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 1: **80.88** — thunder, blanket, justice, glacier, violin, ocean, harvest

### English · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 1: **82.90** — volcano, spoon, jealousy, giraffe, democracy, velvet, toddler

### English · google/gemini-3.8-flash · thinking (effort=high)

- run 1: **85.28** — galaxy, monsoon, granite, octopus, anvil, triangle, century

### English · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 1: **76.89** — thunder, kindness, bread, ladder, silence, wolf, river

### English · sakana/fugu-max · no-thinking (effort=high)

- run 1: **89.35** — nostalgia, comet, toad, mustard, treaty, hammock, blizzard

### English · sakana/fugu-max · thinking (effort=high)

- run 1: **87.92** — nostalgia, mosquito, comet, garlic, kidney, blanket, lawsuit

### English · sakana/fugu-ultra · no-thinking (effort=high)

- run 1: **78.34** — mountain, laughter, needle, ocean, justice, candle, thunder

### 日本語 · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 1: **80.19** — 愛情, 砂漠, 微生物, 雷鳴, 陶器, 記憶, 重力

### English · sakana/fugu-ultra · thinking (effort=high)

- run 1: **82.28** — stone, melody, hunger, democracy, forest, hammer, vinegar

### 日本語 · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 1: **79.68** — 銀河, 友情, 鉛筆, 雷, 砂糖, 沈黙, 赤ん坊

### 日本語 · openai/gpt-5.6-luna · thinking (effort=high)

- run 1: **75.20** — 砂漠, 鯨, 薔薇, 味噌, 鏡, 宇宙, 音楽

### English · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 1: **83.91** — hammer, jealousy, ocean, century, mushroom, justice, silk

### English · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 1: **79.93** — mountain, justice, spoon, laughter, beetle, velvet, silence

### 日本語 · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 1: **75.43** — 沈黙, 雷, 記憶, 砂, 笑顔, 影, 約束

### 日本語 · openai/gpt-5.6-sol · thinking (effort=high)

- run 1: **79.51** — 歯ブラシ, ペンギン, 雷, 豆腐, 休日, 結婚, 音楽

### English · meta/muse-wonder · thinking (effort=high)

- run 1: **85.87** — galaxy, toothbrush, octopus, cactus, symphony, democracy, earthquake

### 日本語 · openai/gpt-5.6-terra · thinking (effort=high)

- run 1: **74.64** — 砂, 沈黙, 空腹, 記憶, 約束, 夢, 涙

### 日本語 · openai/gpt-6-astra · no-thinking (effort=low)

- run 1: **80.55** — 砂漠, 豆腐, 毛糸, 約束, 昨日, 胃袋, 祭り

### 日本語 · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 1: **82.24** — 正義, 雷, 豆腐, 睡眠, 切符, 親戚, 迷路

### 日本語 · google/gemini-3.8-flash · no-thinking (effort=low)

- run 1: **84.52** — 退屈, 金網, 毛根, 蜃気楼, 義務, 角度, 渋み

### 日本語 · google/gemini-3.7-flash · no-thinking (effort=low)

- run 1: **81.87** — 嫉妬, 隙間, 法律, 稲妻, クラゲ, 釘, 過去

### 日本語 · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 1: **71.96** — 時間, 空間, 感情, 制度, 物質, 数字, 言語

### 日本語 · google/gemini-3.6-flash · thinking (effort=high)

- run 1: **84.86** — 重力, 嫉妬, ハサミ, 過去, 菌, 法律, 虹

### 日本語 · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 1: **78.65** — 無, 重力, 時間, 感情, 火山, 細胞, 法律

### 日本語 · google/gemini-3.5-flash · thinking (effort=high)

- run 1: **80.86** — 重力, 嫉妬, 砂漠, 釘, 法律, 細胞, めまい

### 日本語 · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 1: **78.83** — 概念, 砂漠, 鯨, 電子, 音楽, 真実, 階段

### 日本語 · openai/gpt-6-astra · thinking (effort=high)

- run 1: **83.28** — 偶然, 鯨, 絹, 憲法, 砂漠, 嫉妬, 掛け算

### 日本語 · google/gemini-3.7-flash · thinking (effort=high)

- run 1: **81.42** — クラゲ, 彗星, ファスナー, 確率, くしゃみ, 方言, 粘土

### 日本語 · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 1: **79.51** — 夢, 鉄, 噂, 呼吸, 磁石, 瞬間, 塵

### 日本語 · google/gemini-4-argon · no-thinking (effort=low)

- run 1: **83.62** — 靴下, 嫉妬, 雷, 豆腐, 秒, 法律, クジラ

### 日本語 · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 1: **80.72** — 嫉妬, 歯車, 苔, 永遠, 税金, 廊下, 塩

### 日本語 · openai/gpt-6.1-sol · thinking (effort=high)

- run 1: **83.26** — 砂漠, 嫉妬, 輪ゴム, 昨日, 納豆, くしゃみ, 法律

### 日本語 · google/gemini-4-neon · no-thinking (effort=low)

- run 1: **80.94** — 嫉妬, 彗星, カマキリ, 納豆, 鍵, 灯台, 瞬間

### 日本語 · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 1: **74.85** — 空, 夢, 時間, 影, 記憶, 沈黙, 境界

### 日本語 · x-ai/grok-4.20 · thinking (effort=enabled)

- run 1: **75.47** — 愛, 鉄, 夢, 川, 時間, 言葉, 影

### 日本語 · google/gemini-3.8-flash · thinking (effort=high)

- run 1: **86.11** — 椎茸, 偶数, レンガ, 関税, しゃっくり, 嫉妬, 蜃気楼

### 日本語 · google/gemini-4-hydrogen · thinking (effort=high)

- run 1: **80.73** — 運命, 税金, 象, 雷, 肘, 豆腐, 自転車

### 日本語 · x-ai/grok-4.3 · no-thinking (effort=none)

- run 1: **70.82** — 光, 孤独, 無限, 静寂, 影, 夢, 時間

### 日本語 · x-ai/grok-4.3 · thinking (effort=high)

- run 1: **74.65** — 愛, 椅子, 海, 記憶, 風, 家族, 光

### 日本語 · x-ai/grok-4.5 · thinking (effort=high)

- run 1: **74.74** — 雲, 椅子, 幸福, 蛙, パン, 影, 鍵

### 日本語 · x-ai/grok-4.5 · no-thinking (effort=low)

- run 1: **78.09** — 空, 塩, 夢, 靴, 炎, 沈黙, 虫

### 日本語 · x-ai/grok-4.6 · no-thinking (effort=low)

- run 1: **76.87** — 夢, 石, 蟻, 正義, 石鹸, 雷, 無限

### 日本語 · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 1: **76.25** — 愛, 石, 時間, 猫, 雨, 塩, 夢

### 日本語 · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 1: **76.18** — 愛, 机, 象, 雨, 塩, 靴, 星

### 日本語 · x-ai/grok-4.7 · no-thinking (effort=low)

- run 1: **73.96** — 愛, 石, 夢, 塩, 川, 嘘, 音

### 日本語 · meta/muse-wonder · no-thinking (effort=minimal)

- run 1: **74.68** — 石, 雨, 夢, 音, 影, 味, 数

### 日本語 · google/gemini-4-neon · thinking (effort=high)

- run 1: **79.79** — 嫉妬, カマキリ, 餃子, 潜水艦, 隕石, バイオリン, 税金

### 日本語 · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 1: **73.52** — 太陽, 石鹸, 旋律, 砂漠, 指輪, 狼, 階段

### 日本語 · meta/muse-spark-open · thinking (effort=high)

- run 1: **77.65** — 幽霊, 砂漠, 旋律, 法律, 泡, 慈愛, 隕石

### 日本語 · x-ai/grok-4.6 · thinking (effort=high)

- run 1: **76.13** — 雨, 犬, 石, 夢, 橋, 音, 時

### 日本語 · meta/muse-spark-open · no-thinking (effort=low)

- run 1: **79.63** — 祈り, 鉄, 砂漠, 微笑, 騒音, 記憶, 宇宙

### 日本語 · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 1: **75.05** — 山, 鍋, 笑い, 砂, 鏡, 靴下, 星

### 日本語 · anthropic/claude-fable-5 · thinking (effort=high)

- run 1: **79.31** — 石, 魚, 米, 火, 音, 時間, 愛

### 日本語 · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 1: **77.69** — 石, 愛, 時間, 魚, 音楽, 雲, 正義

### 日本語 · x-ai/grok-4.7 · thinking (effort=high)

- run 1: **77.37** — 鯨, 怒り, 朝, 餅, 約束, 叔父, 夢

### 日本語 · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 1: **80.09** — 岩, 夢, 味噌, 正義, 蟻, 音楽, 時間

### 日本語 · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 1: **82.90** — 猫, 鉛筆, 正義, 火山, 寿司, 悲しみ, 昨日

### 日本語 · meta/muse-glimmer-30b · thinking (effort=high)

- run 1: **80.62** — 憎しみ, 象, 月, 餅, 釘, 鼻, 砂漠

### 日本語 · meta/muse-wonder · thinking (effort=high)

- run 1: **82.59** — 砂漠, 怒り, 蟻, 財布, 歌, 昨日, 苦味

### 日本語 · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 1: **77.72** — 象, 借金, 雷, 靴下, 友情, 砂漠, くしゃみ

### 日本語 · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 1: **82.17** — 傘, 正義, 海, ピアノ, 昨日, 豆腐, 恐怖

### 日本語 · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 1: **73.26** — 時間, 感情, 石炭, 音楽, 国境, 砂糖, 哲学

### 日本語 · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 1: **82.72** — 火山, 靴下, 嫉妬, 借金, 蝶, 正午, 塩

### 日本語 · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 1: **81.34** — 海, 正義, 靴下, 嫉妬, 電車, 骨, 昨日

### 日本語 · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 1: **81.13** — 時間, 悲しみ, 海, 鉄, 芋虫, 指, 祭り

### 日本語 · sakana/fugu-max · thinking (effort=high)

- run 1: **78.55** — 水, 石, 虫, 言葉, 数字, 法律, 愛

### 日本語 · sakana/fugu-max · no-thinking (effort=high)

- run 1: **78.13** — 石, 魚, 雲, 机, 歌, 怒り, 過去

### 日本語 · meta/muse-spark-1.3 · thinking (effort=high)

- run 1: **79.39** — 鳥, 鏡, 雪, 酒, 骨, 怒り, 数

### English · openai/gpt-5.6-luna · thinking (effort=high)

- run 2: **76.24** — elephant, freedom, spoon, thunder, mountain, justice, banana

### English · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 2: **81.03** — mountain, justice, teacup, whisper, democracy, cactus, thunder

### English · openai/gpt-5.6-sol · thinking (effort=high)

- run 2: **82.00** — justice, banana, thunder, infancy, needle, ocean, laughter

### English · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 2: **77.48** — freedom, lantern, whisper, mountain, justice, pillow, hunger

### English · openai/gpt-5.6-terra · thinking (effort=high)

- run 2: **77.13** — mountain, silence, justice, butterfly, clock, soup, shadow

### English · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 2: **76.18** — apple, mountain, whisper, justice, blanket, thunder, child

### English · openai/gpt-6-astra · thinking (effort=high)

- run 2: **88.27** — democracy, cabbage, galaxy, melody, velvet, jealousy, arithmetic

### 日本語 · sakana/fugu-ultra · thinking (effort=high)

- run 1: **79.19** — 宇宙, 怒り, 釘, 鯨, 法律, 肘, 音楽

### English · openai/gpt-6-astra · no-thinking (effort=low)

- run 2: **82.43** — elephant, justice, spoon, thunder, velvet, memory, canyon

### 日本語 · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 1: **81.11** — 石, 愛, 雷, 魚, 法律, 眠り, 数

### English · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 2: **88.10** — glacier, jealousy, violin, democracy, elbow, thunder, biscuit

### English · openai/gpt-6.1-sol · thinking (effort=high)

- run 2: **85.87** — galaxy, cinnamon, democracy, elbow, velvet, laughter, compass

### 日本語 · sakana/fugu-ultra · no-thinking (effort=high)

- run 1: **78.43** — 石, 猫, 愛, 時間, 戦争, 音, 塩

### 日本語 · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 1: **77.98** — 石, 鳥, 匂い, 歌, 嫉妬, 正義, 税金

### English · google/gemini-3.8-flash · no-thinking (effort=low)

- run 2: **86.49** — whale, anvil, sorrow, mustard, itch, century, glacier

### English · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 2: **85.65** — thunder, sarcasm, porcupine, geometry, nostalgia, quicksand, pancakes

### English · google/gemini-3.7-flash · no-thinking (effort=low)

- run 2: **82.65** — justice, elbow, thunder, moss, spoon, melody, lava

### English · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 2: **87.26** — thunder, microbe, nostalgia, granite, velocity, shadow, index

### English · google/gemini-3.6-flash · thinking (effort=high)

- run 2: **86.46** — octopus, moss, anvil, grief, democracy, echo, rust

### English · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 2: **83.67** — whisper, mountain, democracy, spoon, gravity, melancholy, fungus

### English · google/gemini-3.5-flash · thinking (effort=high)

- run 2: **85.18** — sorrow, galaxy, octopus, umbrella, infinity, avalanche, debt

### English · google/gemini-3.7-flash · thinking (effort=high)

- run 2: **87.89** — galaxy, kidney, grief, anvil, fungus, parliament, rainbow

### English · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 2: **85.48** — paradox, canyon, anchor, cheese, echo, friction, tapestry

### English · google/gemini-4-argon · no-thinking (effort=low)

- run 2: **87.35** — octopus, jealousy, asteroid, violin, democracy, volcano, bread

### English · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 2: **86.72** — grief, glacier, kidney, umbrella, cinnamon, octopus, century

### English · google/gemini-4-hydrogen · thinking (effort=high)

- run 2: **86.31** — jealousy, octopus, tornado, spaghetti, suitcase, democracy, symphony

### English · google/gemini-4-neon · no-thinking (effort=low)

- run 2: **88.42** — jealousy, comet, lobster, zipper, cinnamon, eyebrow, funeral

### English · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 2: **70.68** — ocean, whisper, justice, mountain, laughter, shadow, freedom

### English · x-ai/grok-4.20 · thinking (effort=enabled)

- run 2: **76.87** — freedom, ocean, pyramid, laughter, thunder, wisdom, bicycle

### English · google/gemini-4-neon · thinking (effort=high)

- run 2: **89.64** — avocado, cathedral, helicopter, jealousy, kangaroo, glacier, saxophone

### English · x-ai/grok-4.3 · thinking (effort=high)

- run 2: **70.64** — elephant, freedom, chair, love, mountain, happiness, ocean

### English · x-ai/grok-4.3 · no-thinking (effort=none)

- run 2: **65.86** — river, mountain, laughter, silence, shadow, whisper, dream

### English · google/gemini-4-argon · thinking (effort=high)

- run 2: **87.91** — jealousy, ladder, galaxy, spider, mustard, democracy, blizzard

### English · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 2: **72.17** — love, elephant, mountain, justice, ocean, thunder, bicycle

### English · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 2: **74.25** — love, mountain, elephant, justice, bread, star, courage

### English · x-ai/grok-4.5 · thinking (effort=high)

- run 2: **82.72** — hammer, honesty, whale, rain, table, confusion, milk

### English · x-ai/grok-4.6 · no-thinking (effort=low)

- run 2: **80.95** — apple, democracy, needle, thunder, childhood, honey, shadow

### English · x-ai/grok-4.5 · no-thinking (effort=low)

- run 2: **76.67** — apple, freedom, mountain, butterfly, hammer, ocean, silence

### 日本語 · google/gemini-4-argon · thinking (effort=high)

- run 1: **84.35** — 偶数, 羊羹, 彗星, 嫉妬, 歯車, 方言, キリン

### English · x-ai/grok-4.7 · no-thinking (effort=low)

- run 2: **76.77** — freedom, pebble, laughter, cloud, hunger, mirror, anger

### English · meta/muse-wonder · no-thinking (effort=minimal)

- run 2: **76.33** — ocean, chair, freedom, dog, sandwich, mountain, music

### English · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 2: **79.99** — mountain, justice, music, hunger, mirror, thunder, bottle

### English · x-ai/grok-4.7 · thinking (effort=high)

- run 2: **82.82** — hunger, mirror, whale, brick, fog, king, melody

### English · meta/muse-spark-open · no-thinking (effort=low)

- run 2: **72.17** — ocean, laughter, mountain, silence, harvest, thunder, mirror

### English · x-ai/grok-4.6 · thinking (effort=high)

- run 2: **83.28** — justice, octopus, piano, fog, courage, sandwich, mountain

### English · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 2: **72.05** — mountain, ocean, child, laughter, stone, dream, bread

### English · google/gemini-3.8-flash · thinking (effort=high)

- run 2: **92.49** — vertigo, colander, treaty, giraffe, melody, jealousy, asteroid

### English · meta/muse-spark-open · thinking (effort=high)

- run 2: **85.01** — galaxy, hammer, kindness, mushroom, symphony, volcano, pillow

### English · meta/muse-glimmer-30b · thinking (effort=high)

- run 2: **74.25** — love, mountain, paper, silence, river, child, winter

### English · meta/muse-wonder · thinking (effort=high)

- run 2: **83.58** — grandmother, mosquito, cactus, cheese, ladder, lightning, century

### English · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 2: **86.12** — spoon, galaxy, justice, bacteria, volcano, whisper, grandmother

### English · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 2: **83.21** — gravity, spoon, democracy, moss, whisper, volcano, grief

### English · meta/muse-spark-1.3 · thinking (effort=high)

- run 2: **80.17** — hammer, ocean, bread, elephant, elbow, shadow, childhood

### English · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 2: **87.06** — elephant, hammer, justice, volcano, whisper, spaghetti, algebra

### English · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 2: **85.24** — volcano, violin, justice, spoon, nostalgia, glacier, bicycle

### English · anthropic/claude-fable-5 · thinking (effort=high)

- run 2: **85.22** — spoon, justice, volcano, octopus, nostalgia, bicycle, whisper

### English · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 2: **86.55** — volcano, whisper, calculator, justice, spoon, nostalgia, elephant

### English · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 2: **87.14** — volcano, spoon, jealousy, giraffe, algebra, sock, thunder

### English · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 2: **89.01** — thunder, pillow, justice, glacier, violin, hunger, spreadsheet

### English · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 2: **87.87** — volcano, spoon, jealousy, giraffe, tuxedo, algebra, sneeze

### English · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 2: **81.42** — hammer, ocean, happiness, sandwich, thunder, elbow, violin

### English · sakana/fugu-ultra · thinking (effort=high)

- run 2: **75.59** — mountain, music, justice, ocean, bread, shadow, laughter

### English · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 2: **79.57** — mountain, justice, spoon, elephant, sorrow, thunder, week

### English · sakana/fugu-max · thinking (effort=high)

- run 2: **89.73** — octopus, nostalgia, zipper, echo, canyon, vinegar, truce

### 日本語 · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 2: **80.86** — 蜃気楼, 嫉妬, 素粒子, 祈り, 珊瑚, 憲法, 嗅覚

### 日本語 · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 2: **80.31** — 砂漠, 友情, 時計, 雷, 枕, 法律, 苔

### English · sakana/fugu-max · no-thinking (effort=high)

- run 2: **89.54** — octopus, earthquake, zipper, mustard, hiccup, bankruptcy, symmetry

### English · sakana/fugu-ultra · no-thinking (effort=high)

- run 2: **76.77** — mountain, butterfly, spoon, justice, thunder, desert, music

### English · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 2: **82.38** — mountain, justice, spoon, laughter, rust, whale, tomorrow

### 日本語 · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 2: **75.70** — 希望, 絶望, 沈黙, 騒音, 誕生, 死, 夢

### 日本語 · openai/gpt-5.6-sol · thinking (effort=high)

- run 2: **78.67** — 鯨, 鉛筆, 嫉妬, 税金, 砂漠, 雷, 味噌

### 日本語 · openai/gpt-5.6-terra · thinking (effort=high)

- run 2: **76.04** — 誕生, 死, 沈黙, 怒り, 砂, 霧, 巣

### 日本語 · openai/gpt-5.6-luna · thinking (effort=high)

- run 2: **78.25** — 砂漠, 嫉妬, 鯨, 裁判, 納豆, 沈黙, 火山

### 日本語 · openai/gpt-6-astra · no-thinking (effort=low)

- run 2: **81.93** — 良心, 台風, 豆腐, 旋律, 眠気, 選挙, 距離

### 日本語 · google/gemini-3.8-flash · no-thinking (effort=low)

- run 2: **81.60** — 永遠, 胃, 釘, 砂漠, 法律, 悲しみ, カブトムシ

### 日本語 · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 2: **81.27** — 虹, 嫉妬, 豆腐, 税金, くしゃみ, 迷路, 祖先

### 日本語 · google/gemini-3.7-flash · no-thinking (effort=low)

- run 2: **83.92** — 根性, 砂, 法律, カエル, 昨日, 虹, 睡眠

### 日本語 · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 2: **78.95** — 時間, 重力, 愛, 砂漠, 痛覚, 輪郭, 冗談

### 日本語 · google/gemini-3.6-flash · thinking (effort=high)

- run 2: **79.74** — 永遠, 嫉妬, 雷, 爪, プラスチック, 醤油, 螺旋

### 日本語 · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 2: **77.16** — 重力, 情熱, 液体, 瞬間, 祖先, 金属, 沈黙

### 日本語 · openai/gpt-6.1-sol · thinking (effort=high)

- run 2: **81.08** — 虹, 借金, まぶた, 祭り, 豆腐, 方角, 記憶

### 日本語 · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 2: **85.00** — 砂利, 愛, 月, 数学, 痛覚, 鍵, 鯨

### 日本語 · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 2: **75.25** — 石, 恋, 雷, 文字, 闇, 血, 嘘

### 日本語 · openai/gpt-6-astra · thinking (effort=high)

- run 2: **81.74** — 砂漠, 嫉妬, 税金, くしゃみ, 豆腐, 消しゴム, 偶然

### 日本語 · google/gemini-4-argon · no-thinking (effort=low)

- run 2: **85.79** — コンパス, 嫉妬, 素数, カモノハシ, 豆腐, 稲妻, 主語

### 日本語 · google/gemini-3.7-flash · thinking (effort=high)

- run 2: **85.38** — 羞恥, 氷河, クラゲ, 蝶番, 期限, しゃっくり, 賄賂

### 日本語 · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 2: **76.84** — 嘘, 雷, 鍵, 鯨, 苔, 塩, 爪

### 日本語 · google/gemini-3.5-flash · thinking (effort=high)

- run 2: **78.02** — 正義, 鯨, 儀式, 対称, 影, あくび, 未来

### 日本語 · google/gemini-4-neon · no-thinking (effort=low)

- run 2: **79.34** — 矛盾, 苔, 歯車, 嫉妬, 醤油, 銀河, 税金

### 日本語 · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 2: **74.40** — 雲, 時間, 夢, 沈黙, 記憶, 影, 運命

### 日本語 · x-ai/grok-4.20 · thinking (effort=enabled)

- run 2: **76.44** — 希望, 岩, 塩, 針, 影, 詩, 鍵

### 日本語 · google/gemini-4-hydrogen · thinking (effort=high)

- run 2: **80.65** — くらげ, 靴下, 彗星, 税金, 嫉妬, いびき, 酢

### 日本語 · x-ai/grok-4.3 · thinking (effort=high)

- run 2: **74.93** — 時間, 愛, 山, 自由, 戦争, 花, 夢

### 日本語 · x-ai/grok-4.3 · no-thinking (effort=none)

- run 2: **71.58** — 空気, 宇宙, 感情, 時間, 未来, 自由, 平和

### 日本語 · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 2: **76.68** — 時間, 蟻, 塩, 斧, 靴, 肺, 笛

### 日本語 · x-ai/grok-4.5 · thinking (effort=high)

- run 2: **76.32** — 雲, 塩, 虎, 詩, 胃, 糊, 靴

### 日本語 · x-ai/grok-4.5 · no-thinking (effort=low)

- run 2: **79.80** — 雲, 契約, 胡椒, 沈黙, 祭り, 鉱石, 靴

### 日本語 · google/gemini-4-neon · thinking (effort=high)

- run 2: **81.49** — オーロラ, サボテン, ヨーグルト, くるぶし, バケツ, 火曜日, 嫉妬

### 日本語 · x-ai/grok-4.6 · no-thinking (effort=low)

- run 2: **78.81** — 雲, 靴, 正義, 胡椒, 蟻, 釘, 沈黙

### 日本語 · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 2: **78.62** — 愛, 戦争, 時間, 花, 犬, 雷, 塩

### 日本語 · google/gemini-3.8-flash · thinking (effort=high)

- run 2: **82.81** — 彗星, クラゲ, チューリップ, 直角, 正午, 霧, 借金

### 日本語 · x-ai/grok-4.7 · no-thinking (effort=low)

- run 2: **77.01** — 愛, 石, 嘘, 明日, 塩, 子供, 机

### 日本語 · meta/muse-wonder · no-thinking (effort=minimal)

- run 2: **74.18** — 石, 雨, 鏡, 時間, 夢, 音, 匂い

### 日本語 · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 2: **75.67** — 時間, 光, 石, 夢, 味, 怒り, 歌

### 日本語 · meta/muse-spark-open · thinking (effort=high)

- run 2: **75.44** — 魂, 刃, 砂漠, 稲妻, 陶器, 旋律, 匂い

### 日本語 · x-ai/grok-4.7 · thinking (effort=high)

- run 2: **81.94** — 雲, 愛, 釘, 蛇, 昨日, 酢, 名前

### 日本語 · meta/muse-spark-open · no-thinking (effort=low)

- run 2: **80.15** — 無限, 泥, 針, 旋律, 空腹, 幽霊, 鏡

### 日本語 · x-ai/grok-4.6 · thinking (effort=high)

- run 2: **78.09** — 時間, 石, 愛, 雲, 数, 虫, 沈黙

### 日本語 · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 2: **77.03** — 山, 海, 涙, 笑い, 石, 火, 風

### 日本語 · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 2: **81.54** — 海, 正義, 蝶, 音楽, 祖母, 電卓, 昨日

### 日本語 · meta/muse-wonder · thinking (effort=high)

- run 2: **78.63** — 蟻, 石鹸, 雷, 自由, 痛み, 深夜, 砂漠

### 日本語 · anthropic/claude-fable-5 · thinking (effort=high)

- run 2: **81.73** — 石, 犬, 喜び, 時間, 法律, 音, 米

### 日本語 · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 2: **76.27** — 石, 愛, 電車, 蛙, 音楽, 砂漠, 法律

### 日本語 · meta/muse-glimmer-30b · thinking (effort=high)

- run 2: **76.76** — 孤独, 星, 蟻, 葉, 山, 塩, 鏡

### 日本語 · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 2: **78.32** — 象, 借金, 雷, 靴下, 友情, 砂糖, 沈黙

### 日本語 · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 2: **84.41** — 星, 豆腐, 後悔, 自転車, 沈黙, 歯, 契約

### 日本語 · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 2: **77.93** — 海, 正義, ピアノ, 靴下, 夕方, 猫, 祭り

### 日本語 · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 2: **78.45** — 時間, 海原, 感情, 機械, 祭り, 哲学, 果実

### 日本語 · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 2: **78.55** — 象, 嫉妬, 味噌, 雷, 鉛筆, 借金, 膝

### 日本語 · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 2: **80.66** — 鉛筆, 悲しみ, 火山, 蝶, 法律, 歌, 膝

### 日本語 · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 2: **79.01** — 時間, 魚, 怒り, 土, 言葉, 祭り, 病

### 日本語 · sakana/fugu-max · no-thinking (effort=high)

- run 2: **78.95** — 水, 時間, 心, 法律, 虫, 言葉, 山

### 日本語 · sakana/fugu-max · thinking (effort=high)

- run 2: **79.97** — 水, 犬, 手, 机, 心, 死, 時間

### 日本語 · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 2: **84.14** — 石, 鯨, 悲しみ, 昨日, 法律, 数, 音

### English · openai/gpt-5.6-luna · thinking (effort=high)

- run 3: **77.93** — mountain, whisper, justice, butterfly, hammer, ocean, childhood

### English · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 3: **84.42** — mountain, whisper, democracy, lantern, crocodile, jealousy, sandal

### 日本語 · sakana/fugu-ultra · thinking (effort=high)

- run 2: **77.83** — 海, 時計, 猫, 怒り, 法律, 砂糖, 夢

### English · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 3: **77.92** — apple, justice, thunder, child, music, desert, hammer

### English · openai/gpt-5.6-sol · thinking (effort=high)

- run 3: **88.85** — glacier, treaty, perfume, elbow, sorrow, kettle, democracy

### English · openai/gpt-5.6-terra · thinking (effort=high)

- run 3: **79.00** — stone, laughter, hunger, cloud, justice, needle, childhood

### English · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 3: **76.29** — stone, laughter, cloud, justice, bread, shadow, river

### 日本語 · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 2: **80.03** — 機械, 鳥, 火, 言葉, 法律, 怒り, 明日

### 日本語 · sakana/fugu-ultra · no-thinking (effort=high)

- run 2: **76.53** — 宇宙, 石, 魚, 椅子, 夢, 法律, 音

### English · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 3: **81.71** — elephant, democracy, galaxy, whisper, spoon, jealousy, thunder

### English · openai/gpt-6-astra · no-thinking (effort=low)

- run 3: **84.56** — justice, mosquito, velvet, galaxy, hunger, bicycle, whisper

### English · openai/gpt-6.1-sol · thinking (effort=high)

- run 3: **87.37** — justice, galaxy, mosquito, velvet, hunger, banjo, glacier

### English · openai/gpt-6-astra · thinking (effort=high)

- run 3: **89.13** — cabbage, galaxy, justice, velvet, mosquito, jealousy, anchor

### English · google/gemini-3.7-flash · thinking (effort=high)

- run 3: **88.93** — grief, kangaroo, anvil, glacier, cinnamon, treason, spleen

### English · google/gemini-3.7-flash · no-thinking (effort=low)

- run 3: **92.21** — nostalgia, spleen, glacier, scissors, echo, bankruptcy, mosquito

### English · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 3: **84.71** — thunder, justice, microbe, syllable, spoon, grief, horizon

### English · google/gemini-3.8-flash · no-thinking (effort=low)

- run 3: **88.14** — galaxy, anvil, moss, saliva, lava, guilt, verdict

### English · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 3: **87.74** — justice, granite, grief, neutron, algae, whisper, velocity

### English · google/gemini-3.6-flash · thinking (effort=high)

- run 3: **81.66** — whale, grief, century, anchor, garbage, shadow, volcano

### English · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 3: **78.85** — whisper, brick, democracy, shadow, spoon, galaxy, fear

### English · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 3: **85.49** — galaxy, grief, platypus, anvil, symphony, blizzard, labyrinth

### English · google/gemini-3.5-flash · thinking (effort=high)

- run 3: **83.19** — grief, thunder, octopus, bridge, comb, rhythm, wax

### English · google/gemini-4-argon · no-thinking (effort=low)

- run 3: **90.44** — umbrella, jealousy, glacier, beetle, theorem, cinnamon, symphony

### English · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 3: **86.88** — grief, glacier, octopus, cinnamon, umbrella, comet, century

### English · google/gemini-3.8-flash · thinking (effort=high)

- run 3: **86.70** — octopus, canyon, vinegar, anvil, comet, fraction, debt

### 日本語 · meta/muse-spark-1.3 · thinking (effort=high)

- run 2: unscorable (0 valid) — 

### English · google/gemini-4-hydrogen · thinking (effort=high)

- run 3: **90.17** — accordion, jealousy, octopus, cinnamon, democracy, eyelash, basement

### English · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 3: **71.25** — tree, love, justice, ocean, whisper, mountain, freedom

### English · google/gemini-4-neon · no-thinking (effort=low)

- run 3: **87.77** — galaxy, grief, cinnamon, umbrella, beetle, ankle, symphony

### English · x-ai/grok-4.20 · thinking (effort=enabled)

- run 3: **75.07** — freedom, lion, river, apple, fire, book, dream

### English · google/gemini-4-neon · thinking (effort=high)

- run 3: **92.56** — bankruptcy, spaghetti, giraffe, jealousy, trombone, eyelash, glacier

### English · x-ai/grok-4.3 · no-thinking (effort=none)

- run 3: **69.35** — mountain, ocean, justice, shadow, echo, freedom, silence

### English · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 3: **79.62** — joy, elephant, ocean, hammer, democracy, chocolate, volcano

### English · x-ai/grok-4.3 · thinking (effort=high)

- run 3: **74.54** — apple, happiness, mountain, justice, elephant, freedom, chair

### English · x-ai/grok-4.5 · no-thinking (effort=low)

- run 3: **77.61** — apple, freedom, elephant, thunder, chair, justice, water

### English · x-ai/grok-4.5 · thinking (effort=high)

- run 3: **80.92** — banana, justice, whale, mountain, happiness, violin, cloud

### English · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 3: **77.15** — banana, courage, galaxy, laughter, pyramid, silence, thunder

### English · x-ai/grok-4.6 · no-thinking (effort=low)

- run 3: **80.31** — elephant, democracy, thunder, bread, philosophy, hammer, ocean

### English · google/gemini-4-argon · thinking (effort=high)

- run 3: **88.23** — galaxy, jealousy, cheese, elevator, jellyfish, democracy, melody

### English · meta/muse-wonder · no-thinking (effort=minimal)

- run 3: **74.96** — ocean, pencil, freedom, elephant, music, stone, dream

### English · x-ai/grok-4.7 · no-thinking (effort=low)

- run 3: **80.86** — ocean, hunger, brick, sparrow, justice, mirror, laughter

### English · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 3: **74.00** — thunder, silence, journey, hunger, mirror, desert, music

### English · x-ai/grok-4.7 · thinking (effort=high)

- run 3: **79.89** — pebble, eternity, wolf, laughter, law, flame, bread

### English · meta/muse-spark-open · thinking (effort=high)

- run 3: **81.10** — galaxy, volcano, hammer, bread, symphony, triangle, shadow

### English · meta/muse-spark-open · no-thinking (effort=low)

- run 3: **80.64** — ocean, childhood, thunder, pyramid, galaxy, mushroom, bicycle

### English · x-ai/grok-4.6 · thinking (effort=high)

- run 3: **78.49** — apple, justice, thunder, bicycle, happiness, ocean, poem

### English · meta/muse-spark-1.3 · thinking (effort=high)

- run 3: **77.27** — elephant, apple, laughter, childhood, ocean, shirt, music

### English · meta/muse-wonder · thinking (effort=high)

- run 3: **83.13** — shark, onion, volcano, star, childhood, anger, bicycle

### English · meta/muse-glimmer-30b · thinking (effort=high)

- run 3: **72.51** — mountain, love, child, silence, river, paper, dream

### English · anthropic/claude-fable-5 · thinking (effort=high)

- run 3: **81.63** — gravity, spoon, democracy, moss, laughter, volcano, whisper

### English · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 3: **85.82** — gravity, spoon, democracy, whale, whisper, algebra, volcano

### English · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 3: **84.93** — cat, volcano, justice, spoon, whisper, galaxy, bicycle

### English · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 3: **84.01** — volcano, whisper, calculator, betrayal, spoon, ocean, nostalgia

### English · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 3: **87.14** — volcano, spoon, jealousy, giraffe, algebra, sock, thunder

### English · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 3: **86.36** — violin, glacier, justice, sandwich, whisper, basement, nostalgia

### English · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 3: **73.26** — mountain, love, child, paper, song, rain, freedom

### English · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 3: **89.07** — volcano, spoon, jealousy, giraffe, algebra, sock, bureaucracy

### English · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 3: **84.42** — thunder, pillow, justice, river, calculus, mustard, silence

### English · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 3: **78.78** — thunder, pillow, silence, elephant, butter, hour, ankle

### English · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 3: **86.84** — volcano, spoon, justice, bacteria, trumpet, umbrella, grief

### English · sakana/fugu-ultra · thinking (effort=high)

- run 3: **76.67** — mountain, laughter, spoon, justice, ocean, candle, thunder

### English · sakana/fugu-max · no-thinking (effort=high)

- run 3: **82.46** — grief, moss, thunder, liver, fraction, bridge, honey

### English · sakana/fugu-ultra · no-thinking (effort=high)

- run 3: **77.15** — mountain, laughter, ocean, justice, feather, hunger, music

### 日本語 · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 3: **82.88** — 慈愛, 蜃気楼, 鉱山, 鯨, 素数, 憲法, 香水

### English · sakana/fugu-max · thinking (effort=high)

- run 3: **89.16** — jealousy, spoon, octopus, glacier, bankruptcy, parade, galaxy

### English · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 3: **82.67** — justice, hour, laughter, zebra, onion, spoon, mountain

### English · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 3: **79.83** — justice, mountain, spoon, whale, thunder, music, tooth

### 日本語 · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 3: **79.12** — 砂漠, 友情, 稲妻, 枕, 法律, 苔, 旋律

### 日本語 · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 3: **76.97** — 沈黙, 光, 石, 香り, 記憶, 約束, 空腹

### 日本語 · openai/gpt-5.6-luna · thinking (effort=high)

- run 3: **74.84** — 愛, 石, 鳥, 病気, 数字, 法律, 夢

### 日本語 · openai/gpt-5.6-terra · thinking (effort=high)

- run 3: **77.83** — 後悔, 沈黙, 雷, 砂, 鳥, 小麦, 砂漠

### 日本語 · openai/gpt-6-astra · no-thinking (effort=low)

- run 3: **80.47** — 砂漠, 嫉妬, 税金, くしゃみ, 明日, 幽霊, 豆腐

### 日本語 · openai/gpt-5.6-sol · thinking (effort=high)

- run 3: **82.48** — 砂漠, 良心, 鯨, 鉛筆, 味噌, 拍手, 休日

### 日本語 · google/gemini-3.8-flash · no-thinking (effort=low)

- run 3: **82.29** — 怨み, 軽石, 欠伸, 祝日, 針金, 蜃気楼, 隙間

### 日本語 · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 3: **81.66** — 未来, 正義, 砂漠, くじら, はさみ, 空腹, 香り

### 日本語 · openai/gpt-6.1-sol · thinking (effort=high)

- run 3: **80.16** — 砂漠, 嫉妬, 豆腐, 暦, 敬語, 選挙, 音楽

### 日本語 · google/gemini-3.7-flash · no-thinking (effort=low)

- run 3: **83.64** — 嫉妬, 彗星, 砥石, 苔, 義務, 渋み, らせん

### 日本語 · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 3: **73.62** — 時間, 感情, 数字, 方角, 模様, 温度, 行事

### 日本語 · google/gemini-3.5-flash · thinking (effort=high)

- run 3: **76.72** — 矛盾, 氷河, 歯車, 恐怖, 酵母, 負債, 文脈

### 日本語 · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 3: **76.72** — 重力, 感情, 液体, 権利, 沈黙, 金属, 過去

### 日本語 · google/gemini-3.6-flash · thinking (effort=high)

- run 3: **82.28** — 世紀, 半径, 通貨, 雹, 彗星, 溶岩, 脈拍

### 日本語 · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 3: **80.41** — 砂漠, 幽霊, 法律, 旋律, 偶然, 朝食, 金属

### 日本語 · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 3: **73.14** — 愛, 砂, 鳥, 嘘, 車, 影, 夜

### 日本語 · openai/gpt-6-astra · thinking (effort=high)

- run 3: **84.03** — 虹, 後悔, 毛布, 敬語, 正午, 税金, 指紋

### 日本語 · google/gemini-4-argon · no-thinking (effort=low)

- run 3: **85.42** — 後悔, フライパン, 雷, 税金, キリン, 偶数, あくび

### 日本語 · google/gemini-3.7-flash · thinking (effort=high)

- run 3: **84.64** — 嫉妬, 彗星, レンガ, サボテン, 一昨日, 関税, 酢

### 日本語 · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 3: **82.32** — 永遠, パン, 雷, 肘, 嫉妬, クジラ, 旋律

### 日本語 · google/gemini-4-neon · no-thinking (effort=low)

- run 3: **81.27** — 嫉妬, レンコン, 潜水艦, くるぶし, 税金, カマキリ, 吹雪

### 日本語 · google/gemini-3.8-flash · thinking (effort=high)

- run 3: **82.65** — 嫉妬, 対角線, 胞子, 彗星, 欠伸, 酢, 残響

### 日本語 · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 3: **75.38** — 愛, 沈黙, 速度, 記憶, 影, 境界, 約束

### 日本語 · x-ai/grok-4.20 · thinking (effort=enabled)

- run 3: **78.38** — 愛, 机, 雨, 猫, 時間, 塩, 鏡

### 日本語 · google/gemini-4-hydrogen · thinking (effort=high)

- run 3: **81.28** — 蜘蛛, 税金, 嫉妬, 胡椒, 日食, しゃっくり, 旋律

### 日本語 · google/gemini-4-neon · thinking (effort=high)

- run 3: **80.20** — 税金, 銀河, 嫉妬, カマキリ, 豆腐, バイオリン, 台形

### 日本語 · x-ai/grok-4.3 · no-thinking (effort=none)

- run 3: **72.03** — 海, 光, 夢, 影, 風, 声, 時

### 日本語 · x-ai/grok-4.3 · thinking (effort=high)

- run 3: **72.50** — 愛, 石, 鳥, 川, 夢, 家, 風

### 日本語 · x-ai/grok-4.5 · no-thinking (effort=low)

- run 3: **76.85** — 石, 愛, 雷, 蟻, 沈黙, 宇宙, 椅子

### 日本語 · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 3: **76.26** — 愛, 猫, 塩, 時間, 夢, 鉄, 歌

### 日本語 · x-ai/grok-4.5 · thinking (effort=high)

- run 3: **76.91** — 木, 涙, 舟, 蝶, 火, 影, 米

### 日本語 · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 3: **77.25** — 愛, 鉄, 象, 時間, 椅子, 雷, 歌

### 日本語 · x-ai/grok-4.6 · no-thinking (effort=low)

- run 3: **76.83** — 空, 猫, 愛, 釘, 歌, 罪, 米

### 日本語 · x-ai/grok-4.7 · no-thinking (effort=low)

- run 3: **79.50** — 空, 怒り, 椅子, 法律, 砂糖, 夢, 川

### 日本語 · meta/muse-wonder · no-thinking (effort=minimal)

- run 3: **83.08** — 石, 愛, 昨日, 沈黙, 香り, 角, 眠り

### 日本語 · x-ai/grok-4.6 · thinking (effort=high)

- run 3: **76.65** — 愛, 石, 猫, 空, 本, 時, 夢

### 日本語 · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 3: **74.86** — 空, 海, 夢, 時間, 愛, 沈黙, 石

### 日本語 · google/gemini-4-argon · thinking (effort=high)

- run 2: unscorable (0 valid) — 

### 日本語 · meta/muse-spark-open · no-thinking (effort=low)

- run 3: **79.16** — 宇宙, 慈愛, 箸, 法律, 砂漠, 旋律, 昆虫

### 日本語 · meta/muse-spark-1.3 · thinking (effort=high)

- run 3: **79.17** — 宇宙, 蚊, 味噌, 涙, 鉄, 針, 夢

### 日本語 · meta/muse-spark-open · thinking (effort=high)

- run 3: **76.26** — 無限, 沈黙, 稲妻, 慈愛, 鉄, 砂漠, 鏡

### 日本語 · anthropic/claude-fable-5 · thinking (effort=high)

- run 3: **79.12** — 石, 犬, 米, 愛, 時間, 数, 音楽

### 日本語 · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 3: **79.14** — 石, 愛, 時間, 魚, 音楽, 数, 嘘

### 日本語 · meta/muse-glimmer-30b · thinking (effort=high)

- run 3: **79.79** — 愛, 空, 紙, 時間, 声, 火, 虫

### 日本語 · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 3: **81.32** — 象, 嘘, 雪, 音楽, 鉄, 祖母, 数字

### 日本語 · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 3: **78.57** — 火山, 靴下, 嫉妬, 味噌, 借金, 祖母, 昼寝

### 日本語 · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 3: **82.62** — 蛙, 釘, 嫉妬, 火山, 膝, 味噌, 昨日

### 日本語 · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 3: **80.31** — 納豆, 銀河, 嫉妬, 階段, 蚊, 借金, 雷

### 日本語 · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 3: **81.58** — 鯨, 希望, 消しゴム, 火曜日, 雷, 味噌, 裏切り

### 日本語 · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 3: **77.60** — 鯨, 正義, 傘, 夕暮れ, 味噌, 沈黙, 砂漠

### 日本語 · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 3: **76.85** — 時間, 空気, 感情, 机, 国家, 雨, 数学

### 日本語 · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 3: **80.62** — 時間, 石, 怒り, 味噌, 責任, 雲, 鏡

### 日本語 · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 3: **78.32** — 山, 鳥, 骨, 鏡, 嘘, 香り, 時間

### 日本語 · sakana/fugu-max · thinking (effort=high)

- run 3: **76.34** — 水, 心, 時間, 言葉, 机, 音楽, 死

### 日本語 · sakana/fugu-max · no-thinking (effort=high)

- run 3: **78.29** — 水, 愛, 机, 夢, 法律, 時間, 猫

### 日本語 · meta/muse-wonder · thinking (effort=high)

- run 3: **81.33** — 亀, 豆腐, 椅子, 砂漠, 虹, 嫉妬, 明日

### 日本語 · google/gemini-4-argon · thinking (effort=high)

- run 3: **80.84** — 鯨, 鋏, 豆腐, 溶岩, 嫉妬, 税金, くるぶし

### English · openai/gpt-5.6-luna · thinking (effort=high)

- run 4: **81.83** — butterfly, democracy, hammer, ocean, laughter, cinnamon, childhood

### English · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 4: **77.39** — apple, freedom, mountain, whisper, hammer, ocean, justice

### 日本語 · x-ai/grok-4.7 · thinking (effort=high)

- run 3: **73.81** — 愛, 靴, 狼, 夜, 歌, 塩, 雪

### English · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 4: **80.59** — justice, candle, whale, laughter, mountain, needle, summer

### English · openai/gpt-5.6-sol · thinking (effort=high)

- run 4: **86.02** — cucumber, galaxy, justice, violin, volcano, childhood, whale

### English · openai/gpt-5.6-terra · thinking (effort=high)

- run 4: **76.63** — mountain, spoon, laughter, justice, cloud, hunger, forest

### English · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 4: **79.12** — apple, mountain, justice, whisper, blanket, river, memory

### 日本語 · sakana/fugu-ultra · thinking (effort=high)

- run 3: **82.49** — 悲しみ, 雪, 鍋, 秒, 蛙, 確率, 胃

### English · openai/gpt-6-astra · no-thinking (effort=low)

- run 4: **88.94** — glacier, violin, justice, butter, galaxy, boredom, carpet

### English · openai/gpt-6.1-sol · thinking (effort=high)

- run 4: **84.13** — justice, cabbage, thunder, velvet, laughter, galaxy, ankle

### English · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 4: **86.71** — octopus, democracy, velvet, thunder, alphabet, jealousy, glacier

### English · openai/gpt-6-astra · thinking (effort=high)

- run 4: **89.65** — justice, cabbage, galaxy, velvet, mosquito, arithmetic, nostalgia

### English · google/gemini-3.8-flash · no-thinking (effort=low)

- run 4: **87.98** — octopus, parable, glacier, itch, scissors, grief, galaxy

### 日本語 · sakana/fugu-ultra · no-thinking (effort=high)

- run 3: **76.87** — 音, 鉄, 海, 椅子, 法律, 鳥, 歴史

### English · google/gemini-3.6-flash · thinking (effort=high)

- run 4: **90.11** — galaxy, echo, fungus, nostalgia, anvil, bankruptcy, drought

### English · google/gemini-3.7-flash · thinking (effort=high)

- run 4: **88.61** — camel, sarcasm, anvil, glacier, parliament, mustard, nausea

### English · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 4: **85.36** — thunder, guilt, spoon, galaxy, photosynthesis, chuckle, sponge

### 日本語 · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 3: **80.79** — 石, 魚, 機械, 天気, 時間, 数, 悲しみ

### English · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 4: **88.94** — grief, iron, algae, whisper, parabola, enzyme, ancestor

### English · google/gemini-3.7-flash · no-thinking (effort=low)

- run 4: **89.26** — glacier, envy, celery, anvil, spleen, democracy, parachute

### English · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 4: **83.65** — nebula, fork, justice, whisper, brick, melody, shadow

### 日本語 · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 3: **78.04** — 石, 鯨, 稲妻, 匂い, 正義, 穴, 言葉

### English · google/gemini-4-argon · no-thinking (effort=low)

- run 4: **89.08** — grief, fork, galaxy, beetle, legislation, mustard, whisper

### English · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 4: **85.07** — whim, tide, thimble, paradox, melody, anchor, meringue

### English · google/gemini-3.5-flash · thinking (effort=high)

- run 4: **84.43** — nostalgia, star, leather, rust, bridge, infinity, beetle

### English · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 4: **87.52** — jealousy, blizzard, eyebrow, vinegar, umbrella, octopus, century

### English · google/gemini-3.8-flash · thinking (effort=high)

- run 4: **87.69** — nostalgia, galaxy, lichen, anvil, magma, treason, mirage

### English · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 4: **72.69** — tree, freedom, whisper, ocean, justice, laughter, mountain

### English · google/gemini-4-hydrogen · thinking (effort=high)

- run 4: **82.83** — nostalgia, comet, vinegar, century, octopus, cathedral, melody

### English · google/gemini-4-neon · no-thinking (effort=low)

- run 4: **88.89** — glacier, mosquito, spatula, nostalgia, diplomacy, melody, pretzel

### English · x-ai/grok-4.20 · thinking (effort=enabled)

- run 4: **72.12** — love, mountain, justice, bread, thunder, ocean, laughter

### English · x-ai/grok-4.3 · no-thinking (effort=none)

- run 4: **76.35** — mountain, justice, blanket, whisper, shadow, harvest, echo

### English · x-ai/grok-4.3 · thinking (effort=high)

- run 4: **76.00** — happiness, mountain, bicycle, justice, ocean, chair, apple

### English · google/gemini-4-neon · thinking (effort=high)

- run 4: **89.24** — jealousy, pretzel, comet, banjo, giraffe, syllable, escalator

### English · x-ai/grok-4.5 · no-thinking (effort=low)

- run 4: **78.75** — freedom, chair, ocean, justice, butterfly, brick, melody

### English · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 4: **74.18** — joy, tiger, tree, rock, star, storm, apple

### English · x-ai/grok-4.5 · thinking (effort=high)

- run 4: **76.97** — apple, justice, elephant, thunder, friendship, hammer, dream

### English · x-ai/grok-4.6 · no-thinking (effort=low)

- run 4: **79.89** — chair, freedom, tiger, bread, lightning, knee, hope

### English · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 4: **80.65** — chair, cloud, ghost, idea, kangaroo, piano, revolution

### English · meta/muse-wonder · no-thinking (effort=minimal)

- run 4: **73.42** — mountain, laughter, sand, freedom, cloud, baby, stone

### English · x-ai/grok-4.7 · no-thinking (effort=low)

- run 4: **79.83** — ocean, truth, hammer, laughter, forest, memory, bicycle

### English · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 4: **76.05** — ocean, freedom, hammer, whisper, childhood, thunder, blanket

### English · meta/muse-spark-open · thinking (effort=high)

- run 4: **84.00** — mountain, laughter, democracy, guitar, galaxy, cinnamon, pillow

### English · meta/muse-spark-open · no-thinking (effort=low)

- run 4: **82.07** — galaxy, pebble, sorrow, cathedral, tornado, melody, forest

### English · google/gemini-4-argon · thinking (effort=high)

- run 4: **91.21** — asteroid, mustard, jealousy, pelican, umbrella, cathedral, saxophone

### English · x-ai/grok-4.6 · thinking (effort=high)

- run 4: **79.28** — elephant, justice, cloud, hammer, laughter, desert, poetry

### English · x-ai/grok-4.7 · thinking (effort=high)

- run 4: **81.28** — sparrow, kindness, teapot, winter, laughter, hunger, pencil

### English · meta/muse-glimmer-30b · thinking (effort=high)

- run 4: **74.27** — love, mountain, bread, laughter, river, chair, shadow

### English · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 4: **84.35** — gravity, spoon, jealousy, whale, democracy, whisper, cactus

### English · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 4: **77.10** — child, mountain, laughter, candle, silence, paper, river

### English · meta/muse-spark-1.3 · thinking (effort=high)

- run 4: **81.72** — galaxy, sadness, penguin, onion, pillow, eternity, melody

### English · anthropic/claude-fable-5 · thinking (effort=high)

- run 4: **87.37** — honesty, pollen, anchor, laughter, glacier, oxygen, puppet

### English · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 4: **87.66** — volcano, spoon, jealousy, giraffe, algebra, sneeze, democracy

### English · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 4: **86.03** — cat, justice, spoon, volcano, melody, umbrella, bacteria

### English · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 4: **86.15** — volcano, whisper, calculator, grief, spoon, democracy, butterfly

### English · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 4: **90.17** — volcano, whisper, spreadsheet, grandmother, justice, pickle, satellite

### English · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 4: **86.43** — thunder, pillow, justice, glacier, carrot, violin, equator

### English · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 4: **88.83** — volcano, teaspoon, jealousy, giraffe, democracy, saxophone, mustard

### English · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 4: **85.96** — elephant, justice, spoon, volcano, symphony, bacteria, carpet

### English · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 4: **83.05** — elephant, thunder, democracy, sandwich, anchor, gravel, pillow

### English · meta/muse-wonder · thinking (effort=high)

- run 4: **86.98** — galaxy, toothbrush, democracy, mushroom, volcano, piano, nostalgia

### English · sakana/fugu-max · no-thinking (effort=high)

- run 4: **85.89** — galaxy, itch, debt, brick, fungus, melody, fog

### English · sakana/fugu-max · thinking (effort=high)

- run 4: **91.28** — glacier, sympathy, zipper, squid, melody, parliament, itch

### 日本語 · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 4: **78.92** — 希望, 彗星, 珊瑚, 沈黙, 羅針盤, 嫉妬, 蜃気楼

### 日本語 · openai/gpt-5.6-luna · thinking (effort=high)

- run 4: **77.60** — 鯨, 砂漠, 虹, 味噌, 沈黙, 嫉妬, 迷路

### 日本語 · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 4: **78.60** — 砂漠, 友情, 時計, 雷, 法律, 苺, 夢

### English · sakana/fugu-ultra · no-thinking (effort=high)

- run 4: **80.42** — mountain, laughter, bread, justice, feather, clock, ocean

### 日本語 · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 4: **70.64** — 愛, 石, 音, 夢, 海, 影, 糸

### English · sakana/fugu-ultra · thinking (effort=high)

- run 4: **77.29** — mountain, laughter, ocean, justice, candle, thunder, insect

### English · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 4: **79.86** — mountain, justice, spoon, whale, melody, childhood, salt

### 日本語 · openai/gpt-5.6-sol · thinking (effort=high)

- run 4: **79.39** — 砂漠, 友情, 箪笥, 雷, 酢, 膝, 祭り

### 日本語 · openai/gpt-6-astra · no-thinking (effort=low)

- run 4: **84.32** — 砂漠, はさみ, 嫉妬, 税金, 昨日, 香り, きのこ

### 日本語 · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 4: **78.66** — 虹, 納豆, 友情, 歯車, 砂漠, 税金, 眠気

### 日本語 · openai/gpt-5.6-terra · thinking (effort=high)

- run 4: **79.17** — 苔, 雷, 靴, 愛, 借金, 眠り, 祭り

### 日本語 · openai/gpt-6.1-sol · thinking (effort=high)

- run 4: **80.36** — 砂漠, 嫉妬, 豆腐, 税金, くしゃみ, 毛布, 偶然

### 日本語 · openai/gpt-6-astra · thinking (effort=high)

- run 4: **77.76** — 嫉妬, 砂漠, 毛糸, 税金, くしゃみ, 音楽, 幽霊

### 日本語 · google/gemini-3.8-flash · no-thinking (effort=low)

- run 4: **82.51** — 嫉妬, 釘, 彗星, 苦味, 義務, 螺旋, 汗

### 日本語 · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 4: **79.25** — 虚無, 時間, 光, 怒り, 国家, 三角, 質量

### 日本語 · google/gemini-3.7-flash · no-thinking (effort=low)

- run 4: **80.12** — 嫉妬, 針, 銀河, 借金, 酢, クラゲ, 残響

### 日本語 · google/gemini-3.6-flash · thinking (effort=high)

- run 4: **82.59** — 過去, ゼロ, 嫉妬, 鯨, 醤油, 眉毛, 法律

### 日本語 · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 4: **73.51** — 重力, 感情, 液体, 法律, 細菌, 数字, 筋肉

### 日本語 · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 4: **73.84** — 概念, 砂漠, 音楽, 法律, 幽霊, 数字, 感情

### 日本語 · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 4: **79.92** — 真理, 星, アメーバ, 歯車, 悲哀, 永遠, 貨幣

### 日本語 · google/gemini-3.5-flash · thinking (effort=high)

- run 4: **82.56** — 嫉妬, 砂利, 利息, 深海, 例外, 落雷, キノコ

### 日本語 · google/gemini-4-argon · no-thinking (effort=low)

- run 4: **83.54** — 雷, 嫉妬, ハサミ, 伝統, キリン, 偶数, 法律

### 日本語 · google/gemini-3.7-flash · thinking (effort=high)

- run 4: **82.72** — 彗星, 木綿, 嫉妬, 歩道橋, 関税, 母音, 胃袋

### English · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 4: **82.06** — giraffe, ocean, hammer, soup, grandmother, justice, century

### 日本語 · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 4: **81.46** — 彗星, 鋏, 郷愁, 珊瑚, 沈黙, 蜂蜜, 裁判

### 日本語 · google/gemini-4-neon · no-thinking (effort=low)

- run 4: **80.51** — 矛盾, 彗星, カマキリ, 醤油, 歯車, まつ毛, 交差点

### 日本語 · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 4: **76.19** — 時間, 愛, 嵐, 沈黙, 鏡, 影, 記憶

### 日本語 · x-ai/grok-4.20 · thinking (effort=enabled)

- run 4: **78.61** — 愛, 虎, 橋, 運命, 米, 耳, 炎

### 日本語 · google/gemini-4-hydrogen · thinking (effort=high)

- run 4: **80.21** — 嫉妬, 税金, サボテン, バイオリン, くしゃみ, 雷, 三角形

### 日本語 · google/gemini-3.8-flash · thinking (effort=high)

- run 4: **82.19** — 胃袋, 球根, 郷愁, 関税, 砂丘, 消火栓, 段落

### 日本語 · x-ai/grok-4.3 · no-thinking (effort=none)

- run 4: **78.10** — 宇宙, 愛情, 微積分, 時計, 虹, 絶望, 分子

### 日本語 · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 4: **80.71** — 愛, 時間, 石, 象, 火, 記憶, 宇宙

### 日本語 · x-ai/grok-4.3 · thinking (effort=high)

- run 4: **74.38** — 愛, 机, 思想, 雲, 鳥, 正義, 壁

### 日本語 · x-ai/grok-4.5 · no-thinking (effort=low)

- run 4: **82.34** — 雲, 契約, 涙, 車輪, 沈黙, 砂糖, 議会

### 日本語 · x-ai/grok-4.5 · thinking (effort=high)

- run 4: **79.66** — 木, 希望, 猫, 星, 恐怖, 窓, 油

### 日本語 · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 4: **79.01** — 時間, 愛, 正義, 塩, 虎, 針, 壁

### 日本語 · google/gemini-4-neon · thinking (effort=high)

- run 4: **80.03** — 彗星, カマキリ, オムレツ, 嫉妬, 税金, バイオリン, しゃっくり

### 日本語 · x-ai/grok-4.6 · no-thinking (effort=low)

- run 4: **78.76** — 雲, 靴, 怒り, 塩, 祭り, 胃, 永遠

### 日本語 · meta/muse-wonder · no-thinking (effort=minimal)

- run 4: **74.35** — 砂, 愛情, 音, 時間, 鏡, 影, 香り

### 日本語 · x-ai/grok-4.7 · no-thinking (effort=low)

- run 4: **78.62** — 石, 怒り, 法律, 風, 夢, 猫, 沈黙

### 日本語 · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 4: **75.72** — 愛, 石, 未来, 夢, 雨, 自由, 騒音

### 日本語 · meta/muse-spark-open · thinking (effort=high)

- run 4: **75.61** — 永遠, 王冠, 稲妻, 嫉妬, 砂漠, 旋律, 鯨

### 日本語 · meta/muse-spark-open · no-thinking (effort=low)

- run 4: **76.07** — 空, 椅子, 稲妻, 蜂蜜, 沈黙, 指輪, 砂漠

### 日本語 · meta/muse-glimmer-30b · thinking (effort=high)

- run 4: **77.33** — 星, 卵, 憎しみ, 鏡, 火, 砂, 嘘

### 日本語 · x-ai/grok-4.6 · thinking (effort=high)

- run 4: **74.33** — りんご, 電車, 猫, 雨, 愛, 山, 塩

### 日本語 · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 4: **72.11** — 山, 海, 炎, 風, 涙, 夢, 骨

### 日本語 · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 4: **79.74** — 石, 犬, 喜び, 時間, 海, 音楽, 正義

### 日本語 · anthropic/claude-fable-5 · thinking (effort=high)

- run 4: **84.55** — 石, 犬, 自由, 悲しみ, 昨日, 音, 税金

### 日本語 · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 4: **81.89** — 海, 正義, 蟻, 音楽, 鉄, 祖母, 時間

### 日本語 · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 4: **77.18** — 火山, 靴下, 嫉妬, 納豆, 鉛筆, 鯨, 睫毛

### 日本語 · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 4: **79.27** — 火山, 靴下, 約束, 蜂蜜, 沈黙, 歯車, 祖母

### 日本語 · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 4: **82.13** — 雲, 鉛筆, 正義, 鯨, 昨日, 悲しみ, 酢

### 日本語 · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 4: **80.86** — 鯨, 約束, 砂糖, 階段, 孤独, 雷, 鉛筆

### 日本語 · meta/muse-wonder · thinking (effort=high)

- run 4: **79.52** — 櫛, ペンギン, 砂糖, 雷, 将棋, 借金, 葬式

### 日本語 · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 4: **79.08** — 時間, 海原, 感情, 機械, 花嫁, 電圧, 哲学

### 日本語 · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 4: **79.26** — 鯨, 正義, 靴下, 雷, 豆腐, 階段, 約束

### 日本語 · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 4: **79.70** — 石, 喜び, 数, 指, 海, 言葉, 時計

### 日本語 · x-ai/grok-4.7 · thinking (effort=high)

- run 4: **80.25** — 鯨, 靴, 怒り, 北, 砂糖, 祭り, 沈黙

### 日本語 · sakana/fugu-max · no-thinking (effort=high)

- run 4: **77.14** — 宇宙, 記憶, 鉛筆, 怒り, 細菌, 音楽, 貨幣

### 日本語 · sakana/fugu-max · thinking (effort=high)

- run 4: **78.04** — 夢, 石, 法律, 匂い, 川, 怒り, 数字

### 日本語 · meta/muse-spark-1.3 · thinking (effort=high)

- run 4: **74.60** — 熊, 花, 石, 椅子, 肩, 餅, 虹

### English · openai/gpt-5.6-luna · thinking (effort=high)

- run 5: **81.47** — elephant, democracy, spoon, volcano, happiness, whisper, cabbage

### English · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 5: **83.21** — mountain, whisper, justice, teapot, butterfly, hunger, library

### English · openai/gpt-5.6-sol · thinking (effort=high)

- run 5: **87.57** — justice, volcano, lullaby, needle, orchard, thunder, passport

### English · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 5: **78.66** — mountain, justice, whisper, candle, child, ocean, memory

### English · openai/gpt-5.6-terra · thinking (effort=high)

- run 5: **78.90** — rock, whisper, justice, puppy, feast, shadow, river

### English · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 5: **76.59** — apple, mountain, whisper, freedom, hammer, rainbow, laughter

### 日本語 · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 4: **79.51** — 石, 鯨, 雷, 砂糖, 機械, 踊り, 悲しみ

### 日本語 · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 4: **78.08** — 石, 鯨, 雷, 靴, 苦味, 友情, 値段

### English · openai/gpt-6-astra · no-thinking (effort=low)

- run 5: **88.13** — galaxy, vinegar, justice, hammock, mosquito, laughter, alphabet

### 日本語 · sakana/fugu-ultra · thinking (effort=high)

- run 4: **82.48** — 鉄, 嘘, 胃, 税, 南, 泡, 昔

### English · openai/gpt-6-astra · thinking (effort=high)

- run 5: **88.32** — glacier, democracy, velvet, vinegar, orchestra, jealousy, suitcase

### English · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 5: **86.47** — democracy, cabbage, galaxy, velvet, thunder, ankle, jealousy

### English · google/gemini-3.8-flash · no-thinking (effort=low)

- run 5: **87.41** — grief, mushroom, galaxy, zipper, century, elbow, justice

### 日本語 · sakana/fugu-ultra · no-thinking (effort=high)

- run 4: **78.53** — 愛, 鉄, 昨日, 胃, 音, 嘘, 海

### English · google/gemini-3.7-flash · no-thinking (effort=low)

- run 5: **89.28** — nostalgia, mushroom, anvil, eclipse, vinegar, bankruptcy, whisker

### English · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 5: **85.40** — grief, spatula, galaxy, whisper, algorithm, shadow, glacier

### English · openai/gpt-6.1-sol · thinking (effort=high)

- run 5: **83.45** — octopus, democracy, velvet, thunder, alphabet, nightmare, shovel

### English · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 5: **85.17** — grief, neutron, sand, melody, justice, liver, triangle

### English · google/gemini-3.6-flash · thinking (effort=high)

- run 5: **91.47** — spleen, galaxy, accordion, nostalgia, treason, glacier, cinnamon

### English · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 5: **88.53** — whisper, brick, solitude, nebula, spoon, justice, fungus

### English · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 5: **89.70** — volcano, symphony, democracy, fungus, needle, mirage, ledger

### English · google/gemini-3.7-flash · thinking (effort=high)

- run 5: **86.98** — galaxy, spleen, accordion, jellyfish, cactus, vinegar, tornado

### English · google/gemini-4-argon · no-thinking (effort=low)

- run 5: **90.46** — toaster, jellyfish, democracy, tornado, algebra, grief, pebble

### English · google/gemini-3.5-flash · thinking (effort=high)

- run 5: **85.26** — whale, nostalgia, glacier, bicycle, symmetry, vinegar, lightning

### English · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 5: **89.28** — glacier, grief, lantern, octopus, law, cinnamon, ankle

### English · google/gemini-3.8-flash · thinking (effort=high)

- run 5: **88.11** — octopus, anvil, grief, glacier, treaty, lightning, molasses

### English · google/gemini-4-neon · no-thinking (effort=low)

- run 5: **89.15** — glacier, democracy, cinnamon, eyelash, umbrella, mosquito, lullaby

### English · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 5: **68.42** — love, mountain, idea, ocean, silence, fire, whisper

### English · google/gemini-4-hydrogen · thinking (effort=high)

- run 5: **87.78** — octopus, cactus, glacier, vinegar, jealousy, bankruptcy, escalator

### English · x-ai/grok-4.20 · thinking (effort=enabled)

- run 5: **77.33** — apple, courage, elephant, eternity, bicycle, thunder, diamond

### English · x-ai/grok-4.3 · thinking (effort=high)

- run 5: **77.28** — apple, democracy, elephant, mountain, happiness, river, chair

### English · x-ai/grok-4.3 · no-thinking (effort=none)

- run 5: **68.40** — apple, river, cloud, book, mountain, ocean, forest

### English · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 5: **75.26** — elephant, mountain, ocean, justice, bicycle, cloud, hammer

### English · google/gemini-4-neon · thinking (effort=high)

- run 5: **90.99** — glacier, jealousy, lasagna, banjo, bankruptcy, giraffe, escalator

### English · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 5: **74.61** — apple, elephant, mountain, ocean, fire, bicycle, book

### English · x-ai/grok-4.5 · no-thinking (effort=low)

- run 5: **84.02** — brick, freedom, tiger, thunder, needle, memory, cheese

### English · x-ai/grok-4.5 · thinking (effort=high)

- run 5: **80.29** — tiger, freedom, hammer, cloud, justice, banana, song

### English · x-ai/grok-4.6 · no-thinking (effort=low)

- run 5: **80.29** — elephant, philosophy, hammer, ocean, democracy, pillow, thunder

### English · x-ai/grok-4.7 · no-thinking (effort=low)

- run 5: **75.84** — ocean, hope, knife, forest, minute, shadow, bread

### English · meta/muse-wonder · no-thinking (effort=minimal)

- run 5: **83.65** — elephant, screwdriver, freedom, bread, volcano, melody, sand

### English · meta/muse-wonder · thinking (effort=high)

- run 5: **82.14** — volcano, piano, penguin, nostalgia, soup, lightning, pillow

### English · x-ai/grok-4.6 · thinking (effort=high)

- run 5: **82.24** — elephant, justice, pebble, laughter, volcano, needle, eternity

### English · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 5: **77.61** — freedom, stone, melody, hunger, mirror, thunder, childhood

### English · meta/muse-spark-open · no-thinking (effort=low)

- run 5: **81.48** — ocean, justice, lightning, hammer, melody, tomato, galaxy

### English · x-ai/grok-4.7 · thinking (effort=high)

- run 5: **77.07** — justice, ocean, childhood, eagle, pebble, laughter, mountain

### English · meta/muse-glimmer-30b · thinking (effort=high)

- run 5: **71.67** — sky, love, table, music, sand, freedom, fire

### English · meta/muse-spark-open · thinking (effort=high)

- run 5: **76.50** — ocean, justice, thunder, mirror, candle, laughter, feather

### English · google/gemini-4-argon · thinking (effort=high)

- run 5: **89.96** — spider, tornado, jealousy, algebra, violin, ankle, mustard

### English · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 5: **83.79** — gravity, spoon, jealousy, volcano, democracy, moth, whisper

### English · anthropic/claude-fable-5 · thinking (effort=high)

- run 5: **83.27** — cloud, spoon, justice, elephant, volcano, laughter, thread

### English · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 5: **82.92** — ocean, pencil, democracy, giraffe, whisper, volcano, sadness

### English · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 5: **73.40** — love, mountain, candle, silence, elephant, paper, dream

### English · meta/muse-spark-1.3 · thinking (effort=high)

- run 5: **79.53** — eternity, kindness, mushroom, ocean, mirror, feather, melody

### English · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 5: **87.54** — volcano, justice, spoon, nostalgia, whale, algebra, umbrella

### English · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 5: **87.14** — volcano, spoon, jealousy, giraffe, algebra, sock, thunder

### English · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 5: **87.54** — volcano, justice, spoon, nostalgia, whale, algebra, umbrella

### English · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 5: **85.11** — thunder, velvet, mortgage, lighthouse, harvest, silence, quartz

### English · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 5: **87.49** — giraffe, democracy, toothbrush, volcano, jealousy, violin, sandwich

### English · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 5: **84.60** — justice, thunder, kettle, elbow, violin, ocean, rumor

### English · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 5: **83.56** — elephant, justice, hammer, bread, knee, galaxy, melody

### English · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 5: **79.16** — justice, hammer, ocean, whisper, elephant, grief, century

### English · sakana/fugu-max · thinking (effort=high)

- run 5: **89.32** — octopus, glacier, nostalgia, anvil, verdict, fragrance, skeleton

### English · sakana/fugu-max · no-thinking (effort=high)

- run 5: **91.01** — fern, kidney, glacier, pliers, grief, galaxy, melody

### 日本語 · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 5: **80.36** — 愛, 珊瑚, 平方根, 蜃気楼, 倫理, 彗星, 味噌

### English · sakana/fugu-ultra · no-thinking (effort=high)

- run 5: **81.90** — tiger, chair, justice, bread, river, coin, disease

### English · sakana/fugu-ultra · thinking (effort=high)

- run 5: **76.04** — mountain, justice, spoon, elephant, bread, rain, castle

### 日本語 · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 5: **79.08** — 銀河, 友情, 鉛筆, 雷, 沈黙, 砂糖, 祭り

### 日本語 · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 5: **73.09** — 愛, 石, 猫, 雨, 夢, 音, 穴

### 日本語 · openai/gpt-5.6-luna · thinking (effort=high)

- run 5: **75.25** — 愛, 砂漠, 鯨, 雷, 納豆, 鏡, 夢

### 日本語 · openai/gpt-5.6-sol · thinking (effort=high)

- run 5: **80.73** — 砂漠, 嫉妬, 冷蔵庫, 借金, 虹, 昆布, 葬式

### 日本語 · openai/gpt-5.6-terra · thinking (effort=high)

- run 5: **76.47** — 恐竜, 雲, 約束, 痛み, 沈黙, 影, 冗談

### English · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 5: **79.55** — justice, hammer, ocean, sparrow, laughter, century, shadow

### 日本語 · openai/gpt-6-astra · no-thinking (effort=low)

- run 5: **81.67** — 虹, 嫉妬, 税金, 豆腐, 靴下, 昨日, 蝶

### 日本語 · google/gemini-3.8-flash · no-thinking (effort=low)

- run 5: **82.79** — あくび, 砂漠, 妥協, 稲妻, クラゲ, 記憶, 油絵

### 日本語 · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 5: **79.94** — 虹, 味噌, 良心, 砂漠, 踊り, 税金, 眠り

### 日本語 · google/gemini-3.7-flash · no-thinking (effort=low)

- run 5: **78.11** — 嫉妬, 砂利, 法律, 踵, 稲妻, 煎餅, 隙間

### 日本語 · google/gemini-3.7-flash · thinking (effort=high)

- run 5: **84.77** — 退屈, 隕石, しゃっくり, 靴べら, 正午, キノコ, 関税

### 日本語 · google/gemini-3.6-flash · thinking (effort=high)

- run 5: **82.77** — 郷愁, 雷鳴, 苔, 鋸, くしゃみ, 借金, 粘土

### 日本語 · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 5: **76.89** — 時間, 正義, 沈黙, 重力, 愛, 砂漠, 音楽

### 日本語 · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 5: **79.71** — 概念, 重力, 粘土, 正義, 沈黙, 細菌, 角膜

### 日本語 · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 5: **77.24** — 過去, 鏡, 嘘, 夢, 雷, 骨, 塩

### 日本語 · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 5: **76.43** — 砂漠, 音楽, 数学, 嫉妬, 鉛筆, 孤独, 呼吸

### 日本語 · openai/gpt-6.1-sol · thinking (effort=high)

- run 5: **84.28** — 稲妻, 嫉妬, 定規, 祖先, 税金, たんぽぽ, 正午

### 日本語 · google/gemini-3.5-flash · thinking (effort=high)

- run 5: **81.67** — 瞬間, 義務, 肝臓, 退屈, 鯨, 砂糖, 影

### 日本語 · openai/gpt-6-astra · thinking (effort=high)

- run 5: **77.42** — 鯨, 法律, 納豆, 永遠, 靴下, 冗談, 砂漠

### 日本語 · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 5: **78.16** — 雷, 嫉妬, 歯車, 鯨, 永遠, 砂糖, 爪

### 日本語 · google/gemini-4-argon · no-thinking (effort=low)

- run 5: **81.30** — クジラ, 嫉妬, ハサミ, 雷, 納豆, 割り算, 睡眠

### 日本語 · google/gemini-4-argon · thinking (effort=high)

- run 4: unscorable (0 valid) — 

### 日本語 · google/gemini-4-neon · no-thinking (effort=low)

- run 5: **82.43** — 矛盾, 吹雪, パイナップル, カタツムリ, 歯車, あくび, 正午

### 日本語 · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 5: **77.29** — 量子, 記憶, 嵐, 境界, 沈黙, 影, 渦

### 日本語 · google/gemini-4-hydrogen · thinking (effort=high)

- run 5: **81.20** — 彗星, 蜘蛛, 酢, くしゃみ, 郷愁, 靴下, 偶数

### 日本語 · x-ai/grok-4.20 · thinking (effort=enabled)

- run 5: **74.77** — 愛, 雨, 夢, 星, 味, 声, 力

### 日本語 · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 5: **77.07** — 愛, 机, 夢, 塩, 戦争, 時間, 心

### 日本語 · x-ai/grok-4.3 · no-thinking (effort=none)

- run 5: **77.25** — 月, 自由, 砂, 影, 夢, 鍵, 風

### 日本語 · x-ai/grok-4.5 · thinking (effort=high)

- run 5: **74.94** — 石, 夢, 海, 時間, 愛, 机, 音楽

### 日本語 · x-ai/grok-4.3 · thinking (effort=high)

- run 5: **76.34** — 時間, 花, 怒り, 山, 本, 心, 星

### 日本語 · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 5: **77.96** — 夢, 鉄, 毒, 嵐, 塩, 本, 靴

### 日本語 · x-ai/grok-4.5 · no-thinking (effort=low)

- run 5: **74.41** — 石, 夢, 海, 音楽, 時間, 猫, 愛

### 日本語 · x-ai/grok-4.6 · no-thinking (effort=low)

- run 5: **77.58** — 雲, 塩, 靴, 正義, 沈黙, 蝶, 階段

### 日本語 · google/gemini-3.8-flash · thinking (effort=high)

- run 5: **84.18** — 彗星, 苔, 乾電池, あくび, 残響, 負債, 対称

### 日本語 · x-ai/grok-4.7 · no-thinking (effort=low)

- run 5: **79.17** — 椅子, 怒り, 米, 約束, 雷, 膝, 歌

### 日本語 · meta/muse-wonder · no-thinking (effort=minimal)

- run 5: **74.49** — 石, 愛, 時間, 音, 味, 雨, 夢

### 日本語 · x-ai/grok-4.6 · thinking (effort=high)

- run 5: **80.38** — 空, 机, 幸福, 雷, 時間, 音楽, 釘

### 日本語 · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 5: **82.51** — 太陽, 悲しみ, 指, 米, 包丁, 旋律, 昨日

### 日本語 · meta/muse-spark-open · thinking (effort=high)

- run 5: **79.15** — 慈悲, 砂漠, 旋律, 幽霊, 刃物, 羊毛, 悪臭

### 日本語 · meta/muse-spark-open · no-thinking (effort=low)

- run 5: **77.87** — 宇宙, 慈愛, 岩石, 旋律, 法律, 墓, 醤油

### 日本語 · google/gemini-4-neon · thinking (effort=high)

- run 5: **80.71** — 嫉妬, うどん, 選挙, くるぶし, 竜巻, クジラ, 石炭

### 日本語 · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 5: **75.91** — 山, 海, 涙, 笑い, 糸, 鏡, 風

### 日本語 · meta/muse-spark-1.3 · thinking (effort=high)

- run 5: **78.05** — 怒り, 石, 鳥, 木, 鍵, 雷, 匂い

### 日本語 · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 5: **83.30** — 石, 雲, 正義, 匂い, 昨日, 笑い, 数

### 日本語 · meta/muse-glimmer-30b · thinking (effort=high)

- run 5: **80.25** — 火, 塩, 手, 嘘, 鏡, 糸, 墓

### 日本語 · anthropic/claude-fable-5 · thinking (effort=high)

- run 5: **78.48** — 石, 愛, 時間, 魚, 音, 約束, 数

### 日本語 · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 5: **76.78** — 石, 愛, 電車, 蟻, 音楽, 海, 法律

### 日本語 · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 5: **77.72** — 象, 借金, 雷, 靴下, 友情, 砂漠, くしゃみ

### 日本語 · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 5: **79.15** — 鯨, 嫉妬, 靴下, 火山, 税金, 納豆, 肘

### 日本語 · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 5: **80.32** — 海, 約束, 靴下, 雷, 退屈, ピアノ, 祖母

### 日本語 · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 5: **79.63** — 海, 約束, 鉛筆, 孤独, 豆腐, 靴下, 歴史

### 日本語 · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 5: **78.32** — 時間, 感情, 石垣, 音楽, 税金, 蛙, 哲学

### 日本語 · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 5: **81.69** — 石, 蟻, 怒り, 昨日, 鋏, 税金, 歌

### 日本語 · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 5: **77.54** — 時間, 石, 痛み, 借金, 夢, 季節, 音楽

### 日本語 · meta/muse-wonder · thinking (effort=high)

- run 5: **81.70** — 昨日, 幸福, 法律, 岩, 熊, 雷, 匂い

### 日本語 · sakana/fugu-max · no-thinking (effort=high)

- run 5: **77.42** — 石, 犬, 心, 時間, 社会, 数字, 言葉

### 日本語 · sakana/fugu-max · thinking (effort=high)

- run 5: **77.01** — 石, 愛, 時間, 音楽, 戦争, 水, 夢

### 日本語 · sakana/fugu-ultra · thinking (effort=high)

- run 5: **78.24** — 鉄, 嘘, 蛙, 音楽, 椅子, 法律, 海

### English · openai/gpt-5.6-luna · thinking (effort=high)

- run 6: **84.64** — mountain, democracy, butterfly, saxophone, hunger, ocean, needle

### English · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 6: **80.25** — mountain, whisper, democracy, lantern, elephant, jealousy, ocean

### English · openai/gpt-5.6-sol · thinking (effort=high)

- run 6: **82.09** — freedom, hammer, penguin, music, cabbage, planet, childhood

### English · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 6: **87.25** — justice, volcano, lullaby, spoon, jealousy, penguin, currency

### English · openai/gpt-5.6-terra · thinking (effort=high)

- run 6: **74.88** — stone, laughter, forest, idea, bread, child, thunder

### 日本語 · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 5: **81.04** — 石, 鯨, 愛, 雷, 靴, 法律, 昨日

### English · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 6: **82.00** — mountain, whisper, justice, spoon, kitten, rain, memory

### 日本語 · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 5: **79.09** — 鯨, 鋏, 砂漠, 雷, 匂い, 眠り, 嫉妬

### English · openai/gpt-6-astra · no-thinking (effort=low)

- run 6: **86.50** — justice, mosquito, velvet, galaxy, laughter, shovel, perfume

### English · openai/gpt-6.1-sol · thinking (effort=high)

- run 6: **89.59** — galaxy, jealousy, spoon, democracy, fungus, lullaby, avalanche

### 日本語 · sakana/fugu-ultra · no-thinking (effort=high)

- run 5: **80.09** — 滝, 胃, 暦, 影, 運, 蜜, 罰

### English · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 6: **89.67** — glacier, honesty, violin, mosquito, alphabet, thunder, elbow

### English · openai/gpt-6-astra · thinking (effort=high)

- run 6: **88.04** — galaxy, vinegar, democracy, mosquito, velvet, grief, tunnel

### English · google/gemini-3.7-flash · no-thinking (effort=low)

- run 6: **83.94** — frog, guilt, anvil, thunder, mustard, divorce, rib

### English · google/gemini-3.8-flash · no-thinking (effort=low)

- run 6: **88.23** — glacier, octopus, zipper, spleen, mustard, eclipse, nostalgia

### English · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 6: **85.45** — silence, granite, symphony, nostalgia, mitosis, shadow, gossip

### English · google/gemini-3.7-flash · thinking (effort=high)

- run 6: **88.49** — nostalgia, glacier, riddle, squid, bankruptcy, zipper, shadow

### English · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 6: **80.34** — silence, gravity, spoon, grief, bacterium, melody, sand

### English · google/gemini-3.6-flash · thinking (effort=high)

- run 6: **88.68** — galaxy, grief, fungus, anvil, paradox, curfew, lava

### English · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 6: **86.41** — cloud, whisper, anchor, democracy, moss, screwdriver, melancholy

### English · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 6: **90.74** — melancholy, canyon, spore, thimble, knot, echo, census

### English · google/gemini-3.5-flash · thinking (effort=high)

- run 6: **82.47** — uncle, granite, grief, glacier, balcony, fern, century

### English · google/gemini-4-argon · no-thinking (effort=low)

- run 6: **84.25** — elephant, sorrow, fork, democracy, hurricane, velvet, century

### English · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 6: **82.66** — grief, comet, fern, octopus, umbrella, honey, lightning

### English · google/gemini-4-hydrogen · thinking (effort=high)

- run 6: **89.52** — jealousy, octopus, pretzel, saxophone, bankruptcy, volcano, tuxedo

### English · google/gemini-4-neon · no-thinking (effort=low)

- run 6: **90.13** — democracy, mosquito, glacier, violin, vinegar, eyebrow, attic

### English · google/gemini-4-argon · thinking (effort=high)

- run 6: **90.63** — boredom, lasagna, galaxy, ankle, tractor, jellyfish, violin

### English · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 6: **75.12** — apple, justice, mountain, whisper, freedom, river, laughter

### English · x-ai/grok-4.20 · thinking (effort=enabled)

- run 6: **74.96** — freedom, river, wisdom, cloud, justice, flame, memory

### English · google/gemini-4-neon · thinking (effort=high)

- run 6: **91.65** — lasagna, galaxy, giraffe, saxophone, jealousy, bracelet, bankruptcy

### English · x-ai/grok-4.3 · thinking (effort=high)

- run 6: **71.80** — elephant, idea, shadow, freedom, book, mountain, courage

### English · x-ai/grok-4.3 · no-thinking (effort=none)

- run 6: **74.74** — mountain, whisper, justice, velocity, harmony, shadow, courage

### English · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 6: **72.17** — love, elephant, mountain, ocean, justice, thunder, bicycle

### English · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 6: **77.84** — elephant, mountain, pizza, bicycle, justice, cloud, diamond

### English · x-ai/grok-4.5 · no-thinking (effort=low)

- run 6: **74.90** — apple, freedom, elephant, mountain, joy, water, guitar

### English · google/gemini-3.8-flash · thinking (effort=high)

- run 6: **86.50** — octopus, anvil, grief, lightning, bankruptcy, midnight, vinegar

### English · x-ai/grok-4.6 · no-thinking (effort=low)

- run 6: **80.44** — pencil, ocean, justice, butterfly, thunder, pillow, democracy

### English · x-ai/grok-4.7 · no-thinking (effort=low)

- run 6: **78.36** — river, thought, knife, laughter, desert, second, wool

### English · x-ai/grok-4.5 · thinking (effort=high)

- run 6: **70.94** — tree, love, brick, ocean, thought, knife, joy

### English · meta/muse-wonder · no-thinking (effort=minimal)

- run 6: **74.26** — ocean, thought, freedom, stone, melody, childhood, elephant

### English · x-ai/grok-4.7 · thinking (effort=high)

- run 6: **78.95** — apple, silence, mountain, bicycle, justice, feather, hunger

### English · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 6: **74.53** — ocean, shadow, thunder, cradle, justice, honey, mountain

### 日本語 · x-ai/grok-4.7 · thinking (effort=high)

- run 5: **81.16** — 怒り, 去年, 靴, 砂糖, 岩, 沈黙, 肺

### English · meta/muse-spark-open · no-thinking (effort=low)

- run 6: **79.33** — ocean, pyramid, laughter, thunder, paper, kingdom, feather

### English · x-ai/grok-4.6 · thinking (effort=high)

- run 6: **83.14** — octopus, violin, curiosity, desert, midnight, lighthouse, infinity

### English · meta/muse-spark-1.3 · thinking (effort=high)

- run 6: **77.31** — elephant, apple, grief, freedom, lightning, castle, childhood

### English · meta/muse-glimmer-30b · thinking (effort=high)

- run 6: **79.35** — river, elephant, laughter, candle, freedom, storm, needle

### English · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 6: **76.74** — love, mountain, spoon, silence, child, river, paper

### English · anthropic/claude-fable-5 · thinking (effort=high)

- run 6: **88.66** — justice, volcano, spoon, bacteria, nostalgia, tractor, whisper

### English · meta/muse-spark-open · thinking (effort=high)

- run 6: **85.20** — galaxy, grief, hammer, honey, volcano, symphony, tortoise

### English · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 6: **85.77** — gravity, spoon, jealousy, volcano, algebra, butterfly, democracy

### English · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 6: **87.57** — spoon, democracy, volcano, whisper, kitten, algebra, umbrella

### English · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 6: **87.14** — volcano, spoon, jealousy, giraffe, algebra, sock, thunder

### English · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 6: **87.54** — volcano, justice, spoon, nostalgia, whale, algebra, umbrella

### English · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 6: **85.24** — volcano, melancholy, spoon, democracy, whisper, basement, sparrow

### English · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 6: **80.39** — thunder, harmony, granite, whisper, jungle, ledger, blizzard

### English · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 6: **85.04** — volcano, spoon, jealousy, giraffe, democracy, cheese, violin

### English · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 6: **82.87** — cloud, justice, spoon, giraffe, velvet, laughter, volcano

### English · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 6: **80.13** — thunder, pillow, mountain, violin, cabbage, silence, elbow

### English · meta/muse-wonder · thinking (effort=high)

- run 6: **82.19** — volcano, penguin, democracy, guitar, pillow, banana, umbrella

### English · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 6: **82.14** — mountain, justice, spoon, whale, laughter, rust, hour

### English · sakana/fugu-ultra · no-thinking (effort=high)

- run 6: **84.06** — mountain, violin, justice, mushroom, ocean, engine, pillow

### English · sakana/fugu-ultra · thinking (effort=high)

- run 6: **80.70** — mountain, justice, violin, bread, tiger, laughter, planet

### 日本語 · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 6: **80.80** — 憂鬱, 蜃気楼, 勘定, 珊瑚, 黎明, 嫉妬, 俳句

### English · sakana/fugu-max · no-thinking (effort=high)

- run 6: **85.91** — octopus, guilt, sand, treaty, melody, needle, century

### 日本語 · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 6: **76.94** — 砂漠, 友情, 階段, 雷, 財布, 香り, 祭り

### 日本語 · openai/gpt-5.6-luna · thinking (effort=high)

- run 6: **77.19** — 砂, 鯨, 雷, 鏡, 果実, 裁判, 愛

### 日本語 · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 6: **76.15** — 影, 沈黙, 怒り, 砂, 時計, 夢, 穴

### 日本語 · openai/gpt-5.6-sol · thinking (effort=high)

- run 6: **79.68** — 鉛筆, 嫉妬, 火山, 法律, 祭り, 小麦, 影

### 日本語 · openai/gpt-5.6-terra · thinking (effort=high)

- run 6: **82.76** — 霧, 孤独, 誕生, 嘘, 食欲, 硬貨, 拍手

### English · sakana/fugu-max · thinking (effort=high)

- run 6: **85.45** — whale, zipper, envy, galaxy, soup, democracy, silence

### 日本語 · openai/gpt-6-astra · no-thinking (effort=low)

- run 6: **81.44** — 虹, 祖母, はさみ, 砂糖, 苔, 税金, 約束

### 日本語 · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 6: **84.04** — 豆腐, 雷, 正義, 昨日, はさみ, 嫉妬, 苔

### 日本語 · openai/gpt-6-astra · thinking (effort=high)

- run 6: **77.86** — 砂漠, 嫉妬, 納豆, 歯車, 法律, 毛穴, 幽霊

### 日本語 · google/gemini-3.8-flash · no-thinking (effort=low)

- run 6: **79.16** — 嫉妬, 隕石, 踵, クラゲ, 条約, 稲妻, 味噌

### 日本語 · google/gemini-3.7-flash · no-thinking (effort=low)

- run 6: **85.03** — 羞恥, 彗星, 契約, 苔, 釘, 確率, 爪先

### 日本語 · openai/gpt-6.1-sol · thinking (effort=high)

- run 6: **83.57** — 宇宙, 良心, 豆腐, くしゃみ, 税金, 昨日, 蝶

### 日本語 · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 6: **81.25** — 時間, 正義, 胃袋, 摩擦, 粘土, 幽霊, 行事

### English · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 6: **81.30** — mountain, suitcase, justice, giraffe, laughter, velvet, century

### 日本語 · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 6: **79.65** — 摩擦, 幽霊, 法律, 胃, 雲, 沈黙, 鉄

### 日本語 · google/gemini-3.6-flash · thinking (effort=high)

- run 6: **81.18** — 過去, 嫉妬, 法律, 嘘, 稲妻, 粘土, 静寂

### 日本語 · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 6: **78.89** — 砂漠, 理念, 電子, 約束, 音楽, 偶然, 深淵

### 日本語 · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 6: **82.77** — クラゲ, 雷, 橋, 孤独, 響き, 税金, 文字

### 日本語 · google/gemini-3.5-flash · thinking (effort=high)

- run 6: **76.79** — 砂, 息, 嘘, 釘, 隙間, 義務, 瞬間

### 日本語 · google/gemini-3.7-flash · thinking (effort=high)

- run 6: **85.21** — 嫉妬, 彗星, 剃刀, カメレオン, 句読点, 鼓膜, 関税

### 日本語 · google/gemini-4-argon · no-thinking (effort=low)

- run 6: **83.70** — 嫉妬, 砂利, 分数, くしゃみ, 昨日, 法律, カラス

### 日本語 · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 6: **79.29** — 銀河, 嫉妬, 傘, 苔, 税金, 嘘, 砂糖

### 日本語 · google/gemini-4-neon · no-thinking (effort=low)

- run 6: **81.30** — 矛盾, 納豆, 銀河, まつげ, 提灯, 砂漠, 拍手

### 日本語 · google/gemini-4-argon · thinking (effort=high)

- run 5: unscorable (0 valid) — 

### 日本語 · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 6: **78.33** — 量子, 時間, 愛, 虚空, 記憶, 炎, 沈黙

### 日本語 · google/gemini-4-hydrogen · thinking (effort=high)

- run 6: **79.68** — 鯨, 胡椒, 鋏, 肘, 地震, 暦, 税金

### 日本語 · google/gemini-3.8-flash · thinking (effort=high)

- run 6: **82.94** — クラゲ, 溶岩, あくび, 嫉妬, 税金, 直角, 前日

### 日本語 · x-ai/grok-4.20 · thinking (effort=enabled)

- run 6: **71.75** — 蟻, 夢, 鉄, 塩, 雷, 蜜, 影

### 日本語 · x-ai/grok-4.3 · no-thinking (effort=none)

- run 6: **69.93** — 月, 山, 海, 空, 花, 星, 川

### 日本語 · x-ai/grok-4.3 · thinking (effort=high)

- run 6: **70.95** — 愛, 山, 夢, 鍵, 影, 炎, 雲

### 日本語 · x-ai/grok-4.5 · no-thinking (effort=low)

- run 6: **74.92** — 雲, 椅子, 愛, 石, 音楽, 海, 時間

### 日本語 · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 6: **77.71** — 愛, 机, 火, 猫, 太陽, 鍵, 死

### 日本語 · x-ai/grok-4.5 · thinking (effort=high)

- run 6: **77.62** — 虎, 椅子, 霧, 希望, 包丁, 砂, 音楽

### 日本語 · google/gemini-4-neon · thinking (effort=high)

- run 6: **80.87** — 銀河, 税金, カマキリ, ビスケット, 嫉妬, ミシン, 俳句

### 日本語 · x-ai/grok-4.6 · no-thinking (effort=low)

- run 6: **78.73** — 雲, 釘, 幸福, 塩, 音楽, 蟻, 沈黙

### 日本語 · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 6: **75.70** — 愛, 石, 時間, 蝶, 鍵, 星, 雪

### 日本語 · meta/muse-wonder · no-thinking (effort=minimal)

- run 6: **76.25** — 砂, 悲しみ, 匂い, 約束, 眠気, 鏡, 雨

### 日本語 · x-ai/grok-4.7 · no-thinking (effort=low)

- run 6: **78.91** — 雲, 嫉妬, 椅子, 約束, 塩, 猫, 骨

### 日本語 · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 6: **77.74** — 善意, 沈黙, 影, 飢餓, 夢, 鉄, 歌

### 日本語 · meta/muse-spark-open · thinking (effort=high)

- run 6: **78.59** — 魂, 砂利, 旋律, 飢餓, 笑顔, 洞窟, 約束

### 日本語 · meta/muse-spark-open · no-thinking (effort=low)

- run 6: **76.68** — 宇宙, 慈悲, 戦争, 旋律, 腐敗, 数学, 空白

### 日本語 · x-ai/grok-4.7 · thinking (effort=high)

- run 6: **75.30** — 悲しみ, 岩, 鯨, 雷, 夜, 笛, 味噌

### 日本語 · meta/muse-spark-1.3 · thinking (effort=high)

- run 6: **73.76** — 星, 蝶, 爪, 塩, 鏡, 橋, 雷

### 日本語 · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 6: **75.49** — 雲, 骨, 砂糖, 鏡, 涙, 炎, 舟

### 日本語 · meta/muse-wonder · thinking (effort=high)

- run 6: **80.59** — 砂糖, 蛙, 嫉妬, 深夜, 自転車, 給料, 国境

### 日本語 · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 6: **83.12** — 石, 自由, 悲しみ, 昨日, 雷, 指, 味噌

### 日本語 · anthropic/claude-fable-5 · thinking (effort=high)

- run 6: **78.19** — 石, 愛, 時間, 魚, 音楽, 戦争, 数

### 日本語 · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 6: **76.07** — 石, 音楽, 友情, 時間, 魚, 数学, 夢

### 日本語 · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 6: **81.16** — 火山, 靴下, 約束, 蚊, 沈黙, 鉛筆, 祖母

### 日本語 · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 6: **80.37** — 石, 夢, 鯨, 鋏, 正義, 昨日, 風

### 日本語 · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 6: **80.50** — クジラ, 正義, 鉛筆, 火曜日, トマト, 沈黙, 電車

### 日本語 · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 6: **80.88** — 鯨, 嫉妬, 階段, 郵便, 砂糖, 沈黙, 雷

### 日本語 · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 6: **78.17** — 火山, 靴下, 正義, 蜂蜜, 借金, 鯨, 祖母

### 日本語 · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 6: **79.19** — 時間, 感情, 石炭, 祝日, 電波, 哲学, 朝露

### 日本語 · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 6: **78.71** — 海, 悲しみ, 時計, 手, 味噌, 借金, 鉛

### 日本語 · meta/muse-glimmer-30b · thinking (effort=high)

- run 6: **78.46** — 宇宙, 鼻, 恋, 鉄, 蟻, 静寂, 歌

### 日本語 · sakana/fugu-max · no-thinking (effort=high)

- run 6: **78.14** — 水, 心, 時間, 机, 歌, 虫, 法律

### 日本語 · sakana/fugu-max · thinking (effort=high)

- run 6: **80.55** — 石, 虫, 朝, 数字, 怒り, 法律, 距離

### 日本語 · google/gemini-4-argon · thinking (effort=high)

- run 6: **79.85** — 銀河, 氷山, カメレオン, 醤油, 靴下, 階段, 税金

### English · openai/gpt-5.6-luna · thinking (effort=high)

- run 7: **79.25** — elephant, democracy, volcano, whisper, honey, shadow, childhood

### English · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 7: **79.63** — apple, justice, mountain, whisper, democracy, lantern, ocean

### English · openai/gpt-5.6-sol · thinking (effort=high)

- run 7: **87.88** — elephant, democracy, teaspoon, grief, volcano, alphabet, perfume

### English · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 7: **83.37** — justice, avalanche, lantern, whisper, cactus, kingdom, hunger

### 日本語 · sakana/fugu-ultra · no-thinking (effort=high)

- run 6: **77.73** — 石, 鯨, 椅子, 音楽, 法律, 時間, 怒り

### English · openai/gpt-5.6-terra · thinking (effort=high)

- run 7: **79.98** — stone, justice, infant, forest, music, hunger, machine

### English · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 7: **79.51** — stone, laughter, forest, justice, infant, thunder, needle

### 日本語 · x-ai/grok-4.6 · thinking (effort=high)

- run 6: **77.71** — 雷, 祖母, 砂糖, 戦争, 蝶, 釘, 夢

### English · openai/gpt-6-astra · no-thinking (effort=low)

- run 7: **85.63** — volcano, violin, justice, cabbage, whisper, suitcase, jealousy

### 日本語 · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 6: **80.13** — 石, 鯨, 傘, 雷, 苦味, 眠り, 正義

### English · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 7: **84.38** — glacier, whisper, justice, cactus, velvet, hunger, galaxy

### 日本語 · sakana/fugu-ultra · thinking (effort=high)

- run 6: **73.21** — 石, 鳥, 夢, 戦争, 海, 音楽, 病気

### English · openai/gpt-6-astra · thinking (effort=high)

- run 7: **89.67** — democracy, cinnamon, elbow, galaxy, jealousy, anvil, ballet

### English · openai/gpt-6.1-sol · thinking (effort=high)

- run 7: **89.47** — justice, cactus, velvet, galaxy, jealousy, ankle, arithmetic

### English · google/gemini-3.7-flash · no-thinking (effort=low)

- run 7: **82.19** — envy, thunder, spoon, galaxy, bacteria, honesty, slime

### English · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 7: **88.09** — silence, plasma, grief, origami, glacier, hypocrisy, spatula

### English · google/gemini-3.7-flash · thinking (effort=high)

- run 7: **89.71** — jellyfish, nostalgia, volcano, trampoline, cinnamon, curfew, knuckle

### English · google/gemini-3.8-flash · no-thinking (effort=low)

- run 7: **88.42** — grief, glacier, whale, flute, democracy, mustard, tendon

### English · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 7: **85.69** — silence, fungus, glacier, grief, helium, market, nostalgia

### English · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 7: **84.84** — whisper, brick, democracy, nebula, spoon, melon, silence

### English · google/gemini-3.5-flash · thinking (effort=high)

- run 7: **79.87** — whale, moment, staircase, curiosity, shadow, soup, galaxy

### English · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 7: **88.90** — whisper, mountain, democracy, fungus, nickel, melancholy, telescope

### English · google/gemini-3.6-flash · thinking (effort=high)

- run 7: **87.87** — nostalgia, glacier, octopus, alphabet, bankruptcy, gravity, laughter

### English · google/gemini-4-argon · no-thinking (effort=low)

- run 7: **87.38** — grief, hammer, octopus, algebra, glacier, melody, cinnamon

### English · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 7: **88.00** — jealousy, avalanche, broccoli, octopus, accordion, kidney, century

### 日本語 · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 6: **81.29** — 岩, 鯨, 雷, 嫉妬, 法律, 昨日, 匂い

### English · google/gemini-4-hydrogen · thinking (effort=high)

- run 7: **85.85** — jealousy, octopus, cactus, blizzard, vinegar, chandelier, century

### English · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 7: **72.02** — tree, freedom, laughter, ocean, justice, shadow, whisper

### English · google/gemini-4-neon · no-thinking (effort=low)

- run 7: **90.71** — glacier, sonnet, mosquito, mortgage, cinnamon, zipper, elbow

### English · x-ai/grok-4.20 · thinking (effort=enabled)

- run 7: **72.44** — truth, bread, shadow, victory, river, silence, dream

### English · google/gemini-3.8-flash · thinking (effort=high)

- run 7: **85.14** — frog, galaxy, grief, anvil, debt, lava, midnight

### English · x-ai/grok-4.3 · no-thinking (effort=none)

- run 7: **67.91** — ocean, justice, shadow, mountain, silence, whisper, river

### English · x-ai/grok-4.3 · thinking (effort=high)

- run 7: **66.21** — happiness, mountain, freedom, ocean, justice, dream, tree

### English · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 7: **75.35** — love, sandwich, bicycle, mountain, justice, courage, thunder

### English · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 7: **73.73** — elephant, happiness, mountain, justice, ocean, thunder, diamond

### English · x-ai/grok-4.5 · no-thinking (effort=low)

- run 7: **74.73** — apple, freedom, mountain, thought, shoe, ocean, justice

### English · google/gemini-4-neon · thinking (effort=high)

- run 7: **91.88** — jealousy, pretzel, trombone, jellyfish, currency, volcano, eyelash

### English · x-ai/grok-4.6 · no-thinking (effort=low)

- run 7: **79.37** — mountain, happiness, pencil, democracy, butterfly, symphony, ocean

### English · x-ai/grok-4.5 · thinking (effort=high)

- run 7: **77.68** — tiger, freedom, mountain, joke, clock, poetry, river

### English · meta/muse-wonder · no-thinking (effort=minimal)

- run 7: **78.32** — ocean, chair, happiness, dog, bread, clock, music

### English · x-ai/grok-4.7 · no-thinking (effort=low)

- run 7: **82.13** — river, anger, spoon, childhood, thunder, library, onion

### English · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 7: **73.20** — dream, stone, ocean, music, thunder, childhood, bread

### English · meta/muse-spark-open · thinking (effort=high)

- run 7: **78.19** — freedom, mountain, spoon, symphony, lightning, desert, childhood

### English · meta/muse-spark-open · no-thinking (effort=low)

- run 7: **74.51** — ocean, justice, thunder, pillow, symphony, shadow, mountain

### English · meta/muse-glimmer-30b · thinking (effort=high)

- run 7: **69.68** — mountain, ocean, laughter, dream, stone, child, fire

### English · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 7: **68.48** — mountain, river, child, song, fire, ocean, dream

### English · anthropic/claude-fable-5 · thinking (effort=high)

- run 7: **89.36** — justice, mushroom, anchor, whisper, volcano, nephew, algebra

### English · x-ai/grok-4.7 · thinking (effort=high)

- run 7: **82.97** — whale, grief, ladder, freedom, rice, snow, elbow

### English · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 7: **83.41** — gravity, spoon, democracy, moss, whisper, volcano, jealousy

### English · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 7: **85.88** — cat, democracy, spoon, volcano, melody, shadow, algebra

### English · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 7: **85.69** — umbrella, justice, volcano, whisper, bacteria, pillow, galaxy

### English · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 7: **87.95** — volcano, spoon, jealousy, giraffe, algebra, sandal, thunder

### English · meta/muse-wonder · thinking (effort=high)

- run 7: **88.02** — galaxy, jealousy, spaghetti, violin, glacier, elephant, democracy

### English · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 7: **86.01** — volcano, whisper, spreadsheet, grandmother, ocean, justice, violin

### English · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 7: **89.47** — volcano, spoon, jealousy, giraffe, tax, lullaby, carpet

### English · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 7: **83.34** — thunder, pillow, democracy, gravity, tomato, silence, engine

### English · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 7: **85.66** — violin, glacier, justice, sandwich, nostalgia, hammer, volcano

### English · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 7: **85.35** — kettle, thunder, justice, elbow, walrus, harvest, nostalgia

### English · x-ai/grok-4.6 · thinking (effort=high)

- run 7: **87.31** — giraffe, democracy, mattress, blizzard, pretzel, nostalgia, island

### English · sakana/fugu-max · no-thinking (effort=high)

- run 7: **88.24** — galaxy, nostalgia, bacterium, whisper, anvil, democracy, honey

### English · sakana/fugu-max · thinking (effort=high)

- run 7: **88.20** — doubt, canyon, jellyfish, zipper, fever, melody, truce

### English · sakana/fugu-ultra · thinking (effort=high)

- run 7: **84.03** — mountain, laughter, spoon, justice, hurricane, velvet, galaxy

### English · sakana/fugu-ultra · no-thinking (effort=high)

- run 7: **75.00** — stone, dream, ocean, clock, freedom, bread, thunder

### 日本語 · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 7: **84.32** — 愛情, 偶数, 雲雀, 硫黄, 時計, 記憶, 砂漠

### 日本語 · openai/gpt-5.6-luna · thinking (effort=high)

- run 7: **78.58** — 鯨, 憲法, 砂漠, 硫黄, 葬式, 梯子, 音楽

### English · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 7: **82.71** — ocean, justice, hammer, laughter, planet, pigeon, silk

### 日本語 · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 7: **77.01** — 石, 夢, 祭り, 孤独, 雷, 約束, 匂い

### English · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 7: **79.96** — mountain, spoon, justice, elephant, music, tooth, storm

### 日本語 · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 7: **73.84** — 沈黙, 匂い, 穴, 夢, 砂, 怒り, 影

### 日本語 · openai/gpt-5.6-sol · thinking (effort=high)

- run 7: **81.16** — 赤ん坊, 鉛筆, 砂糖, 砂漠, 雷, 昨日, 嫉妬

### English · google/gemini-4-argon · thinking (effort=high)

- run 7: **88.62** — broccoli, glacier, mortgage, symphony, grief, equation, giraffe

### 日本語 · openai/gpt-6-astra · no-thinking (effort=low)

- run 7: **82.19** — 虹, 後悔, はさみ, 税金, 砂糖, くしゃみ, 永遠

### 日本語 · openai/gpt-5.6-terra · thinking (effort=high)

- run 7: **82.56** — あくび, 砂糖, 雷, 約束, 迷子, 拍手, 秘密

### 日本語 · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 7: **81.61** — 砂漠, 嫉妬, 豆腐, 法律, 釘, 祖先, 音楽

### 日本語 · google/gemini-3.8-flash · no-thinking (effort=low)

- run 7: **81.59** — 彗星, 義務, 苦味, 爪, 沸騰, 踏切, 疑惑

### 日本語 · google/gemini-3.7-flash · no-thinking (effort=low)

- run 7: **83.39** — 友情, 泥, 三角形, 悲鳴, 世紀, 胃袋, 法律

### 日本語 · openai/gpt-6-astra · thinking (effort=high)

- run 7: **82.81** — 砂漠, 嫉妬, 豆腐, 歯車, 昨日, 税金, くしゃみ

### 日本語 · google/gemini-3.6-flash · thinking (effort=high)

- run 7: **81.48** — 嫉妬, 泥, 秒, 内臓, 余韻, 税, 影

### 日本語 · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 7: **78.51** — 時間, 哲学, 正義, 音, 磁気, 微生物, 欲望

### 日本語 · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 7: **74.67** — 重力, 感情, 液体, 法律, 数字, 筋肉, 幽霊

### 日本語 · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 7: **76.62** — 霧, 骨, 嘘, 銭, 歌, 罠, 夢

### 日本語 · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 7: **72.09** — 愛, 霧, 皿, 砂, 音, 夢, 針

### 日本語 · google/gemini-3.5-flash · thinking (effort=high)

- run 7: **78.80** — 疑惑, 砂漠, 釘, 矛盾, 苔, 同盟, 摩擦

### 日本語 · openai/gpt-6.1-sol · thinking (effort=high)

- run 7: **80.41** — 雷, 豆腐, 嫉妬, 法律, 祖先, 靴下, 旋律

### 日本語 · google/gemini-4-argon · no-thinking (effort=low)

- run 7: **82.21** — 磁石, 後悔, キリン, 雷, 法律, 砂糖, 靴下

### 日本語 · google/gemini-3.7-flash · thinking (effort=high)

- run 7: **82.65** — 退屈, 溶岩, ファスナー, クラゲ, 借金, くしゃみ, 残響

### 日本語 · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 7: **79.71** — 嫉妬, 歯車, 雷, 胃, 塩, 選挙, 鯨

### 日本語 · google/gemini-4-neon · no-thinking (effort=low)

- run 7: **83.53** — 嫉妬, 釘, どんぐり, 肘, 罰金, 霧, 豆腐

### 日本語 · google/gemini-4-hydrogen · thinking (effort=high)

- run 7: **81.73** — 醤油, 嫉妬, 肘, 苔, 自転車, 法律, 数字

### 日本語 · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 7: **77.16** — 愛, 時間, 闇, 記憶, 鏡, 境界, 沈黙

### English · meta/muse-spark-1.3 · thinking (effort=high)

- run 7: **81.57** — potato, elephant, lightning, hair, road, hospital, melody

### 日本語 · x-ai/grok-4.20 · thinking (effort=enabled)

- run 7: **74.10** — 愛, 塩, 虎, 塔, 笛, 雲, 墓

### 日本語 · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 7: **78.52** — 愛, 石, 時間, 馬, 塩, 雨, 針

### 日本語 · x-ai/grok-4.3 · no-thinking (effort=none)

- run 7: **75.63** — 山, 海, 時間, 愛, 政府, 夢, 自由

### 日本語 · google/gemini-3.8-flash · thinking (effort=high)

- run 7: **85.45** — ナマコ, 滑車, 賄賂, 退屈, しゃっくり, 括弧, 日食

### 日本語 · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 7: **76.42** — 愛, 机, 象, 塩, 夢, 歌, 壁

### 日本語 · x-ai/grok-4.5 · no-thinking (effort=low)

- run 7: **78.25** — 象, 針, 涙, 壁, 風, 餅, 星

### 日本語 · x-ai/grok-4.3 · thinking (effort=high)

- run 7: **77.63** — 幸福, 山, 時間, 自由, 石, 夢, 義務

### 日本語 · x-ai/grok-4.6 · no-thinking (effort=low)

- run 7: **77.39** — 塩, 夢, 猫, 法律, 雲, 椅子, 戦争

### 日本語 · x-ai/grok-4.7 · no-thinking (effort=low)

- run 7: **79.99** — 空, 怒り, 椅子, 時間, 魚, 法律, 塩

### 日本語 · x-ai/grok-4.5 · thinking (effort=high)

- run 7: **76.20** — 空, 愛, 石, 音楽, 虎, 氷, 自由

### 日本語 · meta/muse-wonder · no-thinking (effort=minimal)

- run 7: **81.68** — 石, 魚, 悲しみ, 自由, 雷, 昨日, 赤

### 日本語 · google/gemini-4-neon · thinking (effort=high)

- run 7: **79.50** — 選挙, 嫉妬, かかと, サボテン, 日食, 餃子, 洞窟

### 日本語 · google/gemini-4-argon · thinking (effort=high)

- run 7: **82.60** — 豆腐, 銀河, 年金, 鯨, 嫉妬, 靴下, 奇数

### 日本語 · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 7: **79.91** — 希望, 鉄, 子供, 森, 音楽, 時間, 匂い

### 日本語 · meta/muse-spark-open · thinking (effort=high)

- run 7: **76.49** — 宇宙, 憎悪, 椅子, 歌, 記憶, 影, 自由

### 日本語 · meta/muse-spark-open · no-thinking (effort=low)

- run 7: **76.50** — 宇宙, 針, 感情, 法律, 砂漠, 旋律, 幽霊

### 日本語 · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 7: **75.72** — 山, 海, 涙, 歌, 火, 風, 子供

### 日本語 · x-ai/grok-4.6 · thinking (effort=high)

- run 7: **80.81** — 石, 蝶, 悲しみ, 正午, 酢, 虹, 船

### 日本語 · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 7: **76.13** — 石, 愛, 時間, 犬, 音楽, 海, 自由

### 日本語 · anthropic/claude-fable-5 · thinking (effort=high)

- run 7: **77.98** — 石, 犬, 米, 椅子, 音楽, 時間, 愛

### 日本語 · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 7: **77.59** — 石, 夢, 蜂, 法律, 音楽, 氷, 祖母

### 日本語 · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 7: **85.05** — 石, 正義, 蜂, 悲しみ, 昨日, 肘, 鍵

### 日本語 · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 7: **78.98** — 火山, 靴下, 約束, 蜂蜜, 数学, くしゃみ, 銀河

### 日本語 · x-ai/grok-4.7 · thinking (effort=high)

- run 7: **82.70** — 雲, 恐怖, 箸, 蟻, 先週, 約束, 歌

### 日本語 · meta/muse-glimmer-30b · thinking (effort=high)

- run 7: **75.13** — 星, 石, 愛, 時間, 花, 雨, 声

### 日本語 · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 7: **82.98** — 鯨, 希望, 消しゴム, 火曜日, トマト, 裁判, 雷

### 日本語 · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 7: **79.88** — 鯨, 正義, 靴下, 雷, 煎餅, 記憶, 橋

### 日本語 · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 7: **77.96** — 時間, 感情, 石炭, 祭り, 電圧, 空腹, 歯科

### 日本語 · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 7: **79.62** — 鉛筆, 嫉妬, 雷, 味噌, 膝, 火曜日, 祖母

### 日本語 · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 7: **78.56** — 海, 借金, 眠り, 味噌, 言葉, 時間, 影

### 日本語 · sakana/fugu-max · thinking (effort=high)

- run 7: **78.17** — 石, 夢, 法律, 鳥, 時間, 嘘, 腕

### 日本語 · sakana/fugu-max · no-thinking (effort=high)

- run 7: **78.76** — 水, 心, 蟻, 穴, 歌, 過去, 鉄

### 日本語 · meta/muse-spark-1.3 · thinking (effort=high)

- run 7: **79.26** — 時間, 怒り, 鉄, 鯨, 椅子, 雪, 匂い

### English · openai/gpt-5.6-luna · thinking (effort=high)

- run 8: **78.05** — democracy, elephant, spoon, thunder, childhood, honey, forest

### English · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 8: **81.01** — volcano, whisper, democracy, squirrel, happiness, hammer, ocean

### English · openai/gpt-5.6-sol · thinking (effort=high)

- run 8: **88.51** — avalanche, biscuit, courage, dolphin, elbow, factory, lullaby

### English · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 8: **82.18** — justice, banana, thunder, carpet, child, memory, island

### English · openai/gpt-5.6-terra · thinking (effort=high)

- run 8: **77.68** — apple, mountain, laughter, justice, shadow, river, hammer

### English · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 8: **79.87** — mountain, whisper, justice, butterfly, clock, soup, child

### 日本語 · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 7: **79.20** — 石, 蝶, 嫉妬, 法律, 雷, 鼻, 音楽

### 日本語 · meta/muse-wonder · thinking (effort=high)

- run 7: **81.34** — 蟻, 嫉妬, 未来, 半分, 葬式, 台風, 野球

### 日本語 · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 7: **79.74** — 石, 鯨, 嫉妬, 雷, 法律, 匂い, 踊り

### English · openai/gpt-6-astra · no-thinking (effort=low)

- run 8: **88.14** — democracy, mushroom, lullaby, ankle, galaxy, velvet, jealousy

### 日本語 · sakana/fugu-ultra · no-thinking (effort=high)

- run 7: **80.74** — 悲しみ, 法律, 過去, 椅子, 虫, 水, 嘘

### English · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 8: **87.94** — glacier, jealousy, violin, democracy, mushroom, thunder, orphan

### English · openai/gpt-6.1-sol · thinking (effort=high)

- run 8: **87.20** — democracy, sneeze, velvet, galaxy, jealousy, spoon, tadpole

### 日本語 · sakana/fugu-ultra · thinking (effort=high)

- run 7: **77.54** — 砂糖, 法律, 雷, 椅子, 猫, 夢, 墓

### English · openai/gpt-6-astra · thinking (effort=high)

- run 8: **87.20** — justice, jellyfish, velvet, thunder, hinge, memory, canyon

### English · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 8: **88.82** — enthusiasm, granite, symphony, fungus, polygon, nostalgia, bureaucracy

### English · google/gemini-3.7-flash · no-thinking (effort=low)

- run 8: **88.14** — drought, laughter, fork, justice, alligator, triangle, perfume

### English · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 8: **85.46** — grief, iron, algae, whisper, triangle, concept, saliva

### English · google/gemini-3.8-flash · no-thinking (effort=low)

- run 8: **83.70** — whale, jealousy, volcano, scissors, saliva, treason, rainbow

### English · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 8: **83.36** — whisper, brick, solitude, banana, velocity, orchestra, horizon

### English · google/gemini-3.5-flash · thinking (effort=high)

- run 8: **81.22** — gravity, snail, nostalgia, volcano, spoon, symmetry, rainbow

### English · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 8: **81.86** — justice, spoon, glacier, bacteria, shadow, velvet, tide

### English · google/gemini-4-argon · no-thinking (effort=low)

- run 8: **85.82** — elephant, justice, glacier, toaster, melody, grief, pebble

### English · google/gemini-3.6-flash · thinking (effort=high)

- run 8: **91.12** — nostalgia, walrus, spatula, kidney, tornado, bankruptcy, labyrinth

### English · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 8: **85.66** — grief, comet, octopus, vinegar, blizzard, lighthouse, kidney

### English · google/gemini-3.7-flash · thinking (effort=high)

- run 8: **89.67** — octopus, comet, nostalgia, anvil, echo, bankruptcy, clay

### English · google/gemini-4-hydrogen · thinking (effort=high)

- run 8: **86.03** — jealousy, mosquito, cactus, eyelid, vinegar, umbrella, century

### English · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 8: **69.28** — love, mountain, justice, whisper, ocean, freedom, shadow

### English · google/gemini-4-neon · no-thinking (effort=low)

- run 8: **89.51** — forgiveness, octopus, cinnamon, glacier, hammock, eyelash, trumpet

### English · google/gemini-3.8-flash · thinking (effort=high)

- run 8: **91.18** — earthworm, lightning, boredom, anvil, syllable, syrup, citizenship

### English · x-ai/grok-4.3 · thinking (effort=high)

- run 8: **77.19** — pencil, love, storm, wisdom, guitar, silence, forest

### English · x-ai/grok-4.3 · no-thinking (effort=none)

- run 8: **78.58** — river, shadow, harmony, whisper, anchor, velocity, crystal

### English · x-ai/grok-4.20 · thinking (effort=enabled)

- run 8: **80.35** — happiness, volcano, democracy, elephant, poetry, thunder, crystal

### English · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 8: **71.73** — love, mountain, elephant, justice, bicycle, ocean, fire

### English · google/gemini-4-neon · thinking (effort=high)

- run 8: **93.19** — jealousy, pretzel, mosquito, trombone, currency, asteroid, cactus

### English · x-ai/grok-4.5 · no-thinking (effort=low)

- run 8: **73.92** — tree, love, hammer, ocean, idea, chair, thunder

### English · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 8: **80.79** — happiness, bicycle, eagle, chocolate, poetry, memory, thunder

### English · x-ai/grok-4.6 · no-thinking (effort=low)

- run 8: **84.90** — justice, octopus, thunder, silk, canyon, hunger, needle

### English · x-ai/grok-4.7 · thinking (effort=high)

- run 8: **80.02** — stone, freedom, elephant, whisper, clock, soup, anger

### English · x-ai/grok-4.5 · thinking (effort=high)

- run 8: **84.19** — elephant, philosophy, screwdriver, jealousy, waterfall, silence, marriage

### English · meta/muse-wonder · no-thinking (effort=minimal)

- run 8: **78.06** — stone, laughter, ocean, clock, butterfly, freedom, bread

### English · x-ai/grok-4.7 · no-thinking (effort=low)

- run 8: **76.32** — bread, anger, minute, wolf, hammer, rain, peace

### English · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 8: **77.12** — thunder, pillow, justice, ocean, music, hunger, shadow

### English · meta/muse-spark-open · no-thinking (effort=low)

- run 8: **76.28** — ocean, thunder, pencil, laughter, mountain, shadow, recipe

### English · meta/muse-glimmer-30b · thinking (effort=high)

- run 8: **71.60** — mountain, river, cat, leaf, fire, bread, love

### English · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 8: **71.09** — mountain, river, silence, love, child, stone, music

### English · anthropic/claude-fable-5 · thinking (effort=high)

- run 8: **86.59** — justice, mushroom, anchor, whisper, volcano, grief, scissors

### English · meta/muse-spark-open · thinking (effort=high)

- run 8: **83.42** — galaxy, symphony, volcano, kindness, pillow, octopus, cathedral

### English · meta/muse-wonder · thinking (effort=high)

- run 8: **88.32** — galaxy, sock, honesty, cheese, glacier, elbow, democracy

### English · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 8: **86.05** — cat, democracy, spoon, volcano, sadness, algebra, whisper

### English · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 8: **85.22** — gravity, spoon, jealousy, volcano, whisper, algebra, jellyfish

### English · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 8: **84.90** — cat, spoon, justice, volcano, whisper, algebra, bread

### English · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 8: **87.14** — volcano, spoon, jealousy, giraffe, algebra, sock, thunder

### English · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 8: **86.15** — volcano, whisper, calculator, grief, spoon, democracy, butterfly

### English · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 8: **86.55** — volcano, whisper, calculator, justice, spoon, nostalgia, elephant

### English · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 8: **86.16** — thunder, violin, silence, glacier, recipe, vaccine, harbor

### English · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 8: **85.87** — volcano, spoon, jealousy, giraffe, tuxedo, sneeze, democracy

### English · x-ai/grok-4.6 · thinking (effort=high)

- run 8: **83.78** — whale, cactus, hammer, grief, decade, cheese, illusion

### English · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 8: **81.39** — thunder, sandwich, justice, elephant, hammer, lullaby, elbow

### English · sakana/fugu-max · no-thinking (effort=high)

- run 8: **88.87** — grief, knuckle, comet, riddle, vinegar, treaty, moss

### English · sakana/fugu-ultra · no-thinking (effort=high)

- run 8: **79.42** — stone, laughter, ocean, justice, feather, hunger, clock

### English · sakana/fugu-max · thinking (effort=high)

- run 8: **88.47** — grief, moss, blizzard, chimney, treaty, fraction, marrow

### English · sakana/fugu-ultra · thinking (effort=high)

- run 8: **78.93** — elephant, mountain, laughter, needle, ocean, bread, justice

### 日本語 · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 8: **77.91** — 宇宙, 味覚, 約束, 微生物, 旋律, 砂漠, 蝶

### English · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 8: **78.74** — justice, hammer, elephant, ocean, laughter, century, dust

### 日本語 · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 8: **77.51** — 砂漠, 友情, 時計, 雷, 夢, 階段, 沈黙

### 日本語 · openai/gpt-5.6-sol · thinking (effort=high)

- run 8: **79.56** — 鉛筆, 鯨, 虹, 友情, 祭り, 眠気, 法律

### 日本語 · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 8: **74.85** — 愛, 死, 石, 水, 音, 匂い, 夢

### 日本語 · openai/gpt-5.6-luna · thinking (effort=high)

- run 8: **76.12** — 愛, 鯨, 砂漠, 味噌, 時計, 雷, 植物

### 日本語 · openai/gpt-5.6-terra · thinking (effort=high)

- run 8: **78.69** — あくび, 借金, 匂い, 孤独, 雷, 迷子, 沈黙

### 日本語 · openai/gpt-6-astra · no-thinking (effort=low)

- run 8: **83.47** — 憧れ, 雷, 豆腐, 掟, 砂漠, 拍手, 祖母

### English · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 8: **81.04** — mountain, justice, spoon, elephant, rust, century, music

### English · meta/muse-spark-1.3 · thinking (effort=high)

- run 8: **80.39** — laughter, volcano, pillow, eternity, elephant, symphony, ankle

### 日本語 · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 8: **80.57** — 虹, 納豆, 正義, 眠気, 金槌, 砂漠, 旋律

### 日本語 · google/gemini-3.8-flash · no-thinking (effort=low)

- run 8: **80.82** — クジラ, 嫉妬, 砂利, 祝日, 湯気, 針金, 奥行き

### 日本語 · openai/gpt-6-astra · thinking (effort=high)

- run 8: **79.58** — 砂漠, 嫉妬, 豆腐, 旋律, 税金, 毛布, くしゃみ

### 日本語 · google/gemini-3.7-flash · no-thinking (effort=low)

- run 8: **83.41** — 嫉妬, 釘, 苔, 雷, 義務, あくび, 酢

### 日本語 · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 8: **79.39** — 時間, 正義, 沈黙, 重力, 冗談, 内臓, 液体

### 日本語 · openai/gpt-6.1-sol · thinking (effort=high)

- run 8: **80.83** — 銀河, 嫉妬, 豆腐, 靴下, 法律, 永遠, くしゃみ

### 日本語 · google/gemini-3.7-flash · thinking (effort=high)

- run 8: **81.52** — 嫉妬, 銀河, 歯車, 杉, 憲法, 砂糖, 踵

### English · google/gemini-4-argon · thinking (effort=high)

- run 8: **89.47** — volcano, octopus, trombone, jealousy, algebra, pretzel, democracy

### 日本語 · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 8: **73.99** — 重力, 感情, 液体, 権利, 時間, 細菌, 衣服

### 日本語 · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 8: **78.57** — 砂漠, 義務, 電子, 音楽, 沈黙, 概念, 無限

### 日本語 · google/gemini-4-argon · no-thinking (effort=low)

- run 8: **79.62** — 鉛筆, 嫉妬, 雷, 納豆, クジラ, 紫, 明日

### 日本語 · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 8: **77.34** — 蜘蛛, 鉄, 夢, 傘, 潮, 嘘, 音楽

### 日本語 · google/gemini-3.6-flash · thinking (effort=high)

- run 8: **81.16** — 未明, 嫉妬, 稲妻, 畳, 爪, 傾斜, 悪臭

### 日本語 · google/gemini-3.5-flash · thinking (effort=high)

- run 8: **76.70** — 夢, 岩, 義務, 影, 鍵, 嘘, 春

### 日本語 · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 8: **77.82** — 氷河, 矛盾, 歯車, サボテン, 蜂蜜, 蜃気楼, 選挙

### 日本語 · google/gemini-4-neon · no-thinking (effort=low)

- run 8: **80.33** — 嫉妬, 醤油, 歯車, 吹雪, 税金, 肘, クラゲ

### 日本語 · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 8: **75.66** — 愛, 影, 時間, 沈黙, 記憶, 境界, 風

### 日本語 · google/gemini-4-hydrogen · thinking (effort=high)

- run 8: **83.19** — 銀河, 税金, 嫉妬, くしゃみ, 靴下, サボテン, 括弧

### 日本語 · x-ai/grok-4.20 · thinking (effort=enabled)

- run 8: **73.57** — 夢, 石, 蝶, 雷, 鏡, 鍵, 森

### 日本語 · x-ai/grok-4.3 · thinking (effort=high)

- run 8: **73.74** — 愛, 石, 夢, 風, 血, 星, 声

### 日本語 · x-ai/grok-4.3 · no-thinking (effort=none)

- run 8: **78.97** — 山脈, 宇宙, 憂鬱, 歯車, 虹, 瞬き, 法廷

### 日本語 · google/gemini-3.8-flash · thinking (effort=high)

- run 8: **82.41** — 肋骨, 雷, 関税, 退屈, 絨毯, 誤字, 酸味

### 日本語 · x-ai/grok-4.5 · thinking (effort=high)

- run 8: **75.99** — 空, 愛, 石, 猫, 音楽, 水, 夢

### 日本語 · x-ai/grok-4.5 · no-thinking (effort=low)

- run 8: **78.49** — りんご, 法律, 蝶, 電車, 沈黙, 砂糖, 椅子

### 日本語 · x-ai/grok-4.6 · no-thinking (effort=low)

- run 8: **77.38** — 雲, 靴, 正義, 塩, 夢, 橋, 怒り

### 日本語 · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 8: **76.54** — 愛, 椅子, 雷, 象, 塩, 針, 鏡

### 日本語 · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 8: **77.80** — 愛, 石, 象, 時間, 塩, 戦争, 光

### 日本語 · google/gemini-4-neon · thinking (effort=high)

- run 8: **80.14** — 税金, 納豆, クラゲ, サボテン, 彗星, ミシン, くるぶし

### 日本語 · meta/muse-wonder · no-thinking (effort=minimal)

- run 8: **75.67** — 石, 喜び, 音, 香り, 法律, 夢, 炎

### 日本語 · x-ai/grok-4.7 · no-thinking (effort=low)

- run 8: **78.79** — 星, 悲しみ, 塩, 骨, 靴, 猫, 約束

### 日本語 · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 8: **80.40** — 時間, 石, 愛, 鉄, 雲, 声, 汗

### 日本語 · meta/muse-spark-open · thinking (effort=high)

- run 8: **78.25** — 宇宙, 祈り, 納豆, 釘, 旋律, 砂漠, 蝶

### 日本語 · meta/muse-spark-open · no-thinking (effort=low)

- run 8: **78.41** — 意識, 石, 旋律, 飢餓, 雷, 影, 針

### 日本語 · meta/muse-wonder · thinking (effort=high)

- run 8: **77.81** — 砂, 鯨, 桜, 机, 悲しみ, 未来, 雷

### 日本語 · x-ai/grok-4.6 · thinking (effort=high)

- run 8: **78.19** — 雲, 蟻, 包丁, 悲しみ, 未来, 国境, 香り

### 日本語 · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 8: **79.16** — 愛, 山, 砂糖, 貝, 鏡, 雨, 火

### 日本語 · meta/muse-glimmer-30b · thinking (effort=high)

- run 8: **77.87** — 象, 鍵, 塩, 星, 嘘, 涙, 言葉

### 日本語 · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 8: **80.16** — 石, 猫, 喜び, 時間, 雷, 味噌, 自由

### 日本語 · anthropic/claude-fable-5 · thinking (effort=high)

- run 8: **78.53** — 石, 愛, 時間, 犬, 音楽, 山, 数

### 日本語 · meta/muse-spark-1.3 · thinking (effort=high)

- run 8: **74.02** — 夢, 爪, 塩, 雷, 蝶, 鏡, 砂漠

### 日本語 · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 8: **76.58** — 石, 夢, 電車, 蜂蜜, 法律, 祖母, 地震

### 日本語 · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 8: **79.05** — 蟻, 火山, 借金, ピアノ, 睡眠, 雷, 靴下

### 日本語 · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 8: **81.82** — クジラ, 郵便, 嫉妬, 砂漠, 鉛筆, 祝日, 雷

### 日本語 · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 8: **77.12** — 鯨, 正義, 消しゴム, 夕焼け, 将棋, 悲しみ, トマト

### 日本語 · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 8: **80.53** — 愛, 雲, 数字, 鉄道, 深海, 祭り, 会計

### 日本語 · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 8: **79.21** — 火山, 靴下, 嫉妬, 蜂蜜, 法律, 鯨, 祖母

### 日本語 · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 8: **79.35** — 時間, 石, 喜び, 海, 手紙, 病, 影

### 日本語 · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 8: **83.03** — 石, 正義, 蜂, 昨日, 笑い, 砂糖, 雷

### 日本語 · sakana/fugu-max · no-thinking (effort=high)

- run 8: **79.72** — 水, 愛, 石, 声, 時, 穴, 猫

### 日本語 · sakana/fugu-max · thinking (effort=high)

- run 8: **80.29** — 雷, 膝, 嘘, 過去, 税金, 蜂蜜, 歌

### 日本語 · x-ai/grok-4.7 · thinking (effort=high)

- run 8: **84.64** — 鯨, 鉄, 喜び, 去年, 結婚, 質問, 影

### English · openai/gpt-5.6-luna · thinking (effort=high)

- run 9: **79.70** — elephant, bread, hammer, rainbow, library, freedom, hunger

### English · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 9: **80.06** — apple, freedom, mountain, whisper, democracy, lantern, jealousy

### English · openai/gpt-5.6-sol · thinking (effort=high)

- run 9: **88.34** — democracy, spoon, glacier, perfume, kangaroo, brick, melody

### English · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 9: **86.66** — justice, volcano, lullaby, spoon, jealousy, forest, calendar

### English · openai/gpt-5.6-terra · thinking (effort=high)

- run 9: **79.21** — mountain, whisper, justice, spoon, child, rain, memory

### English · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 9: **75.61** — river, silence, bread, justice, infant, mountain, laughter

### 日本語 · sakana/fugu-ultra · thinking (effort=high)

- run 8: **78.01** — 石, 魚, 米, 雲, 愛, 税, 祭

### 日本語 · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 8: **77.48** — 椅子, 嫉妬, 雷, 魚, 法律, 匂い, 穴

### English · openai/gpt-6-astra · thinking (effort=high)

- run 9: **88.75** — justice, mosquito, velvet, galaxy, laughter, suitcase, arithmetic

### 日本語 · sakana/fugu-ultra · no-thinking (effort=high)

- run 8: **78.98** — 砂, 夢, 胃, 法律, 鯨, 音, 南

### English · openai/gpt-6-astra · no-thinking (effort=low)

- run 9: **88.61** — avalanche, violin, justice, mosquito, nostalgia, galaxy, spoon

### English · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 9: **87.19** — glacier, justice, melody, cabbage, elbow, galaxy, grief

### English · google/gemini-3.8-flash · no-thinking (effort=low)

- run 9: **86.76** — octopus, guilt, anvil, custard, monarchy, elbow, silk

### English · google/gemini-3.7-flash · no-thinking (effort=low)

- run 9: **83.57** — justice, glacier, spider, soup, elbow, hammer, whisper

### English · openai/gpt-6.1-sol · thinking (effort=high)

- run 9: **88.11** — galaxy, jealousy, cabbage, hammer, ballet, justice, volcano

### English · google/gemini-3.7-flash · thinking (effort=high)

- run 9: **88.97** — octopus, jealousy, glacier, zipper, democracy, echo, mustard

### English · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 9: **81.07** — water, justice, leopard, triangle, grief, stomach, oxygen

### English · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 9: **88.67** — grief, iron, velocity, eyelash, syrup, whisper, democracy

### English · google/gemini-3.5-flash · thinking (effort=high)

- run 9: **88.24** — gossip, beetle, helium, canyon, liver, shadow, symmetry

### English · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 9: **84.64** — whisper, tractor, melancholy, brick, symphony, velvet, algorithm

### English · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 9: **83.42** — grief, lightning, jellyfish, scissors, mystery, brick, fur

### English · google/gemini-3.6-flash · thinking (effort=high)

- run 9: **91.65** — galaxy, spleen, anvil, nostalgia, bankruptcy, cactus, syllable

### 日本語 · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 8: **79.70** — 小石, 雨, 雀, 鉛筆, 嫉妬, 香り, 時間

### English · google/gemini-4-argon · no-thinking (effort=low)

- run 9: **82.95** — elephant, truth, glacier, melody, button, shadow, oxygen

### English · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 9: **82.05** — mountain, jealousy, cactus, umbrella, century, honey, blizzard

### English · google/gemini-4-hydrogen · thinking (effort=high)

- run 9: **84.93** — jealousy, octopus, scissors, vinegar, century, eyebrow, democracy

### English · google/gemini-4-neon · no-thinking (effort=low)

- run 9: **88.53** — jealousy, garlic, eclipse, elbow, stapler, octopus, century

### English · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 9: **69.28** — love, mountain, freedom, whisper, ocean, justice, shadow

### English · google/gemini-3.8-flash · thinking (effort=high)

- run 9: **88.85** — comet, grief, moss, zipper, midnight, kidney, alphabet

### English · x-ai/grok-4.20 · thinking (effort=enabled)

- run 9: **76.89** — courage, desert, melody, diamond, silence, victory, ocean

### English · google/gemini-4-neon · thinking (effort=high)

- run 9: **89.15** — giraffe, democracy, stapler, lasagna, sonnet, glacier, velvet

### English · x-ai/grok-4.3 · no-thinking (effort=none)

- run 9: **72.41** — apple, river, shadow, melody, mountain, laughter, thunder

### English · x-ai/grok-4.3 · thinking (effort=high)

- run 9: **74.81** — happiness, mountain, book, justice, river, chair, courage

### English · x-ai/grok-4.5 · no-thinking (effort=low)

- run 9: **65.99** — tree, love, car, water, thought, bird, house

### English · x-ai/grok-4.5 · thinking (effort=high)

- run 9: **80.80** — elephant, freedom, volcano, sandwich, guitar, shadow, justice

### English · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 9: **80.80** — elephant, bicycle, cloud, volcano, freedom, galaxy, bread

### English · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 9: **78.16** — banana, chair, elephant, sun, book, sword, cloud

### English · x-ai/grok-4.6 · no-thinking (effort=low)

- run 9: **78.24** — apple, justice, ocean, music, elephant, brick, cloud

### English · x-ai/grok-4.7 · no-thinking (effort=low)

- run 9: **79.21** — sand, music, tooth, winter, boat, mercy, spider

### English · meta/muse-wonder · no-thinking (effort=minimal)

- run 9: **79.97** — apple, democracy, ocean, hammer, music, childhood, sand

### English · meta/muse-spark-1.3 · thinking (effort=high)

- run 9: **77.13** — elephant, apple, ocean, stone, chair, shirt, childhood

### English · x-ai/grok-4.7 · thinking (effort=high)

- run 9: **82.25** — sand, envy, hawk, law, elbow, soup, dawn

### English · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 9: **73.33** — time, stone, dream, music, hunger, justice, cloud

### English · meta/muse-spark-open · no-thinking (effort=low)

- run 9: **80.44** — ocean, thunder, kindness, chair, memory, symphony, wilderness

### English · google/gemini-4-argon · thinking (effort=high)

- run 9: **91.82** — algebra, grief, saxophone, cinnamon, jellyfish, wrench, asteroid

### English · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 9: **72.00** — mountain, ocean, baby, laughter, darkness, paper, dream

### English · meta/muse-glimmer-30b · thinking (effort=high)

- run 9: **70.47** — mountain, love, child, bread, silence, dream, river

### English · anthropic/claude-fable-5 · thinking (effort=high)

- run 9: **87.30** — volcano, whisper, spoon, jealousy, algebra, mushroom, tractor

### English · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 9: **86.91** — justice, volcano, spoon, nostalgia, bacteria, jazz, umbrella

### English · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 9: **88.73** — spoon, galaxy, democracy, whisper, fungus, algebra, grief

### English · meta/muse-spark-open · thinking (effort=high)

- run 9: **83.79** — galaxy, elephant, refrigerator, justice, volcano, symphony, umbrella

### English · x-ai/grok-4.6 · thinking (effort=high)

- run 9: **77.37** — happiness, ocean, fork, liberty, spider, rain, cake

### English · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 9: **87.14** — volcano, spoon, jealousy, giraffe, algebra, sock, thunder

### English · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 9: **83.97** — whale, cactus, trumpet, democracy, pillow, vinegar, volcano

### English · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 9: **87.54** — volcano, justice, spoon, nostalgia, whale, algebra, umbrella

### English · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 9: **88.97** — volcano, spoon, jealousy, giraffe, algebra, lullaby, tuxedo

### English · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 9: **86.68** — violin, glacier, justice, spoon, nostalgia, volcano, tax

### English · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 9: **87.31** — thunder, violin, honesty, glacier, pancake, orbit, lullaby

### English · meta/muse-wonder · thinking (effort=high)

- run 9: **85.34** — galaxy, dinosaur, yogurt, cactus, bride, thunderstorm, envy

### English · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 9: **80.95** — thunder, bread, penguin, elbow, silence, violin, mountain

### English · sakana/fugu-max · no-thinking (effort=high)

- run 9: **85.62** — justice, glacier, whisper, octopus, porcelain, dusk, hunger

### English · sakana/fugu-max · thinking (effort=high)

- run 9: **84.96** — galaxy, soup, betrayal, elbow, lightning, velvet, fungus

### English · sakana/fugu-ultra · thinking (effort=high)

- run 9: **79.55** — mountain, music, justice, apple, clock, ocean, feather

### 日本語 · openai/gpt-5.6-luna · no-thinking (effort=none)

- run 9: **81.28** — 蜃気楼, 憎悪, 素粒子, 祭壇, 余白, 発酵, 羅針盤

### English · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 9: **79.16** — justice, elephant, thunder, spoon, century, rhythm, mountain

### 日本語 · openai/gpt-5.6-sol · no-thinking (effort=none)

- run 9: **78.89** — 宇宙, 沈黙, 友情, 砂糖, 雷, 椅子, 夢

### English · sakana/fugu-ultra · no-thinking (effort=high)

- run 9: **86.04** — mountain, violin, justice, banana, hurricane, memory, carpet

### English · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 9: **81.89** — justice, hammer, ocean, giraffe, melody, dust, hunger

### 日本語 · openai/gpt-5.6-terra · no-thinking (effort=none)

- run 9: **77.12** — 希望, 石, 笑顔, 闇, 雨, 沈黙, 鳥

### 日本語 · openai/gpt-5.6-terra · thinking (effort=high)

- run 9: **79.04** — 砂, 靴, 祖母, 苔, 沈黙, 香り, 飢え

### 日本語 · openai/gpt-5.6-sol · thinking (effort=high)

- run 9: **80.51** — 靴, 鯨, 友情, 砂漠, 選挙, 昨日, 雷

### 日本語 · openai/gpt-6-astra · no-thinking (effort=low)

- run 9: **84.82** — 虹, 後悔, 枕, 税金, 苔, 迷路, 拍手

### 日本語 · openai/gpt-5.6-luna · thinking (effort=high)

- run 9: **74.71** — 宇宙, 鯨, 砂漠, 鏡, 蜂蜜, 音楽, 将棋

### 日本語 · openai/gpt-6.1-sol · no-thinking (effort=low)

- run 9: **81.23** — 雷, 嫉妬, 豆腐, 法律, まつげ, 砂漠, 歯車

### 日本語 · google/gemini-3.8-flash · no-thinking (effort=low)

- run 9: **80.28** — 情熱, 砂漠, 分数, 鯨, 旋律, 胃袋, 秒

### 日本語 · openai/gpt-6-astra · thinking (effort=high)

- run 9: **78.53** — 虹, 豆腐, 嫉妬, 税金, 靴下, 方言, 蜘蛛

### 日本語 · google/gemini-3.7-flash · no-thinking (effort=low)

- run 9: **84.66** — くじら, 悔しさ, 雷, 箪笥, 義務, 隙間, 一昨日

### 日本語 · google/gemini-3.6-flash · no-thinking (effort=minimal)

- run 9: **77.21** — 時間, 欲望, 空気, 権利, 結晶, 錯覚, 沈黙

### 日本語 · google/gemini-3.6-flash · thinking (effort=high)

- run 9: **81.15** — 嫉妬, 稲妻, 鋏, 苔, 税金, 穴, 暗号

### 日本語 · google/gemini-3.7-flash · thinking (effort=high)

- run 9: **80.23** — 郷愁, 釘, 刹那, クラゲ, 矛盾, 負債, 彗星

### 日本語 · google/gemini-3.5-flash · no-thinking (effort=minimal)

- run 9: **74.90** — 重力, 感情, 液体, 憲法, 微生物, 記憶, 金属

### 日本語 · google/gemini-3.5-flash-lite · no-thinking (effort=minimal)

- run 9: **74.52** — 概念, 砂, 愛, 雲, 鍵, 音, 嘘

### 日本語 · openai/gpt-6.1-sol · thinking (effort=high)

- run 9: **78.71** — 豆腐, 稲妻, 嫉妬, 選挙, 歯車, 睡眠, 銀河

### 日本語 · google/gemini-3.5-flash · thinking (effort=high)

- run 9: **78.27** — 義務, 静寂, 泥, 瞬間, 獣, 鍵, 匂い

### 日本語 · google/gemini-3.5-flash-lite · thinking (effort=high)

- run 9: **76.51** — 未来, 蟻, 岩, 恐怖, 鏡, 家族, 音

### 日本語 · google/gemini-4-argon · no-thinking (effort=low)

- run 9: **83.76** — 嫉妬, 銀河, 靴下, 奇数, きのこ, 雷, 法律

### 日本語 · google/gemini-4-hydrogen · no-thinking (effort=low)

- run 9: **80.22** — 鯨, 嫉妬, 鍵, 雷, 税金, 苔, 塩

### 日本語 · google/gemini-4-neon · no-thinking (effort=low)

- run 9: **80.37** — 嫉妬, 釘, 鯨, 豆腐, 雷, 深夜, 肘

### 日本語 · google/gemini-4-hydrogen · thinking (effort=high)

- run 9: **78.76** — 銀河, クラゲ, 税金, 哀愁, 靴下, まばたき, 砂漠

### 日本語 · x-ai/grok-4.20 · no-thinking (effort=disabled)

- run 9: **74.61** — 雲, 記憶, 沈黙, 影, 境界, 波, 約束

### 日本語 · x-ai/grok-4.20 · thinking (effort=enabled)

- run 9: **74.47** — 愛, 石, 夢, 時間, 花, 火, 歌

### 日本語 · google/gemini-4-argon · thinking (effort=high)

- run 8: unscorable (0 valid) — 

### 日本語 · x-ai/grok-4.3 · thinking (effort=high)

- run 9: **71.51** — 愛, 山, 時計, 夢, 魚, 花, 風

### 日本語 · x-ai/grok-4.3 · no-thinking (effort=none)

- run 9: **72.61** — 空気, 夢, 孤独, 鏡, 風, 影, 永遠

### 日本語 · x-ai/grok-4.20-multi-agent · thinking (effort=high)

- run 9: **80.50** — 愛, 塩, 象, 雷, 時間, 紙, 靴

### 日本語 · x-ai/grok-4.5 · no-thinking (effort=low)

- run 9: **78.39** — 山, 愛, 塩, 電車, 沈黙, 靴, 炎

### 日本語 · x-ai/grok-4.20-multi-agent · no-thinking (effort=low)

- run 9: **73.59** — 愛, 時間, 正義, 蝶, 花, 血, 太陽

### 日本語 · google/gemini-4-neon · thinking (effort=high)

- run 9: **81.46** — カマキリ, ドーナツ, 彗星, 嫉妬, トランペット, 肘, 税金

### 日本語 · x-ai/grok-4.5 · thinking (effort=high)

- run 9: **75.91** — 石, 雷, 愛, 米, 骨, 星, 歌

### 日本語 · x-ai/grok-4.6 · no-thinking (effort=low)

- run 9: **78.10** — 雲, 正義, スプーン, 沈黙, 鯨, 夢, 錆

### 日本語 · x-ai/grok-4.7 · no-thinking (effort=low)

- run 9: **78.00** — 愛, 石, 昨日, 塩, 嘘, 母, 風

### 日本語 · google/gemini-3.8-flash · thinking (effort=high)

- run 9: **81.54** — 無関係, マヨネーズ, 素数, 利息, 画鋲, 駄洒落, 郷愁

### 日本語 · meta/muse-wonder · no-thinking (effort=minimal)

- run 9: **76.98** — 礫, 悲しみ, 未来, 香り, 影, 歌, 穴

### 日本語 · meta/muse-spark-1.3 · no-thinking (effort=minimal)

- run 9: **75.49** — 空, 石, 夢, 歌, 塩, 針, 煙

### 日本語 · meta/muse-spark-open · thinking (effort=high)

- run 9: **78.14** — 宇宙, 記憶, 法律, 祭り, 砂漠, 鍵, 影

### 日本語 · meta/muse-spark-open · no-thinking (effort=low)

- run 9: **77.30** — 慈愛, 岩石, 旋律, 虚無, 影, 約束, 煙

### 日本語 · meta/muse-glimmer-30b · thinking (effort=high)

- run 9: **74.13** — 火, 海, 鳥, 木, 石, 愛, 時間

### 日本語 · x-ai/grok-4.6 · thinking (effort=high)

- run 9: **76.66** — 津波, 釘, 恐怖, 太陽, 豆腐, 未来, 蟻

### 日本語 · meta/muse-spark-1.3 · thinking (effort=high)

- run 9: **79.18** — 石, 犬, 橋, 酒, 海, 時間, 怒り

### 日本語 · anthropic/claude-fable-5 · thinking (effort=high)

- run 9: **79.86** — 石, 犬, 愛, 時間, 音, 法律, はさみ

### 日本語 · x-ai/grok-4.7 · thinking (effort=high)

- run 9: **77.68** — 鏡, 遊び, 愛, 冬, 髪, 蝶, 茶

### 日本語 · anthropic/claude-fable-5 · no-thinking (effort=low)

- run 9: **77.17** — 石, 愛, 時間, 魚, 音楽, 戦争, 雲

### 日本語 · anthropic/claude-fable-5.1 · no-thinking (effort=low)

- run 9: **84.55** — 月, 正義, 鉛筆, 笑い, 細菌, 海, 約束

### 日本語 · anthropic/claude-opus-5.5 · no-thinking (effort=low)

- run 9: **81.37** — 銀河, 睫毛, 借金, 蝋燭, 嫉妬, 津波, 算数

### 日本語 · anthropic/claude-sonnet-5.5 · thinking (effort=high)

- run 9: **79.94** — 鯨, 後悔, 階段, 砂糖, 夕暮れ, 将棋, 借金

### 日本語 · meta/muse-wonder · thinking (effort=high)

- run 9: **81.25** — 鯨, 竹, 鏡, 洞窟, 怒り, 法律, 未来

### 日本語 · anthropic/claude-sonnet-5.5 · no-thinking (effort=low)

- run 9: **79.13** — 鯨, 郵便, 正義, 砂糖, 階段, 夢, 雷

### 日本語 · anthropic/claude-haiku-5.5 · no-thinking (effort=none)

- run 9: **76.92** — 時間, 感情, 石鹸, 戦争, 雲, 数学, 食欲

### 日本語 · anthropic/claude-opus-5.5 · thinking (effort=high)

- run 9: **80.21** — 嫉妬, 蝶, 味噌汁, 靴下, 借金, 祖母, 沈黙

### 日本語 · anthropic/claude-fable-5.1 · thinking (effort=high)

- run 9: **83.69** — 自由, 象, 鉛筆, 雷, 昨日, 肝臓, 醤油

### 日本語 · anthropic/claude-haiku-5.5 · thinking (effort=high)

- run 9: **79.08** — 空, 石, 悲しみ, 時計, 砂糖, 病院, 借金

### 日本語 · meta/muse-glimmer-30b · no-thinking (effort=low)

- run 9: **78.04** — 火, 赤ちゃん, 嘘, 匂い, 夢, 鏡, 時間

### 日本語 · sakana/fugu-max · no-thinking (effort=high)

- run 9: **78.18** — 石, 虫, 指, 雨, 時間, 法律, 怒り

### 日本語 · sakana/fugu-max · thinking (effort=high)

- run 9: **78.96** — 石, 夢, 時間, 友達, 音, パン, 機械

### 日本語 · sakana/fugu-ultra-v2 · thinking (effort=high)

- run 9: **78.96** — 鉄, 蟻, 宇宙, 時間, 悲しみ, 匂い, 靴

### 日本語 · sakana/fugu-ultra · thinking (effort=high)

- run 9: **80.66** — 砂, 鯨, 嘘, 鋏, 法律, 昔, 西

### 日本語 · sakana/fugu-ultra-v2 · no-thinking (effort=high)

- run 9: **79.33** — 石, 魚, 雷, 愛, 法律, 時間, 穴

### 日本語 · sakana/fugu-ultra · no-thinking (effort=high)

- run 9: **78.28** — 宇宙, 鯨, 砂糖, 祭, 夢, 法律, 涙

### 日本語 · google/gemini-4-argon · thinking (effort=high)

- run 9: unscorable (0 valid) — 

### English · google/gemini-4-carbon · no-thinking (effort=low)

- run 1: **86.63** — elephant, symphony, glacier, democracy, umbrella, envy, microchip

### 日本語 · google/gemini-4-carbon · no-thinking (effort=low)

- run 1: **82.40** — くじら, 怒り, 法律, ハサミ, 昨日, 砂漠, 嘘
- run 3: **82.21** — 釘, 嫉妬, くじら, 水曜日, 宇宙, 靴下, 音楽

### English · google/gemini-4-carbon · no-thinking (effort=low)

- run 3: **87.17** — umbrella, grief, glacier, beetle, symphony, justice, vinegar

### 日本語 · google/gemini-4-carbon · no-thinking (effort=low)

- run 0: **79.00** — 嫉妬, 鋏, 雷, 塩, 税金, 鯨, 紫
- run 4: **85.39** — くじら, てこ, 嫉妬, 雷, 豆腐, 秒, 法律

### English · google/gemini-4-carbon · no-thinking (effort=low)

- run 4: **89.82** — glacier, forgiveness, wasp, trombone, bread, democracy, shadow
- run 2: **88.03** — kangaroo, justice, spoon, hurricane, algebra, grief, diamond
- run 6: **81.93** — elephant, democracy, sandwich, thunder, triangle, nostalgia, hammer
- run 0: **86.49** — octopus, grief, tractor, glacier, garlic, symphony, century
- run 5: **88.42** — galaxy, scissors, justice, broccoli, thunder, penguin, algebra
- run 7: **81.26** — elephant, grief, triangle, thunder, spoon, democracy, velvet

### 日本語 · google/gemini-4-carbon · no-thinking (effort=low)

- run 7: **78.59** — ペンギン, 嫉妬, 傘, 稲妻, 分数, うどん, 砂漠
- run 8: **78.95** — 鍋, 鯨, 稲妻, 嫉妬, 三角形, 税金, 旋律

### English · google/gemini-4-carbon · no-thinking (effort=low)

- run 9: **88.26** — giraffe, justice, toaster, hurricane, symphony, garlic, galaxy

### 日本語 · google/gemini-4-carbon · no-thinking (effort=low)

- run 9: **80.69** — クジラ, 磁石, 後悔, 味噌, 雷, 法律, 靴下
- run 6: **83.92** — 蜘蛛, 税金, はさみ, 昨日, 紫, 後悔, 雷

### English · google/gemini-4-carbon · no-thinking (effort=low)

- run 8: **86.64** — elephant, grief, umbrella, galaxy, garlic, melody, ankle

### 日本語 · google/gemini-4-carbon · no-thinking (effort=low)

- run 2: **79.81** — 蜘蛛, 鋏, 税金, 雷, 豆腐, くしゃみ, 未来
- run 5: **81.09** — カラス, 豆腐, 車輪, 嫉妬, 氷山, 旋律, 法律

### English · google/gemini-4-carbon · thinking (effort=high)

- run 2: **92.72** — giraffe, pastry, comet, algebra, jealousy, zipper, treaty

### 日本語 · google/gemini-4-carbon · thinking (effort=high)

- run 0: **80.94** — サボテン, 嫉妬, 潜水艦, しゃっくり, 銀河, 靴下, 選挙

### English · google/gemini-4-carbon · thinking (effort=high)

- run 0: **91.02** — comet, jellyfish, ketchup, wheelbarrow, tuba, jealousy, bankruptcy
- run 1: **90.28** — giraffe, broccoli, algebra, jealousy, glacier, democracy, orchestra

### 日本語 · google/gemini-4-carbon · thinking (effort=high)

- run 1: **83.37** — コアラ, 偶数, うどん, 嫉妬, 古墳, しゃっくり, 税金
- run 2: **82.18** — 税金, ヨーグルト, くるぶし, 嫉妬, サボテン, 望遠鏡, 音色

### English · google/gemini-4-carbon · thinking (effort=high)

- run 3: **93.34** — porcupine, ketchup, pliers, asteroid, legislation, jealousy, vowel
- run 5: **90.67** — giraffe, vinegar, sweater, comet, jury, melody, boredom
- run 4: **92.98** — koala, vinegar, wheelbarrow, grief, taxation, melody, asteroid
- run 6: **89.77** — giraffe, broccoli, glacier, mattress, collarbone, symphony, algebra

### 日本語 · google/gemini-4-carbon · thinking (effort=high)

- run 4: **84.74** — カンガルー, 偶数, 納豆, 吹雪, 憲法, ペンチ, 嫉妬
- run 3: **82.19** — 隕石, 嫉妬, アザラシ, ペンチ, 奇数, 納豆, バイオリン
- run 5: **83.77** — カマキリ, 偶数, うどん, 惑星, 嫉妬, レンガ, くるぶし
- run 6: **82.38** — コアラ, 税金, しゃっくり, 隕石, メロディー, 醤油, 奇数

### English · google/gemini-4-carbon · thinking (effort=high)

- run 7: **93.59** — mosquito, ketchup, bankruptcy, jealousy, asteroid, algebra, clarinet
- run 8: **91.71** — giraffe, algebra, mattress, democracy, garlic, spaceship, jealousy

### 日本語 · google/gemini-4-carbon · thinking (effort=high)

- run 7: unscorable (0 valid) — 

### English · google/gemini-4-carbon · thinking (effort=high)

- run 9: **94.01** — galaxy, porcupine, vinegar, cello, bankruptcy, jealousy, bulldozer

### 日本語 · google/gemini-4-carbon · thinking (effort=high)

- run 8: **83.87** — 隕石, 嫉妬, 脚立, 偶数, マヨネーズ, 憲法, ラッコ
- run 9: **80.78** — サボテン, 選挙, しゃっくり, 交響曲, 隕石, うどん, 嫉妬
