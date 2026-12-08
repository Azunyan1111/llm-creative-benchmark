# llm-creative-benchmark

A creativity benchmark for LLMs based on the Divergent Association Task (DAT). Through OpenRouter, 32 models are asked for 10 nouns that are as different from each other as possible; the score is the mean cosine distance between word embeddings of the first 7 valid words × 100. Each model is ranked in two arms (thinking / no-thinking) and two languages (English / Japanese). Method and usage follow the results.

## Results

Measured on 2026-10-27: 26 models × 2 languages × 2 arms × 10 runs = 1,040 trials; 3 Gemini 4 models (120 trials) were added on 2026-11-21 and 3 Sakana AI Fugu models (120 trials) on 2026-12-07; Carbon's 20 thinking trials were re-run with a 64,000-token budget. 32 models, 1,280 trials, $30.67 in total including the re-run. Top 10 per arm (mean ± SD over 10 runs; humans average ≈ 78, 95 is very high):

| # | EN thinking | EN no-thinking | JA thinking | JA no-thinking |
|---:|---|---|---|---|
| 1 | gemini-4-carbon 92.9 ± 1.3 (8 runs, 64k budget) | gemini-3.5-flash 88.0 ± 2.0 | gpt-6-astra 82.0 ± 1.5 | gemini-4-argon 83.5 ± 2.0 |
| 2 | gemini-4-argon 90.3 ± 1.6 | gemini-4-neon 87.9 ± 1.9 | gemini-3.8-flash 81.5 ± 1.9 | gemini-3.8-flash 82.8 ± 2.6 |
| 3 | gemini-4-neon 90.2 ± 2.2 | gemini-3.6-flash 87.8 ± 4.1 | gemini-3.5-flash 81.3 ± 1.5 | gemini-4-carbon 82.7 ± 1.7 |
| 4 | gemini-3.8-flash 89.2 ± 2.8 | gemini-3.8-flash 87.6 ± 3.0 | gemini-4-hydrogen 81.3 ± 2.7 | gpt-6.1-sol 81.6 ± 0.9 |
| 5 | gemini-4-hydrogen 88.2 ± 1.3 | claude-opus-5.5 87.3 ± 0.3 | gemini-3.7-flash 81.1 ± 1.9 | gpt-6-astra 81.6 ± 1.7 |
| 6 | claude-opus-5.5 88.1 ± 1.4 | gemini-3.7-flash 87.1 ± 2.9 | gemini-4-neon 80.9 ± 2.2 | gemini-3.7-flash 80.6 ± 1.7 |
| 7 | gemini-3.7-flash 87.7 ± 1.2 | gemini-4-carbon 86.9 ± 2.7 | gpt-6.1-sol 80.7 ± 1.9 | gemini-4-neon 80.5 ± 1.4 |
| 8 | fugu-max 87.4 ± 2.1 | fugu-max 86.5 ± 3.8 | gemini-3.6-flash 80.7 ± 2.3 | claude-sonnet-5.5 80.5 ± 1.6 |
| 9 | gpt-6.1-sol 87.3 ± 2.0 | gemini-4-hydrogen 86.4 ± 2.7 | gpt-5.6-sol 80.6 ± 2.0 | gemini-4-hydrogen 80.0 ± 2.6 |
| 10 | claude-sonnet-5.5 86.6 ± 2.3 | gemini-4-argon 86.4 ± 1.7 | gemini-4-argon 80.5 ± 1.8 | claude-opus-5.5 79.7 ± 1.4 |

Full tables, per-arm rankings and the words each model produced are in [results/ranking.md](results/ranking.md); aggregates in [results/summary.json](results/summary.json); raw data in [results/trials.jsonl](results/trials.jsonl).

Caveats: most models beat the human average (≈ 78) in English; Japanese scores run 5–7 points lower and are not comparable across languages. Thinking vs. no-thinking differences are mostly within one SD. `meta/muse-wonder` and `meta/muse-spark-1.3` failed every trial in the first pass because the account's ZDR (Zero Data Retention) setting excluded their only endpoint; after the setting was switched off, re-running `run` retried only those 80 trials (`muse-wonder` is the strongest Muse model: 85.3 in English thinking, rank 10). `claude-sonnet-5.5` reported 0 reasoning tokens even at effort `high`; `claude-opus-5.5` and `claude-fable-5` without thinking produced only 4 distinct word lists in 10 runs (SD 0.1–0.3). `google/gemini-4-argon` (Gemini 4 Argon) was added after the other 25 models and measured with the same `run` command (40 trials, $1.46). Its reasoning is mandatory and only `low`/`medium`/`high` are accepted, so the no-thinking arm uses `low`, which reported 0 reasoning tokens. It ranks first in English thinking (90.3) and in Japanese no-thinking (83.5), but 5 of its 20 thinking trials are unscorable: 4 (1 English, 3 Japanese) spent the whole 16,000-token budget on reasoning and returned empty content, and 1 Japanese trial came back from the provider with finish_reason `error` and no content; its Japanese thinking mean (80.5) is over the remaining 6 runs. `google/gemini-4-carbon`, `gemini-4-hydrogen` and `gemini-4-neon` (Gemini 4 Carbon, Hydrogen, Neon) were measured on 2026-11-21 with the same `run` command (120 trials, $5.70). All three require reasoning and offer no `none` or `minimal` effort, so their no-thinking arm uses `low`. Neon is third (90.2) and Hydrogen fifth (88.2) in English thinking; Carbon is third in Japanese no-thinking (82.7). Hydrogen and Neon still spend 666–912 reasoning tokens per reply on average at `low`. At the 16,000-token budget used for every other model, all 20 Carbon thinking trials were unscorable: each spent the whole budget on reasoning and returned empty content (finish_reason `length`). Those 20 trials were therefore re-run with a 64,000-token budget, and the ranking uses the re-run. In English 8 of 10 were scored, averaging 92.9 (first in English thinking), with about 32,500 reasoning tokens and 7–36 minutes per reply; the other 2 were one client timeout (40 minutes) and one finish_reason `error`. In Japanese only 1 run was scored (80.1): 8 hit the 40-minute timeout and 1 returned `error`. Carbon's English thinking score was measured with a larger budget than any other model, so it is not a like-for-like comparison. The original 16,000-token trials stay in results/trials.jsonl; `report` uses the last trial appended for each job (the 64,000-token one). The 16,000-token trials cost $3.21 and the re-run $2.94; the 11 timeout and `error` trials are recorded at $0, but whether they were actually billed was not checked. Gemini Omni 1.1 Flash and 1.2 Flash were also added to OpenRouter in November but are video generation models and were not measured. `sakana/fugu-max`, `fugu-ultra` and `fugu-ultra-v2` (Sakana AI's Fugu), the Japanese-made models available on OpenRouter, were measured on 2026-12-07 with the same `run` command (120 trials, $6.32). Fugu is a multi-agent system that switches between several models; its reasoning is mandatory and only `high`/`xhigh`/`max` are accepted, so the no-thinking arm also uses `high` and both arms run under the same conditions. In English, fugu-max scores 87.4 with thinking (rank 8) and 86.5 without (rank 8); fugu-ultra and fugu-ultra-v2 score 78–81 in English (ranks 19–25), and all three score 77.6–79.0 in Japanese (ranks 14–22). `sakana/sakana-namazu` (also Japanese-made, Kimi K2.6 with additional Japanese training) is registered but could not be measured: the account's "exclude providers that train on paid-model data" setting excluded its only endpoint, and all 4 trials returned HTTP 404. 9 trials are unscorable and 13 got no reply (errors), all excluded from the means. The errors are 9 Carbon thinking timeouts and the 4 sakana-namazu trials; the unscorable ones are the 5 Argon trials above, the 2 Carbon thinking `error` replies, a Japanese `gpt-5.6-luna` no-thinking reply that was a non-word string, and a Japanese `meta/muse-spark-1.3` thinking reply that spent the whole 16,000-token budget on reasoning and returned empty content.

### Re-run (2026-12-09)

To check rumours that some models had been degraded ("nerfed", e.g. by quantization), the same 32 models × 2 languages × 2 arms × 10 runs (1,280 trials, $41.52) were measured again on 2026-12-09. sakana-namazu was left out because it still cannot be reached. Prompts, efforts and token budgets (16,000; 64,000 for Carbon thinking) were unchanged. The original and re-run trials were re-scored with one scorer, and no score changed.

No model's DAT score dropped detectably. Of the 128 comparisons, 10 had p < 0.05 in Welch's t-test, against about 6 expected by chance; after Benjamini–Hochberg correction the smallest q is 0.120, so none is significant at q < 0.05. Nine of those 10 went up; the only one that went down is gemini-3.5-flash in Japanese thinking (81.3 → 79.0). Mean change per arm (re-run − original):

| Arm | Mean Δ | Down | Up |
|---|---:|---:|---:|
| English, no-thinking | −0.04 | 16 | 16 |
| English, thinking | +0.69 | 12 | 20 |
| Japanese, no-thinking | +0.30 | 13 | 19 |
| Japanese, thinking | +0.07 | 17 | 15 |

With 10 runs per arm only differences of roughly 2–3 points or more can be told apart. Naming nouns may also be little affected by quantization, so this does not show that other abilities are unchanged.

Other changes:

- `claude-fable-5` was served by Claude Platform on AWS instead of Anthropic in all 40 trials. Its English no-thinking word lists went from 4 distinct lists to 8, none of them seen before, yet the score stayed at 84.8 → 85.0.
- The Meta Muse models were spread over more providers (about half of `muse-wonder` and `muse-spark-1.3` came from Google), with no clear score difference between providers.
- Carbon thinking replied faster: the mean English reply time fell from 18.9 to 10.9 minutes, and in Japanese, where 8 of 10 trials had hit the 40-minute timeout, there were no timeouts and 9 runs were scored (mean 82.7). Carbon cost $15.28, up from $2.98; the earlier 9 timeout and `error` trials were recorded at $0.

Per-combination comparison: [results/rerun-20261209/comparison.md](results/rerun-20261209/comparison.md); re-run ranking: [results/rerun-20261209/ranking.md](results/rerun-20261209/ranking.md); raw data: [results/rerun-20261209/trials.jsonl](results/rerun-20261209/trials.jsonl). The table above still shows the original runs.

## Method

DAT: Olson JA, Nahas J, Chmoulevitch D, Cropper SJ, Webb ME. *Naming unrelated words predicts creativity.* PNAS 118(25): e2022340118 (2021). doi:10.1073/pnas.2022340118. Humans average ≈ 78 (SD 6.35); 50 is low, 95 very high.

The scorer is a Go port of the reference implementation ([jayolson/divergent-association-task](https://github.com/jayolson/divergent-association-task), MIT). It reproduces the paper's examples (50 / 78 / 95 → 50.31 / 77.90 / 95.22).

| Language | Embeddings | Dictionary |
|---|---|---|
| English | GloVe 840B-300d (as in the paper) | reference `words.txt` (Hunspell-derived, in `assets/`) |
| Japanese | fastText cc.ja.300 (Common Crawl + Wikipedia) | the 300k most frequent kana/kanji-only tokens of the fastText vocabulary |

Scores are comparable within a language only.

**Arms.** `thinking` sends `reasoning.effort = high`. `no-thinking` sends `none` where the provider allows switching reasoning off, else `minimal`, else the weakest allowed effort (`low`). Many models (Claude 5.5, GPT-6, Gemini 3.5+ Flash, Gemini 4, Grok 4.5+, Meta Muse, Sakana Fugu) cannot disable reasoning at all; the effort actually used and the reasoning token count are recorded with every trial. `datbench plan` prints the assignment.

The prompt is the paper's participant instruction plus a one-word-per-line output format; the Japanese prompt is a translation. No temperature or sampling parameters are sent.

## Models

GPT-5.6 (luna, sol, terra), GPT-6 astra, GPT-6.1 sol, Gemini 3.5–3.8 Flash (+3.5 Flash Lite), Gemini 4 Argon / Carbon / Hydrogen / Neon, Grok 4.20 / 4.20-multi-agent / 4.3 / 4.5 / 4.6 / 4.7, Meta Muse (wonder, spark-1.3, spark-open, glimmer-30b), Claude Fable 5 / 5.1, Claude Opus / Sonnet / Haiku 5.5, Sakana Fugu Max / Ultra / Ultra v2 (+ Namazu, not measurable).

## Setup and usage

Requires Go ≥ 1.27 and `OPENROUTER_API_KEY`.

```bash
go build -o bin/datbench ./cmd/datbench
curl -L -o data/glove/glove.840B.300d.zip https://huggingface.co/stanfordnlp/glove/resolve/main/glove.840B.300d.zip
curl -L -o data/fasttext/cc.ja.300.vec.gz https://dl.fbaipublicfiles.com/fasttext/vectors-crawl/cc.ja.300.vec.gz
./bin/datbench prepare --lang en
./bin/datbench prepare --lang ja
./bin/datbench plan
./bin/datbench run --runs 10        # resumable; --models, --family, --lang to filter
./bin/datbench report               # results/ranking.md, results/summary.json
./bin/datbench score cat dog --min 2
```

## Layout

Clean-architecture style, dependencies pointing inward (domain ← usecase ← adapter ← cmd); every package was written test-first.

- `internal/domain/dat` – DAT scoring, English/Japanese word cleaning
- `internal/domain/bench` – entities, effort planning, statistics, prompts
- `internal/usecase` – ports and the run / report / prepare use cases
- `internal/adapter/{openrouter,vectors,jsonl,markdown}` – implementations of the ports
- `cmd/datbench` – CLI composition root
