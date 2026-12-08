# Data Sources

This study analyzes public Reddit annotation records released by Pessianzadeh et al. (2026) across five technical subreddits (`ChatGPTCoding`, `webdev`, `programming`, `GitHub`, and `compsci`):

- **Source dataset**: https://doi.org/10.5281/zenodo.20331918
- **Source paper**: https://doi.org/10.1162/TACL.a.744

| Archive | Source records | Labeled records analyzed |
|---|---:|---:|
| Stage 1 classifications | 8,520 | 8,519 (1 missing label in `ChatGPTCoding`) |
| Stage 2 dimensions (`Output_gpt-4.1-2025-04-14_few`) | 4,964 | 4,964 |

This repository distributes derived aggregate tables, figures, and reproduction scripts. Raw Reddit posts are downloaded directly from the Zenodo source record above when running [`docs/PUBLIC_REPRODUCTION.md`](../docs/PUBLIC_REPRODUCTION.md).
