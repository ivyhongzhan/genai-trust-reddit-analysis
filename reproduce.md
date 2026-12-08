# Reproduction and Verification

## Quick verification

Run from the repository root using Python 3.10+:

```bash
python3 scripts/verify_package.py
python3 -m unittest discover -s tests -v
```

`scripts/verify_package.py` checks SHA256 checksums across 12 aggregate result CSVs and figure PDFs, verifies classification and dimension denominators, and confirms half year window coverage (`2023-H1` through `2025-H1`, plus `2022-H2` context).

## Full rerun from public Zenodo ZIPs

To rebuild the numerical tables and figures from the public Zenodo source archives (`Trust_Classification_json.zip` and `Dimensions_of_Trust_json.zip` at https://doi.org/10.5281/zenodo.20331918), see [`docs/PUBLIC_REPRODUCTION.md`](docs/PUBLIC_REPRODUCTION.md).

## Scripts and outputs

- `scripts/reproduce_public.py`: End to end pipeline from public Zenodo ZIP archives to aggregate tables and figures.
- `scripts/reproduce_posthoc_association.py`: Calculates Cramér's *V*, descriptive chi square, and community percentage point differences.
- `scripts/verify_package.py`: Checksum and count verification over committed results.
- `results/`: Summary CSV tables.
- `figures/`: Main and temporal figures.
- `tests/`: Unit tests for archive safety, contingency calculations, and frozen count consistency.
