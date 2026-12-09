# Pooled Shares Mask Community Reversals in AI Trust Discourse on Reddit

**Hong Zhan**  
Under review at the *Journal of Computational Social Science*  
License: MIT (code) / CC BY 4.0 (documentation and derived outputs)

- Paper: [`paper.pdf`](./paper.pdf)
- SSRN Preprint: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7671698
- Zenodo Archive: https://zenodo.org/records/23666151
- Interactive Audit Demo: https://ivyhongzhan.github.io/research/llm-labels-trust-reddit/demo/
- CI Verification: [![Research Artifact Verification](https://github.com/ivyhongzhan/genai-trust-reddit-analysis/actions/workflows/verify.yml/badge.svg)](https://github.com/ivyhongzhan/genai-trust-reddit-analysis/actions/workflows/verify.yml)

Scripts, aggregate result tables, figures, and unit tests for *Pooled Shares Mask Community Reversals in AI Trust Discourse on Reddit*.

## Summary of findings

Analyzing five technical Reddit communities (`ChatGPTCoding`, `webdev`, `programming`, `GitHub`, and `compsci`) from the public archive released by Pessianzadeh et al. (2026), we examine the classification archive (8,520 source posts; 8,519 with labels) alongside the separate dimensions archive (4,964 posts under `Output_gpt-4.1-2025-04-14_few`):

- Pooled shares nearly tie between `Neither` (3,555 of 8,519, 41.7%) and `Trust` (3,408 of 8,519, 40.0%), with `Distrust` at 16.8% (1,427 of 8,519) and `Both` at 1.5% (129 of 8,519), because `ChatGPTCoding` contributes 62.6% (5,332 of 8,519) of all records.
- Breaking the sample out by community reverses the pooled ordering: `Trust` leads in `programming` (46.2% vs. 38.8%, +7.4 percentage points) and `ChatGPTCoding` (43.1% vs. 37.7%, +5.4 percentage points), while `Neither` leads in `GitHub` (47.6% vs. 35.4%), `webdev` (50.4% vs. 32.3%), and `compsci` (53.0% vs. 30.5%), with Cramér's *V* = 0.073 across the 5 by 4 table.
- In an exploratory analysis of the separate dimensions archive (*N* = 4,964, using a substitute model-output field without dimension-level reliability metrics), `Competence` is the most frequent model-assigned indicator overall (3,506 of 4,964, 70.6%) and in all five communities (65.7% in `compsci` to 76.1% in `programming`), followed by `Reliability` (49.4%) and `Familiarity` (45.2%).
- Temporal comparisons cover the first half of 2023 through the first half of 2025 (`2023-H1` to `2025-H1`), tracking sparse and unavailable periods per community.

The companion 39 subreddit LLM annotation audit (230,567 posts across seven OpenAI configurations and 2,633 human validation records) is archived at https://github.com/ivyhongzhan/llm-labels-trust-reddit.

## Main figure

![Pooled and community distributions of trust and distrust classifications and dimensions](figures/rq1_figure.png)

Figure 1: Pooled and community distributions of classification labels (*N* = 8,519) and dimension indicators (*N* = 4,964) across five technical subreddits. Vector PDF: [`figures/rq1_figure.pdf`](figures/rq1_figure.pdf).

## Verification and reproduction

Run the package verifier and unit tests (Python 3.10+, standard library):

```bash
python3 scripts/verify_package.py
python3 -m unittest discover -s tests -v
```

`scripts/verify_package.py` verifies the SHA256 hashes of all 12 aggregate CSV and PDF files, reported numerators and denominators, and temporal coverage windows. To regenerate tables and figures from the raw Zenodo ZIP files (https://doi.org/10.5281/zenodo.20331918), follow [`docs/PUBLIC_REPRODUCTION.md`](docs/PUBLIC_REPRODUCTION.md).

## Repository layout

- `paper.pdf`: Manuscript PDF.
- `scripts/`: Analysis pipeline and `verify_package.py`.
- `results/`: Aggregate summary tables and temporal cell counts.
- `figures/`: Main and temporal figures (PNG and PDF).
- `tests/`: Automated unit test suite.
- `data/README.md`, `environment.yml`, `reproduce.md`: Source dataset details, Python environment, and reproduction steps.
