# PUSL3123 - Assessment 1: Set Exercises (CIFAR-10)

Neural-network experiments on CIFAR-10 using PyTorch: MLP vs CNN, regularisation
(dropout / data augmentation) and the effect of model width and depth.

## Contents

| File | Exercise |
|---|---|
| `Exercise1_MLP.ipynb` | Ex1 - 3-layer MLP, training/validation loss plots, train/val/test performance |
| `Exercise2_CNN.ipynb` | Ex2 - 3-layer CNN vs MLP (accuracy, loss, parameter counts, learned filters) |
| `Exercise3_Regularisation.ipynb` | Ex3 - baseline CNN vs dropout vs data augmentation vs both |
| `Exercise4_Width_Depth.ipynb` | Ex4 - 3 widths + 3 depths of the CNN (six variants) |
| `requirements.txt` | Python dependencies |
| `results/` | Figures, CSV and JSON files written by the notebooks (used in the report) |

## Setup

Python 3.10+ is recommended.

```bash
cd assessment1
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

CIFAR-10 is downloaded automatically by `torchvision` into `./data` on the first run
(internet connection needed, ~170 MB). The `data/` folder is not part of the submission.

## Running the notebooks

1. Start Jupyter from inside the `assessment1/` folder (outputs are written to `./results`).
2. Open each notebook and choose **Kernel > Restart & Run All**. The notebooks are independent
   and can be run in any order; each one is self-contained.
3. Quick smoke test with fewer epochs: `EPOCHS=1 jupyter notebook` (Windows PowerShell:
   `$env:EPOCHS=1; jupyter notebook`). Leave it unset (20 epochs) to reproduce the reported results.

## Experimental setup (identical in all notebooks)

- Data: standard CIFAR-10 partitions - 50,000 training images split into 45,000 train / 5,000
  validation (fixed split, seed 42); the 10,000-image test set is never used for training,
  tuning or model selection.
- Optimiser Adam (lr = 1e-3), batch size 128, 20 epochs, cross-entropy loss.
- The best epoch is chosen on **validation** accuracy; test accuracy is only reported.
- Random seed 42 in all experiments.

## Reproducibility notes

- Reported results were produced on **Google Colab (Tesla T4 GPU), PyTorch 2.14.1 + CUDA 13.0**.
  Approximate run time on that GPU: Ex1 ~4 min, Ex2 ~8 min, Ex3 ~18 min, Ex4 ~23 min.
  On a CPU (e.g. a laptop) the notebooks run much more slowly (Ex4 can take several hours).
- GPU kernels are not fully deterministic, so a re-run can differ slightly (typically within
  about 0.5 percentage points) even with the same seed. The same baseline CNN therefore shows
  marginally different numbers in Ex2, Ex3 and Ex4.
- Each result table or figure in the report comes from the notebook outputs and `results/` files
  included in this submission.
