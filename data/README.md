# Data

This folder contains the raw input data needed to reproduce the analysis.

## Files in `raw/`

### `cerevisiae-data.csv`
Yeast (*Saccharomyces cerevisiae*) replication origin coordinates.

- **Columns:** `chr`, `start`, `end`, `name`, `othernames`, `status`
- **`status`** is one of `Confirmed` or `Likely`. The analysis can be run on `Confirmed` origins only, or on the full set. Both behaviours are demonstrated in the notebook.
- **Source:** OriDB-derived yeast origin annotations.

### `chromosome_length.csv`
Yeast chromosome lengths.

- **Columns:** `chr`, `accession`, `length`
- Used to bound simulated origin coordinates within each chromosome.
- **Source:** RefSeq.

### `arabidopsis-NIHMS257669-supplement-T1.txt`
*Arabidopsis thaliana* replication origin coordinates.

- Tab-separated. Columns include `N`, `ORIGIN NAME`, `CHR`, `START`, `END`, `SIZE`, `MIDPOINT`, `%G+C`, `GENOMIC FEATURE`, `TYPE`, `DISTANCE`, `CLOSEST FEATURE`, `SEQUENCE`.
- **Source:** Supplementary Table 1 of Costas et al. (2011), *Genome-wide mapping of Arabidopsis thaliana origins of DNA replication and their associated epigenetic marks*.

### `at_chr_df.csv`
Arabidopsis chromosome lengths derived from the TAIR10 reference assembly (GCA_000001735.2).

- **Columns:** `chr`, `length`
- **Why this file exists:** the original analysis used the full Arabidopsis reference FASTA solely to read off chromosome lengths. To keep the public repository lightweight, the FASTA is excluded and this two-column summary is shipped instead. Behaviour in the notebook is identical.

## Reproducibility note

All paths in the notebook are relative to the repository root (for example, `data/raw/cerevisiae-data.csv`). If you reorganise the folder layout, update the paths at the top of the notebook accordingly.
