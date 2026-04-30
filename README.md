# Statistics and Modelling of DNA Replication in *Saccharomyces cerevisiae* and *Arabidopsis thaliana*

A computational study of where DNA replication starts along chromosomes, and whether those start sites are randomly placed or constrained by biology.

**Author:** Aryan Rajput
**Context:** MSc Data Science dissertation, University of Aberdeen (2025)
**Status:** Near-final public version. The pipeline runs end to end and the directional findings below are stable. Replicate-stability analysis and the final per-species ranking are still being completed. Updated figures and a results table will be added once that work is finished.

---

## Project Overview

DNA replication starts at specific points along chromosomes. These points are called **replication origins**. A long-standing question in molecular biology is whether origins are scattered randomly along the genome, or whether biological mechanisms force them to be spaced apart from each other.

This project answers that question quantitatively for two organisms, baker's yeast and the model plant *Arabidopsis thaliana*, by:

1. extracting origin coordinates from published genomic datasets,
2. measuring distances between adjacent origins,
3. simulating five different stochastic models of where origins could fall,
4. comparing each model's simulated spacing distribution against the real data using multiple statistical metrics,
5. ranking models per species using a weighted scoring system.

## Research Question

> Are DNA replication origins placed randomly along chromosomes, or is there a biological spacing constraint that prevents them from being too close together?

## Organisms Studied

- *Saccharomyces cerevisiae* (budding yeast). 16 chromosomes, around 12 Mb genome.
- *Arabidopsis thaliana* (thale cress). 5 chromosomes, around 135 Mb genome.

## Methods

Five spatial models were simulated and compared against observed origin spacing.

| Model | Description |
|---|---|
| **Uniform** | Origins placed independently and uniformly at random along each chromosome. |
| **Global-Avg** | Uniform placement subject to a single global minimum-spacing threshold. |
| **Local-Avg** | Uniform placement with a per-chromosome minimum-spacing threshold. |
| **Segmented** | Chromosomes divided into segments, each with its own spacing rule. |
| **Mixture-Exclusion** | Gaps drawn from a fitted mixture distribution combined with a hard exclusion zone around each origin. This is the most biologically realistic of the five. |

## Analytical Workflow

1. Load yeast origin data (`cerevisiae-data.csv`) and chromosome lengths (`chromosome_length.csv`).
2. Load Arabidopsis origin data (`arabidopsis-NIHMS257669-supplement-T1.txt`) and chromosome lengths (`at_chr_df.csv`).
3. Compute origin midpoints and adjacent-origin gap distributions per chromosome.
4. Simulate each of the five models for both species.
5. Score every (model, species) pair on multiple distributional and biological metrics.
6. Combine metrics into a weighted score and rank models.

## Metrics Used

Each model is judged on how closely its simulated spacing distribution matches the observed one. The metrics used are:

- **Kolmogorov-Smirnov distance (KS D)**, the maximum gap between two empirical CDFs.
- **Anderson-Darling A²**, a distributional distance weighted toward the tails.
- **Wasserstein W₁**, the earth-mover's distance between two distributions.
- **Higher-order spacings** (k = 2, 3), distances between every k-th origin rather than just neighbours.
- **Per-chromosome median goodness-of-fit**, robustness across chromosomes.
- **Small-gap suppression metric (lower-tail AUC)**, how well a model captures the absence of very short gaps. The absence of short gaps is the biological signature of an exclusion zone.

These are combined into a weighted score that produces a winner table per species.

## Key Skills Demonstrated

- Working with real biological coordinate data and cleaning it into a usable form
- Building stochastic simulation models from biological hypotheses
- Comparing distributions with multiple complementary statistical tests
- Designing a weighted scoring system to combine metrics into a single ranking
- Translating a quantitative result back into a biological interpretation
- End-to-end reproducible analysis in Python (NumPy, SciPy, pandas, matplotlib, seaborn)

## Directional Findings (stable so far)

Two findings are stable across all the work done so far:

1. Uniform random placement is a poor fit for both yeast and Arabidopsis. Real origins are clearly *not* placed independently at random.
2. Spacing-constrained models fit substantially better than uniform random across the three core distributional metrics (KS, AD, Wasserstein).

Taken together, the data are consistent with a real biological constraint that prevents origins from firing too close together, rather than with random placement.

What is not yet final is the exact ranking between the constrained models (Global-Avg, Local-Avg, Segmented, Mixture-Exclusion) within each species. Replicate-stability analysis is in progress to quantify how much the per-species winner shifts between simulation runs. The final results table and updated figures will be added once that work is complete.

## Project Status

This is the public near-final version. The full pipeline runs and the directional findings are stable. Outstanding work, not yet in this repo:

- Replicate simulations to quantify run-to-run variability and per-model "win percentages"
- Bootstrap confidence intervals on the ranking
- Final figures (radar, bar grid, normalised heatmap) regenerated from the replicate-aggregated results
- Stronger biological validation of the fitted exclusion-zone parameters
- Splitting reusable functions out of the notebook into `src/` modules

## Repository Structure

```
dna-replication-origin-spacing/
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
├── notebooks/
│   └── statistics_of_dna_replication.ipynb
├── data/
│   ├── README.md
│   └── raw/
│       ├── cerevisiae-data.csv
│       ├── chromosome_length.csv
│       ├── arabidopsis-NIHMS257669-supplement-T1.txt
│       └── at_chr_df.csv
└── results/
    └── README.md
```

## Figures

Figures from the finalised analysis (radar plots, bar grid of raw metrics, normalised heatmap) will be added once the replicate-stability work is complete, so that what is shown matches the final results table. The notebook regenerates all figures from scratch if you run it in the meantime.

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/dna-replication-origin-spacing.git
cd dna-replication-origin-spacing

# 2. Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate          # macOS/Linux
.venv\Scripts\activate             # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Open the notebook
jupyter notebook notebooks/statistics_of_dna_replication.ipynb
```

Run the notebook top to bottom. All file paths are relative to the repo root.

## Requirements

Tested with **Python 3.10+**. Core dependencies:

- numpy
- pandas
- scipy
- matplotlib
- seaborn
- biopython
- jupyter

See `requirements.txt` for the full list.

## Limitations

- The Arabidopsis origin dataset (Costas et al., 2011) is older than the yeast OriDB data and reflects a smaller set of confirmed origins. This limits per-chromosome statistical power for that species.
- Replicate-level uncertainty is not yet reported in this version. The current rankings reflect a single simulation run per model. Small reorderings between runs are possible, and quantifying that is the main outstanding piece of work.
- Fitted Mixture-Exclusion parameters are not yet biologically interpreted. Comparing the exclusion zone against known molecular footprints of the replication machinery would be a natural next step.
- The chromosome-length file for Arabidopsis (`at_chr_df.csv`) is the only derived input shipped here. The full reference FASTA is excluded to keep the repo lightweight, and is not needed to reproduce any of the analyses in the notebook.

## Data Sources

- **Yeast origins:** OriDB-derived origin annotations (`cerevisiae-data.csv`), with chromosome lengths from RefSeq.
- **Arabidopsis origins:** Costas et al. (2011), *Genome-wide mapping of Arabidopsis thaliana origins of DNA replication and their associated epigenetic marks*, Supplementary Table 1.
- **Arabidopsis chromosome lengths:** TAIR10 / GCA_000001735.2.

## License

Released under the MIT License. See `LICENSE`.

## Author

**Aryan Rajput**, MSc Data Science, University of Aberdeen (2025).
Open to data and analytics roles. Feedback and questions welcome via GitHub Issues.
