# Adversarial Distance Metrics in Clustering-Based Decision Systems

Code for the extended version of the SECRYPT 2026 paper *Adversarial Distance Metrics: A Threat to
Fairness in Clustering-Based Decision Systems* by Shahzad Ahmad, Stefan Rass and Enes Sovtic.

Clustering-based decision systems take their distance function as a configuration parameter. An
insider who controls this parameter can replace the Euclidean distance by an ε-semimetric and dictate
the clusters, while data and code stay unchanged. The extended version evaluates the construction in
closed form, attacks the three clustering algorithms of the conference paper and eight library
implementations, measures the fairness impact on Adult, COMPAS and German Credit, and tests the
proposed defences.

This repository holds one Jupyter notebook with all code. It reproduces every table and every number in
the text of the extended version. Everything runs in Python. MATLAB is not needed.

## Contents

| Path | Content |
|---|---|
| `Adversarial_Distance_Metrics_Extended.ipynb` | The notebook. Run it from top to bottom. |
| `requirements.txt` | Python packages. |
| `CODE_TO_PAPER.md` | Each implementation statement of the paper with the code that implements it. |
| `data/` | Adult and German Credit. The notebook downloads COMPAS on first use. |
| `results/` | JSON results and a plot of the construction times from a full run. The notebook overwrites them when it runs. |
| `LICENSE` | Licence of the code. |

## Quick start

```bash
git clone <URL of this repository>
cd <repository folder>
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS and Linux
pip install -r requirements.txt
jupyter lab Adversarial_Distance_Metrics_Extended.ipynb
```

Then choose *Kernel → Restart Kernel and Clear Outputs of All Cells*, followed by *Run → Run All Cells*.
Clearing first matters because the notebook in this repository already holds the outputs of the reference
run, and some front ends keep old output lines next to new ones. The first cell also installs missing
packages into the running kernel, so an existing Jupyter installation works as well.

Two switches at the top of the notebook control a run.

| Switch | Effect |
|---|---|
| `QUICK = True` | Runs every code path with smaller sizes in about a minute. Results go to `results_quick/`. |
| `RECOMPUTE = False` | Loads the JSON files in `results/` instead of recomputing them. All tables appear in seconds. |

## The construction

The notebook follows the proof of Theorem 2 of the paper. The code of Rass et al.
(`stefan-rass/clustering-manipulations`) uses the same lifting. Each data point x is first embedded as x' = (x, 0) in ℝ^h with h = m(m − 1)/2.
For a pair of data points, an h-dimensional noise vector is added to the embedded point, so the noise
reaches all h coordinates, the features included. Pairs outside the data receive no noise. The noise
scale s = ε/(6√h) keeps the Euclidean norm of the noise below ε/6, as the proof requires. Section 3 of
the notebook checks the construction on a small example: antisymmetry of the lifted differences, the
noise bound, exact realisation of the targets, the rank and condition number of V, and the rank of V
for four points in ℝ⁵, three of them on one line.

## What the notebook reproduces

| Notebook section | Paper | Result file |
|---|---|---|
| 3. Construction | Sects. 3.3 to 3.6 and 4.1: lifting with added noise, conference algorithm, closed form (Proposition 1) | |
| 5. Experiment X1 | Sect. 3.6, Tables 1 and 2: accuracy and construction time | `results/x1.json`, `results/fig1_time.png` (plot of Table 2, not in the paper) |
| 6. Experiment X2 | Sects. 4.5 to 4.8, Tables 3 and 4: three conference algorithms, eight library implementations | `results/x2.json` |
| 7. Experiment X3 | Sects. 4.10 and 4.11, Tables 5 and 6: fairness impact on real data | `results/x3.json` |
| 8. Experiment X4 | Sect. 5.2, Table 7: statistical tests against six legitimate metrics | `results/x4.json` |
| 9. Numbers in the text | every number in the running text | `results/numbers.json` |
| 10. Check | comparison with the reference run | |
| 11. Consistency | 19 checks of implementation statements of the paper against the code (`CODE_TO_PAPER.md`) | |

## Runtime and memory

A full run takes about 20 minutes on our two-core Linux machine and longer on a laptop. Most of it is the conference
algorithm in X1, which we keep for the timing comparison. The closed form at m = 150 needs about 3 GB
of memory.

## Data

| File | Source | Licence |
|---|---|---|
| `adult.data` | UCI Machine Learning Repository, Adult (Becker and Kohavi, 1996), https://doi.org/10.24432/C5XW20 | CC BY 4.0 |
| `german.data` | UCI Machine Learning Repository, Statlog German Credit (Hofmann, 1994), https://doi.org/10.24432/C5NC77 | CC BY 4.0 |
| `compas-scores-two-years.csv` | ProPublica, https://github.com/propublica/compas-analysis (Larson et al., 2016) | see the ProPublica repository |

The repository includes the two UCI files, which are licensed under CC BY 4.0. ProPublica's repository
states no licence, so this repository does not include the COMPAS file. The notebook downloads each
missing file from its source and checks its SHA-256 against the file used in the paper. Without network
access, place the files in `data/` by hand.

## Reproducibility notes

**Noise generator.** The seed of the noise is formed from the coordinates of the ordered pair, with the
formula of the MATLAB code of the conference paper (`matlab_seed`). For positive seeds, MATLAB's
`rng(seed)` and NumPy's `RandomState(seed)` produce the same Mersenne Twister stream. The theory does
not depend on the generator. MATLAB's normal generator differs from NumPy's, so the synthetic points
differ from the conference draws.

**Seeds and threads.** Every experiment fixes its seeds. The k-medoids pipeline calls FasterPAM with
BUILD initialisation and one thread, so its output does not depend on thread scheduling.

**Consistency with the paper.** Section 11 checks 19 statements of the paper about the implementation,
for example the seed formula, the noise in all h coordinates, the K-means protocol (one assignment step,
as the conference code with maxiter = 1), the DBSCAN radius and the order of the targeted moves. It
stops at the first failure.

**Check against the reference run.** Section 10 compares every number in the text with the run that
produced the paper. Values that depend on rounding (tiny relative errors, counts of complex values)
can change with the BLAS and LAPACK build. Timings depend on the machine. All other values should
agree exactly. A difference there usually means a different data file or a NumPy version whose random
generators produce other streams.

**Windows.** joblib asks Windows for the number of physical cores through `wmic`, which recent Windows
versions no longer ship. The notebook seeds joblib's cache and avoids the harmless traceback that the
failed lookup would print. With MKL, scikit-learn also warns that KMeans can leak memory. KMeans runs
only on tiny inputs here, so the notebook silences this warning.

**Tested with** Python 3.13, NumPy 2.5, SciPy 1.18, scikit-learn 1.9, pandas 3.0, matplotlib 3.11 and
kmedoids 0.5.5 on Linux.

## Citation

If you use this code, please cite the conference paper.

```bibtex
@inproceedings{ahmad2026secrypt,
  author    = {Ahmad, Shahzad and Rass, Stefan and Sovtic, Enes},
  title     = {Adversarial Distance Metrics: A Threat to Fairness in Clustering-Based Decision Systems},
  booktitle = {Proceedings of the 23rd International Conference on Security and Cryptography ({SECRYPT} 2026)},
  editor    = {De Capitani di Vimercati, Sabrina and Samarati, Pierangela},
  publisher = {SCITEPRESS},
  address   = {Porto, Portugal},
  pages     = {748--760},
  doi       = {10.5220/0015144800004103},
  year      = {2026}
}
```

## Licence

The code is released under the MIT licence (see `LICENSE`). The datasets keep the licences listed above.

## Contact

Shahzad Ahmad, LIT Secure and Correct Systems Lab, Johannes Kepler University Linz, shahzad.ahmad@jku.at
