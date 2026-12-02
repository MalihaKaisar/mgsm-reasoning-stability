# MGSM English–Bangla Reasoning Stability Experiment

## Overview

This experiment investigates how consistently a language model solves the same mathematical reasoning problems when they are presented in English and Bangla.

Rather than evaluating final-answer accuracy alone, the experiment is designed to support a comparison of model outputs across the two language conditions, including answer correctness, consistency across repeated generations, and characteristics of the generated reasoning traces.

**This repository records an exploratory experiment.** The generation run is complete, but answer-level manual auditing and the final statistical analysis are still pending. No language-level performance conclusion should be drawn from the preliminary diagnostics alone.

## Research question

How does the mathematical problem-solving performance and output consistency of the same instruction-tuned language model differ when MGSM problems are presented in English versus Bangla?

The experiment uses paired questions: each selected mathematical problem is presented in both languages under equivalent task instructions.

## Experimental setup

| Item | Configuration |
|---|---|
| Benchmark | MGSM |
| Languages | English and Bangla |
| Model | `Qwen/Qwen2.5-1.5B-Instruct` |
| Selected problems | 100 paired problems |
| Samples per problem per language | 3 |
| Total planned generations | 600 |
| Random seed for problem selection | 42 |
| Temperature | 0.7 |
| Top-p | 0.9 |
| Maximum new tokens | 1,536 |
| Generation status | Completed: 600/600 traces |

### Language instructions

The model received semantically equivalent instructions in each language.

**English**

> You are a helpful mathematical reasoning assistant. Solve the problem step by step and give the final answer clearly.

**Bangla**

> আপনি একজন গণিতের সহায়ক। সমস্যাটি ধাপে ধাপে সমাধান করুন এবং শেষে স্পষ্টভাবে চূড়ান্ত উত্তর দিন।

The same model and generation settings were used for both language conditions.

## Dataset and selection

The experiment uses the English and Bangla portions of MGSM.

The source files used in the project are:

- `Dataset/mgsm_en.tsv`
- `Dataset/mgsm_bn.tsv`

One hundred paired problem indices were selected using random seed `42`. Each selected problem was run three times in English and three times in Bangla.

The selected problem set is paired across languages so that comparisons can be made on the same underlying questions. The dataset files are not duplicated in this README; users should consult the benchmark's original distribution and terms when obtaining the data.

## Generation results

The main generation run produced:

| Measure | Result |
|---|---:|
| Total traces | 600 |
| English traces | 300 |
| Bangla traces | 300 |
| Duplicate problem-language-sample combinations | 0 |
| Missing expected combinations | 0 |
| Empty responses | 0 |
| Traces flagged as possibly truncated | 21 |

All 21 traces flagged as possibly truncated were Bangla generations that reached the 1,536-token generation limit. This corresponds to 7% of the Bangla traces and 0% of the English traces.

The structural validation checks passed: all 600 expected problem-language-sample combinations were present, with no duplicate or missing combinations.

The truncation flags indicate a generation-length issue; they should not automatically be interpreted as incorrect answers. The affected responses require separate answer and response-quality review.

## Preliminary diagnostics and limitations

A preliminary inspection of the 21 flagged Bangla traces found repeated text, semantic drift, incomplete calculations, or other signs of degraded generation in the inspected endings. Some responses may nevertheless state a candidate answer before the problematic ending. Therefore, truncation and answer correctness are treated as separate properties.

An exploratory extraction based on explicit answer markers identified markers in only 182 of the 600 traces. This was not sufficient for answer scoring because models may state an answer without using a predefined marker.

A second heuristic extracted the last numerical value in the final eight non-empty lines for 593 of the 600 traces. Manual inspection showed that this heuristic can select an intermediate number rather than the answer, and can also miss a correct answer when the response ends with an unrelated calculation. It is therefore **not used as a validated accuracy measure**.

A manual audit template was prepared for a diagnostic subset of 81 traces:
- 30 randomly selected non-truncated English traces;
- 30 randomly selected non-truncated Bangla traces; and
- all 21 Bangla traces flagged as possibly truncated.

This audit subset is intentionally not balanced with respect to truncation. It must not be used directly as an unbiased estimate of the overall English–Bangla accuracy difference. Manual annotation and adjudication remain pending.

### Important interpretation cautions

1. The 100 problems are paired across languages; repeated generations of the same problem are not independent observations.
2. Token counts from different scripts/tokenization patterns should not be interpreted directly as comparable measures of reasoning length.
3. A response reaching the token limit is not automatically incorrect. Its answer must be assessed separately.
4. A final numerical value cannot safely be inferred by selecting the last number in a response.
5. Preliminary examples and the diagnostic audit do not establish that one language condition performs better than the other.

## Project structure

The experiment was organized under:

```text
mgsm-reasoning-stability/
├── Dataset/
│   ├── mgsm_en.tsv
│   └── mgsm_bn.tsv
└── experiments/
    └── bangla_english_100/
        ├── results/
        │   └── main_traces.jsonl
        ├── analysis/
        │   ├── answer_candidate_review.csv
        │   ├── ending_candidate_review.csv
        │   └── manual_answer_audit.xlsx
        └── ...
```

The exact set of files may vary as analysis progresses. The main generation output is `results/main_traces.jsonl`.

## Main output

`main_traces.jsonl` contains one JSON record per generated trace. The records retain the model responses and generation metadata used for validation and subsequent analysis. The experiment's validation process checked the expected combinations of problem, language, and sample, as well as response presence and possible truncation.

The analysis files are diagnostic artifacts. Candidate-extraction outputs are not ground-truth answer labels.

## Reproducibility notes

To reproduce the experiment:

1. Obtain the English and Bangla MGSM data files from the original benchmark distribution.
2. Use the same 100 paired problem indices selected with random seed `42`.
3. Load `Qwen/Qwen2.5-1.5B-Instruct`.
4. Apply the language-specific instructions documented above.
5. Generate three responses per problem per language using temperature `0.7`, top-p `0.9`, and a maximum of `1,536` new tokens.
6. Preserve each generated response and its associated problem, language, sample, gold answer, and generation metadata.
7. Validate that all 600 expected traces are present before performing answer-level analysis.

Exact reproduction may depend on the model and tokenizer versions, software dependencies, hardware, and generation implementation. Those environment details should be recorded alongside any rerun.

## Analysis status and next steps

- [x] Select 100 paired MGSM problems.
- [x] Generate three English and three Bangla responses per problem.
- [x] Complete the 600-generation run.
- [x] Validate trace counts, duplicates, missing combinations, empty responses, and truncation flags.
- [x] Inspect the flagged Bangla outputs and test exploratory answer-extraction heuristics.
- [ ] Complete manual answer annotation and review ambiguous responses.
- [ ] Establish and document the final answer-scoring procedure.
- [ ] Calculate language-wise accuracy and question-level consistency.
- [ ] Perform paired statistical analysis with uncertainty estimates.
- [ ] Conduct sensitivity analysis for the 21 potentially truncated Bangla traces.

## Status

**Generation and structural validation are complete. Final answer evaluation and statistical analysis are in progress.**

The results should be treated as an experimental dataset and preliminary diagnostic record until the remaining annotation and analysis steps are completed.
