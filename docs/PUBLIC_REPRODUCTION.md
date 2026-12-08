# Reproducing Results from the Public Zenodo Archives

`scripts/reproduce_public.py` regenerates the numerical tables and figures directly from Version 2 of the public Zenodo source release ([DOI: 10.5281/zenodo.20331918](https://doi.org/10.5281/zenodo.20331918)).

## 1. Download source ZIPs

Download the two source archives into a local directory outside this repository checkout:

```sh
mkdir -p /path/to/source-zips
curl --fail --location -o /path/to/source-zips/Trust_Classification_json.zip 'https://zenodo.org/api/records/20331918/files/Trust_Classification_json.zip/content'
curl --fail --location -o /path/to/source-zips/Dimensions_of_Trust_json.zip 'https://zenodo.org/api/records/20331918/files/Dimensions_of_Trust_json.zip/content'
```

Expected SHA256 digests verified prior to extraction:

- `Trust_Classification_json.zip`: `270cea2a422d2930390a368f0049f34bf9566799583d218f6374ee84723458a7`
- `Dimensions_of_Trust_json.zip`: `0bc2664683b0987c054be3bb172bf4e14a86c9bd8e4a7bf3e325e653cc057ffb`

## 2. Set up Python environment and run

Create the environment from `environment.yml` (or Python 3.9 venv) and execute `scripts/reproduce_public.py` pointing to a fresh output directory outside the repository:

```sh
python3.9 -m venv /path/to/venv
/path/to/venv/bin/python -m pip install numpy==2.0.2 matplotlib==3.9.4 PyMuPDF==1.26.5 Pillow==11.3.0
/path/to/venv/bin/python scripts/reproduce_public.py \
  --zip-dir /path/to/source-zips \
  --output-dir /path/to/output-run
```

Keep `/path/to/output-run` local rather than committing it to git, as it extracts the raw post records from the Zenodo archives during intermediate steps. The script writes `report.json` with checksum and cell comparison results alongside the regenerated CSV tables and PDF figures.
