# Pooled Shares Mask Community Reversals in AI Trust Discourse on Reddit

Hong Zhan  
Under review at the *Journal of Computational Social Science*  
License: MIT (code) / CC BY 4.0 (documentation and derived outputs)

- Paper: [`paper.pdf`](./paper.pdf)
- Replication archive (all-version DOI): https://doi.org/10.5281/zenodo.23653961
- Interactive audit demo: https://ivyhongzhan.github.io/Ivyhongzhan/research/llm-labels-trust-reddit/demo/
- CI verification: [![Research Artifact Verification](https://github.com/ivyhongzhan/genai-trust-reddit-analysis/actions/workflows/verify.yml/badge.svg)](https://github.com/ivyhongzhan/genai-trust-reddit-analysis/actions/workflows/verify.yml)

This repository contains the scripts, frozen aggregate outputs, figures, provenance records, and automated tests for *Pooled Shares Mask Community Reversals in AI Trust Discourse on Reddit*.

## Summary of findings

Using a prespecified re-analysis of five technical Reddit communities (`ChatGPTCoding`, `webdev`, `programming`, `GitHub`, and `compsci`) from the public archive released by Pessianzadeh et al. (2026), the study analyzes the classification archive (8,520 source records; 8,519 with canonical labels) and the separate dimensions archive (4,964 parser-clean records under `Output_gpt-4.1-2025-04-14_few`):

- Pooled shares nearly tie between `Neither` (3,555/8,519, 41.7%) and `Trust` (3,408/8,519, 40.0%), with `Distrust` at 16.8% (1,427/8,519) and `Both` at 1.5% (129/8,519).
- Stratifying by community reverses the pooled ordering: `Trust` leads in `programming` (46.2% vs. 38.8%, +7.4 pp) and `ChatGPTCoding` (43.1% vs. 37.7%, +5.4 pp), while `Neither` leads in `GitHub` (47.6% vs. 35.4%, -12.2 pp), `webdev` (50.4% vs. 32.3%, -18.1 pp), and `compsci` (53.0% vs. 30.5%, -22.5 pp). Across the 5 x 4 table (N = 8,519), Cramer's V = 0.073.
- In the separate dimensions archive (N = 4,964), `Competence` is the most frequent indicator overall (3,506/4,964, 70.6%) and in every community (65.7% in `compsci` to 76.1% in `programming`), followed by `Reliability` (49.4%) and `Familiarity` (45.2%).
- Half-year stratification covers 2023-H1 through 2025-H1 as the primary window (with 2022-H2 retained as partial context) and explicitly tracks sparse (<20 records) and unavailable community half-years.

The companion 39-community LLM annotation audit (230,567 posts across seven OpenAI configurations and 2,633 matched human validation records) is archived at https://github.com/ivyhongzhan/llm-labels-trust-reddit (Zenodo: https://doi.org/10.5281/zenodo.24649333).

## Main figure

![Pooled and community-level distributions of trust and distrust classifications and dimensions](figures/rq1_figure.png)

Figure 1: Pooled and community-specific distributions of released classification labels (N = 8,519) and primary-field dimension indicators (N = 4,964) across the five technical subreddits. Vector PDF: [`figures/rq1_figure.pdf`](figures/rq1_figure.pdf) (320 dpi export: [`figures/rq1_figure_300dpi.pdf`](figures/rq1_figure_300dpi.pdf)).

## Verification and reproduction

Clone the repository and run the package verifier and unit tests (Python 3.10+, standard library only for verification):

```bash
git clone https://github.com/ivyhongzhan/genai-trust-reddit-analysis.git
cd genai-trust-reddit-analysis
python3 scripts/verify_package.py
python3 -m unittest discover -s tests -v
```

`scripts/verify_package.py` checks 12 frozen file hashes, reported counts and shares, and temporal reporting boundaries. Note that a complete raw-data-to-paper rerun was not established in this lightweight verification command alone; see [`reproduce.md`](reproduce.md) and [`docs/PUBLIC_REPRODUCTION.md`](docs/PUBLIC_REPRODUCTION.md) for the public source-ZIP reproduction workflow (source dataset: https://doi.org/10.5281/zenodo.20331918).

## Repository layout

- `paper.pdf`: current JCSS manuscript PDF.
- `scripts/`: analysis scripts and `verify_package.py`.
- `results/`: frozen aggregate statistics and temporal cell ledgers.
- `figures/`: main and temporal figures (PNG and PDF).
- `provenance/`: freeze records, source chain, and methodological logs.
- `tests/`: automated unit tests.
- `data/README.md`, `environment.yml`, `reproduce.md`: data availability, environment spec, and reproduction boundaries.
