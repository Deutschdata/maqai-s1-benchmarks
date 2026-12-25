# Maqai S1: benchmark results

Predictions and scores of **Maqai S1** (36ZERO Vision GmbH) on three public benchmarks for long texts. All 10,674 answers come from one system with the same settings, run in December 2026.

| Benchmark | Questions | Result | Folder |
|---|---|---|---|
| [BABILong](https://github.com/booydar/babilong), qa1 to qa5, 0k to 10M | 6,500 | 95.2 at 0k, 60.8 at 1M, 46.2 at 10M, mean of all lengths 76.2 | `babilong/` |
| [LongBench v2](https://github.com/THUDM/LongBench) | 503 | 63.8 | `longbench_v2/` |
| [MemoryAgentBench](https://github.com/HUST-AI-HYZ/MemoryAgentBench), all four tracks | 3,671 | 66.2 overall, averaged as in Table 3 of the paper | `memoryagentbench/` |

**System.** Maqai S1 is a closed system, built on a pretrained base model that we do not name. It reads the input once, in its original order, and keeps everything it retains in a state of constant size across all input lengths. This state includes a compact record of the text it has read, which the system can consult before it answers. It uses no external retriever, index or database. We do not disclose further details.

**Answers.** One final answer per question, greedy (temperature 0), no voting. The system thinks before it answers: up to 16,384 thinking tokens for the final answer, and up to 4,096 in internal steps before it. The thinking is not part of the files.

**Training data.** Maqai S1 was not trained or tuned on these benchmarks. We compared every run of 13 words of all texts we trained on with all their texts and questions, apart from the fixed instruction sentences, and found no match. What the base model saw in its own pretraining is not known to us.

**Our run.** This is our own run and has not been independently verified. It is our second complete run on these sets; the changes after the first one were developed and chosen without any question of the three benchmarks.

## Count it again

- BABILong: `python -m babilong.collect_results --model_name 36ZERO-Vision/Maqai-S1 --evals_path <this repo>/babilong/babilong_evals --save_path <folder>`
- LongBench v2: copy `longbench_v2/results/Maqai-S1.jsonl` into `results/` of the benchmark and run `python result.py`.
- MemoryAgentBench: every file holds the answers and the scores of `utils/eval_other_utils.py`. `input_len` and `output_len` are counted with `o200k_base`, `output_len` without the thinking. The times come from batched runs and do not measure latency.
- Files unchanged: `sha256sum -c SHA256SUMS.txt`

The questions and reference answers belong to the benchmarks and keep their licences.
