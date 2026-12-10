# TRGN 599 Module 3 · ESMFold CAMEO partial reproduction

This project estimates one endpoint from Lin et al., *Science* (2023), Fig. 2B, using the authors' ESMFold v0 checkpoint on three public CAMEO targets. The paper reports 0.83 mean TM-score across 194 targets.

## Run locally in VS Code

1. Open the **assignment3** folder in VS Code with the Python and Jupyter extensions.
2. Open **ESMFold_CAMEO.ipynb**. Click **Select Kernel**, choose **Python Environments**, then choose **.venv/bin/python**.
3. Click **Run All**. The three predictions, per-target scores and summary are written to **outputs/**. The notebook also displays the observed and published means.

The environment and model files were prepared on this Mac. To recreate the environment on another Apple Silicon Mac, use Python 3.11.8 or newer within the 3.11 series, then run these commands from the project folder before selecting its kernel.

```sh
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Allow about 9 GB for model files and dependencies. A fresh run fetches the weights and pinned OpenFold source from upstream. The notebook applies two Python 3.11 dataclass compatibility edits to the fair-esm installation in the selected virtual environment. Run from a dedicated environment.

## Data and scoring

The [public CAMEO index archived by EigenFold](https://github.com/bjing2016/EigenFold/blob/master/splits/cameo2022_orig.csv) contains 194 rows for April 1 through June 25, 2022 inclusive, matching the paper's count and date window. Three short human protein targets were fixed before inference as a convenience sample. Their target IDs, author chain IDs and lengths are in `data/targets.csv`. The bundled experimental mmCIF files come from RCSB PDB ([7MNK](https://www.rcsb.org/structure/7MNK), [7UW7](https://www.rcsb.org/structure/7UW7), [7O0B](https://www.rcsb.org/structure/7O0B)). The notebook verifies each sequence length against CAMEO and scores predicted Cα coordinates against the available experimental Cα coordinates from model 1.

Scores are computed with [tmtools](https://github.com/jvkersch/tmtools), normalized to resolved reference length, and averaged with equal target weights. This is a small-subset comparison with the published aggregate. Target selection, local CPU execution and the local scoring implementation are documented deviations.

[Paper](https://doi.org/10.1126/science.ade2574) · [Author code and checkpoints](https://github.com/facebookresearch/esm)
