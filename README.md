# Lectures 2026

Course materials: Jupyter notebooks with exercises and solutions, plus the datasets they use.
New lectures will be added as the course goes on.

## Repository structure

```
Lecture2026/
├── Datasets/
│   ├── penguins.csv
│   ├── titanic.csv
│   ├── icecream_sharks.csv
│   ├── berkeley_admissions.csv
│   ├── galton_heights.csv
│   ├── anscombe.csv
│   ├── e18_mouse_brain_counts.npz
│   ├── e18_mouse_brain_genes.csv
│   ├── visiumhd_mouse_brain_cortex_2um.npz
│   ├── visiumhd_mouse_brain_gene_means.csv
│   ├── bbbc039_nuclei.npz
│   ├── human_mitosis.npz
│   └── bloodmnist_64_subset.npz
├── Lecture1/
│   ├── exercises_eda.ipynb
│   └── solutions_eda.ipynb
├── Lecture2/
│   ├── exercises_signal_noise.ipynb
│   ├── solutions_signal_noise.ipynb
│   └── PLAN.md
├── Lecture3/
│   ├── exercises_sampling.ipynb
│   ├── solutions_sampling.ipynb
│   └── PLAN.md
├── Lecture4/
│   ├── exercises_image_filters.ipynb
│   ├── solutions_image_filters.ipynb
│   └── PLAN.md
├── Lecture5/
│   ├── exercises_segmentation.ipynb
│   ├── solutions_segmentation.ipynb
│   └── PLAN.md
└── environment.yml
```

## Getting started

You need Python 3 with `numpy`, `pandas`, `scipy`, `matplotlib`, `scikit-image`, `scikit-learn` and Jupyter.
The recommended way is an environment created from [environment.yml](environment.yml) with **micromamba**
(a small, fast, single-file version of conda), or with conda/mamba if you already have them.

### Option A — micromamba (recommended on a laptop)

**1. Install micromamba** (once).

```bash
# Linux and macOS (also inside WSL on Windows)
"${SHELL}" <(curl -L micro.mamba.pm/install.sh)
```

Accept the defaults, then **close and reopen the terminal**. On Windows (PowerShell):

```powershell
Invoke-Expression ((Invoke-WebRequest -Uri https://micro.mamba.pm/install.ps1 -UseBasicParsing).Content)
```

Check that it works with `micromamba --version`.

**2. Create the course environment** from the repository folder:

```bash
cd Lecture2026
micromamba env create -f environment.yml
micromamba activate lectures2026
```

**3. Later updates**: when `environment.yml` changes (for example when a new lecture adds a package):

```bash
micromamba env update -n lectures2026 -f environment.yml
```

**4. Optional, for Lecture 5, Exercise 5** — the deep-learning segmentation model Cellpose (CPU only, no GPU needed):

```bash
micromamba install -n lectures2026 -c conda-forge "cellpose=3.1" pytorch-cpu
```

### Option B — conda or mamba

The same commands, with `conda` or `mamba` instead of `micromamba`:

```bash
conda env create -f environment.yml      # or: mamba env create -f environment.yml
conda activate lectures2026
conda env update -n lectures2026 -f environment.yml --prune
```

### Running the notebooks in VS Code

1. Install the **Python** and **Jupyter** extensions (Microsoft).
2. Open the repository folder (`File → Open Folder…`), then open a notebook.
3. Click **Select Kernel** (top right) → **Python Environments…** → choose `lectures2026`.
4. If it does not appear (common with micromamba), open the command palette (`Ctrl+Shift+P`), run
   **Python: Select Interpreter** → **Enter interpreter path…** and paste the path of the environment's Python:
   - Linux / macOS: `~/micromamba/envs/lectures2026/bin/python` (or `~/.local/share/mamba/envs/…`; find it
     with `micromamba env list`);
   - Windows: `%USERPROFILE%\micromamba\envs\lectures2026\python.exe`.

   Then reload the window (`Developer: Reload Window`) and select the kernel again.

If the **Python: Select Interpreter** command does not exist, the Python extension is not installed (step 1).

VS Code runs a notebook with its own folder as the working directory, which is what the notebooks expect.

### Running the notebooks with Jupyter

```bash
micromamba activate lectures2026      # or: conda activate lectures2026
jupyter notebook
```

Open the notebooks from their own lecture folder. They load data with relative paths
(`../Datasets/...`), so the working directory must be the lecture folder.

## Lectures

### Lecture 1 — EDA and basic programming by decomposition

An introduction to **exploratory data analysis (EDA)** with pandas, built around one way of
working: **break the problem down before writing code**. Each question is split into a tree of
smaller sub-problems (*functional decomposition*, *top-down design*, *stepwise refinement*,
Wirth 1971) until every leaf is small enough to become one function. A "root" function then
calls the leaves in order.

| Notebook | Content |
|---|---|
| [exercises_eda.ipynb](Lecture1/exercises_eda.ipynb) | Questions, decomposition trees and function stubs (`# TODO`) to complete |
| [solutions_eda.ipynb](Lecture1/solutions_eda.ipynb) | A reference solution for each exercise, with a statistical explanation and references for each trap in Exercise 6 |

Exercises:

1. **Is the dataset ready for analysis?** (penguins): shape, column types, missing values, duplicates.
2. **Descriptive statistics by group** (penguins): count, mean, median and standard deviation of body mass by species and sex.
3. **Look before you conclude** (penguins): bill length vs. bill depth, overall and within each species (Simpson's paradox).
4. **Who survived?** (titanic): survival rate by sex, by class and by sex × class, with a grouped bar chart.
5. **A small complete pipeline** (titanic): students draw the tree themselves and build `clean → add_features → summarize`, dealing with missing ages, age groups and family size.
6. **Statistical traps**: four short cases where the data seem to say one thing and say another.
   - 6a, *Do ice creams cause shark attacks?* Correlation ≠ causation: a confounder, stratification and partial correlation.
   - 6b, *Did Berkeley discriminate against women?* Simpson's paradox on aggregated (count) data.
   - 6c, *The cover jinx.* Regression to the mean, with Galton's heights and a simulation of athletes.
   - 6d, *Can you trust summary statistics?* Anscombe's quartet.

Each exercise ends with a discussion question. These have no single right answer and are meant
to be talked through in class.

### Lecture 2 — Signal and noise: from single genes to signatures

Why a single marker gene was enough with bulk data, and why it is not any more with single-cell and spatial
data (Visium HD): few molecules per cell or bin mean that **zero is the most likely reading** even for an
expressed gene, so information must be pooled across genes (signatures), space (bins, smoothing) or cells
(clusters, pseudobulk). Teaching notes: [Lecture2/PLAN.md](Lecture2/PLAN.md).

| Notebook | Content |
|---|---|
| [exercises_signal_noise.ipynb](Lecture2/exercises_signal_noise.ipynb) | Questions, decomposition trees and function stubs |
| [solutions_signal_noise.ipynb](Lecture2/solutions_signal_noise.ipynb) | Reference solutions with comments and references |

Exercises:

1. **How many molecules do you need to see a gene?** (simulation): detection 1 − e^(−λ) and CV ≈ 1/√λ, from bulk to a 2 µm bin.
2. **One marker or a signature?** (simulation + E18 cells): separability vs number of markers and depth; how often *Pax6* is zero in progenitor-like cells.
3. **Zeros in real data: dropout or sampling?** (E18 cells): observed zeros vs Poisson / negative binomial.
4. **Visium HD: resolution against signal**: aggregating 2 µm bins to 4–32 µm; single gene vs signature maps; split-half reliability by count splitting.
5. **Populations come from single-cell data** (Visium HD): label transfer with atlas signatures, with and without smoothing.
6. **Analysis traps**: 6a depth and normalisation, 6b double dipping, 6c pseudoreplication, 6d spillover in spatial data.

### Lecture 3 — Sampling in time, space and populations

Every dataset is a sample at nested levels (time point → organoid/batch → section → cell or bin → molecules).
At which level are we replicating, and at which level do we want to generalise?
Teaching notes: [Lecture3/PLAN.md](Lecture3/PLAN.md).

| Notebook | Content |
|---|---|
| [exercises_sampling.ipynb](Lecture3/exercises_sampling.ipynb) | Questions, decomposition trees and function stubs |
| [solutions_sampling.ipynb](Lecture3/solutions_sampling.ipynb) | Reference solutions with comments and references |

Exercises:

1. **The peak that wasn't there** (simulation): transient expression and sparse time courses.
2. **How old is this organoid?** (simulation): calendar age vs transcriptomic age against a fetal reference.
3. **Pseudotime from a snapshot** (simulation): PC1 vs kNN-graph pseudotime, with and without the intermediate states.
4. **A slice of an organoid** (simulation): how many ventricular-like rosettes a 2D section shows.
5. **Neighbouring bins are not independent** (simulation + Visium HD): false positives with bins as units; Moran's I.
6. **How many cells do I need?**: sampling rare populations.
7. **Population traps**: 7a compositional data, 7b cells vs organoids, 7c batch confounded with condition, 7d dissociation bias.

Further reading for Lectures 2 and 3: [Single-cell best practices](https://www.sc-best-practices.org/).

### Lecture 4 — Image analysis I: from pixels to filters

A microscopy image is a measurement: a matrix of photon counts. Histograms, intensity transformations
(stretch, gamma, log, histogram equalisation, CLAHE), photon noise (the same √λ as UMIs), spatial filters
(convolution by hand, mean, Gaussian, median, Sobel, Laplacian), a first look at the frequency domain
(spectrum, convolution theorem, notch filter for periodic noise) and acquisition traps.
Teaching notes: [Lecture4/PLAN.md](Lecture4/PLAN.md).

| Notebook | Content |
|---|---|
| [exercises_image_filters.ipynb](Lecture4/exercises_image_filters.ipynb) | Questions, decomposition trees and function stubs |
| [solutions_image_filters.ipynb](Lecture4/solutions_image_filters.ipynb) | Reference solutions with comments and references |

Exercises:

1. **An image is a matrix of counts**: data type, bits used, histogram, display range.
2. **Intensity transformations**: point operations and histogram equalisation built from the cumulative histogram.
3. **Photons are counts too**: photon-limited imaging and SNR ≈ √λ.
4. **Spatial filtering**: convolution by hand; which filter for which noise; the optimal amount of smoothing.
5. **A first look at the frequency domain**: spectra, low-pass by FFT, removing periodic noise with a notch filter.
6. **Image traps**: 6a measuring after display transformations, 6b saturation, 6c uneven illumination and flat-field correction.

### Lecture 5 — Image analysis II: from pixels to objects

Segmentation (Otsu by hand, connected components, watershed, the pre-trained deep-learning model Cellpose),
object-level evaluation against a ground truth (IoU matching, precision, recall, F1), features and
recognition (one nucleus or a clump; eight types of blood cells from hand-crafted features vs raw pixels).
Teaching notes: [Lecture5/PLAN.md](Lecture5/PLAN.md).

| Notebook | Content |
|---|---|
| [exercises_segmentation.ipynb](Lecture5/exercises_segmentation.ipynb) | Questions, decomposition trees and function stubs |
| [solutions_segmentation.ipynb](Lecture5/solutions_segmentation.ipynb) | Reference solutions with comments and references |

Exercises:

1. **Thresholding: Otsu by hand**, compared with Li and triangle (Dice against the ground truth).
2. **From a mask to objects**: cleaning, connected components, counting.
3. **Splitting touching nuclei: the watershed**, and the effect of `min_distance`.
4. **How good is a segmentation?** IoU matching, precision, recall and F1 on 8 images.
5. **Cellpose** (optional, needs the extra install): the same evaluation for a pre-trained deep-learning model.
6. **Measuring objects: one nucleus or a clump?** `regionprops` features and a simple rule.
7. **Recognising blood cells**: random forest on raw pixels vs hand-crafted features; confusion matrix.
8. **Evaluation traps**: 8a the IoU threshold decides the winner, 8b accuracy on a rare class.

## Datasets

### `penguins.csv` — Palmer Penguins

344 penguins from three species, observed on three islands of the Palmer Archipelago
(Antarctica) between 2007 and 2009. The data were collected by Dr. Kristen Gorman and the
Palmer Station LTER, and published in the `palmerpenguins` package (Horst, Hill & Gorman, 2020).

| Column | Description |
|---|---|
| `species` | Adelie (152), Gentoo (124), Chinstrap (68) |
| `island` | Biscoe, Dream, Torgersen |
| `bill_length_mm` | Bill (culmen) length, mm |
| `bill_depth_mm` | Bill (culmen) depth, mm |
| `flipper_length_mm` | Flipper length, mm |
| `body_mass_g` | Body mass, g |
| `sex` | `male` / `female` |
| `year` | Year of observation (2007–2009) |

Missing values are coded as `NA`: 2 rows have no measurements at all, and 11 rows have no `sex`.

### `titanic.csv` — Titanic passengers

891 passengers of the RMS Titanic (the training set of the well-known Kaggle competition, in the
version shipped with `seaborn`). Several columns repeat the same information in a different form.
Exercise 4 asks about this on purpose.

| Column | Description |
|---|---|
| `survived` | 1 = survived, 0 = died (342 survivors) |
| `pclass` | Ticket class: 1, 2, 3 |
| `sex` | `male` / `female` |
| `age` | Age in years (177 missing, about 20%) |
| `sibsp` | Number of siblings/spouses aboard |
| `parch` | Number of parents/children aboard |
| `fare` | Ticket fare |
| `embarked` | Port of embarkation: S, C, Q (2 missing) |
| `class` | Same as `pclass`, as text (First, Second, Third) |
| `who` | `man`, `woman`, `child` |
| `adult_male` | True for adult men |
| `deck` | Cabin deck, A–G (688 missing) |
| `embark_town` | Same as `embarked`, as text (Southampton, Cherbourg, Queenstown) |
| `alive` | Same as `survived`, as text (`yes` / `no`) |
| `alone` | True if travelling with no family (`sibsp + parch == 0`) |

### `icecream_sharks.csv` — Ice creams and shark attacks (synthetic)

261 weeks (2020–2024) for a fictional seaside town. The data are **synthetic**: temperature drives both
ice-cream sales and the number of swimmers, and only swimmers affect shark attacks. Used in Exercise 6a.

| Column | Description |
|---|---|
| `week` | Week start date (Monday) |
| `mean_temperature_c` | Mean temperature, °C |
| `ice_creams_sold` | Ice creams sold in the week |
| `estimated_swimmers` | Estimated number of swimmers |
| `shark_attacks` | Number of shark attacks |

### `berkeley_admissions.csv` — UC Berkeley graduate admissions, 1973

Applications to the six largest departments of UC Berkeley in fall 1973 (4526 applicants), from
Bickel, Hammel & O'Connell (1975). The data are **aggregated**: each row is a count, not a person.
Used in Exercise 6b.

| Column | Description |
|---|---|
| `outcome` | `admitted` / `rejected` |
| `gender` | `M` / `F` |
| `department` | A–F (anonymized) |
| `n` | Number of applicants in that cell |

### `galton_heights.csv` — Galton's parent and child heights, 1886

928 parent–child pairs from Francis Galton's study of hereditary stature, converted from inches to cm.
Female heights were scaled by 1.08 by Galton, and the values are rounded into classes. Used in Exercise 6c.

| Column | Description |
|---|---|
| `midparent_height_cm` | Mean height of the two parents, cm |
| `child_height_cm` | Height of the adult child, cm |

### `anscombe.csv` — Anscombe's quartet

Four datasets of 11 (x, y) points each, with nearly identical summary statistics and very different
shapes (Anscombe, 1973). Used in Exercise 6d.

| Column | Description |
|---|---|
| `dataset` | `I`, `II`, `III`, `IV` |
| `x`, `y` | Coordinates of the point |

### `e18_mouse_brain_*` — 1,301 cells from an E18 mouse brain

10x Genomics public dataset *1k Brain Cells from an E18 Mouse* (Chromium v3): cells from the cortex,
hippocampus and ventricular zone of an embryonic day 18 mouse. Genes detected in fewer than 10 cells were
removed. Used in Lecture 2.

| File | Content |
|---|---|
| `e18_mouse_brain_counts.npz` | Sparse UMI count matrix, cells × genes (load with `scipy.sparse.load_npz`) |
| `e18_mouse_brain_genes.csv` | Gene symbols, in the column order of the matrix |

### `visiumhd_mouse_brain_*` — Visium HD, adult mouse brain

10x Genomics public dataset *Visium HD Mouse Brain* (fresh frozen, coronal section). Used in Lectures 2 and 3.

| File | Content |
|---|---|
| `visiumhd_mouse_brain_cortex_2um.npz` | A 1.7 × 1.7 mm crop (striatum → white matter → cortex → pia) at the native 2 µm bin size, 67 marker genes. Arrays: `data`, `indices`, `indptr`, `shape` (sparse CSR matrix bins × genes), `row`, `col` (bin position in the crop), `total_counts` (UMIs per bin over **all** genes), `genes`. Load with `np.load` |
| `visiumhd_mouse_brain_gene_means.csv` | For every gene, the mean count per bin over the whole tissue at 2, 8 and 16 µm |

### `bbbc039_nuclei.npz` — BBBC039, U2OS nuclei with ground truth

8 of the 50 test images of the Broad Bioimage Benchmark Collection set **BBBC039** (Caicedo et al. 2019;
Ljosa et al. 2012): fluorescence images of U2OS cell nuclei (Hoechst DNA stain), 520 × 696 pixels, 12-bit camera.
The original masks colour touching nuclei differently; here they are converted to label images. Used in
Lectures 4 and 5. Load with `np.load`.

| Array | Content |
|---|---|
| `images` | 8 × 520 × 696, `uint16` |
| `labels` | 8 × 520 × 696, ground truth: 0 = background, 1, 2, 3… = one integer per nucleus |
| `names` | original file names |

### `human_mitosis.npz` — nuclei in mitosis

The `human_mitosis` example image of scikit-image (`skimage.data.human_mitosis`): fluorescence image of human
cell nuclei, some in mitosis, 512 × 512, 8-bit. Used in Lecture 4. Array: `image`.

### `bloodmnist_64_subset.npz` — blood cell types

A balanced subset of **BloodMNIST** (MedMNIST v2, Yang et al. 2023; images from Acevedo et al. 2020, CC BY 4.0):
64 × 64 colour images of single cells from peripheral blood smears, 8 classes (basophil, eosinophil,
erythroblast, immature granulocyte, lymphocyte, monocyte, neutrophil, platelet). 100 images per class from the
original training split and 40 per class from the original test split. Used in Lecture 5.

| Array | Content |
|---|---|
| `train_images`, `test_images` | N × 64 × 64 × 3, `uint8` RGB |
| `train_labels`, `test_labels` | class index 0–7 |
| `classes` | class names, in index order |

## Author

Emanuele (Carlo) Villa — [carlo.villa@unimi.it](mailto:carlo.villa@unimi.it)
