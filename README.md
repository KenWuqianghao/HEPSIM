# HEPSIM GSoC 2026 Evaluation

ML4SCI – HEP Simulation evaluation task for Google Summer of Code 2026.

## Setup (UV)

```bash
uv venv
source .venv/bin/activate   # or .venv\Scripts\activate on Windows
uv pip install numpy matplotlib scikit-learn
```

If you don't have UV: `pip install uv` or use `pip install -r requirements.txt` instead.

## Run

```bash
jupyter notebook hepsim_gsoc2026_evaluation.ipynb
```

Or run all cells:

```bash
jupyter nbconvert --to notebook --execute hepsim_gsoc2026_evaluation.ipynb
```

## Requirements

- Python 3.10+
- numpy, matplotlib, scikit-learn

The notebook downloads the Pythia 8 QG jets from Zenodo (3164691) on first run if energyflow isn't installed.
