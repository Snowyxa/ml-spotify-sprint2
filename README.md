# ML Spotify - Sprint 2

Genre classification with neural networks (covers + audio).

## Folders

| Folder / file | In git? | What |
|---|---|---|
| `notebooks/` | yes | notebooks |
| `splits/` | yes | train / val / test split (csv) |
| `requirements.txt` | yes | packages (without torch) |
| `experiments.csv` | yes | one line per training run |
| `data/` | no | covers and audio (download on each pc) |
| `models/` | no | trained models |

## Setup on a new pc

1. Install the same Python version on every pc.
2. `git clone <repo link>`
3. `python -m venv .venv`
4. Activate the venv
   - Windows: `.venv\Scripts\activate`
   - Linux: `source .venv/bin/activate`
5. Install torch + torchvision for the GPU of this pc (NVIDIA / AMD / CPU).
6. `pip install -r requirements.txt`
7. Check with `pip list` that torch is still the right version.
8. Download the data into `data/`.
