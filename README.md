# Monsoon

DevForge 2026, Track 2 "Multiverse of Monsoon": a digital twin of India's daily weather (32 × 36 grid, 6 channels)
that rolls forward day by day and branches into "what if" runs when a localized shock is applied.

## Setup

```bash
python3 -m venv .venv && . .venv/bin/activate
gh release download v1.0.0 -R OfficialAbhinavSingh/yug-monsoon-kit -D data   # data + team kit
(cd data && sha256sum -c SHA256SUMS.txt)
pip install data/monsoon_r1_kit-1.0.0-py3-none-any.whl -r requirements-train.txt
```

## Run the server

```bash
python serve.py --port 8000
```

## Train

TODO

## Checks before every push

```bash
python scripts/check_repo_rules.py && python scripts/check_server.py
```

## Data

`india_climate_train.nc` (2005–2021) and `stats.json` from the organisers' team kit. ERA5: Hersbach et al. 2020,
Copernicus Climate Change Service, CC BY 4.0.
