# Results

This folder is a placeholder for analysis outputs that the notebook produces when run end to end. These will include:

- Per-model metric values (KS D, Anderson-Darling A², Wasserstein W₁, higher-order spacings)
- Per-chromosome goodness-of-fit summaries
- The weighted winner table that ranks models per species

In the current near-final version of the project, no static results tables or figures are shipped. This is deliberate. Replicate-stability work is still being completed, and finalised CSV summary tables (`metrics_summary.csv`, `winner_table.csv`, `replicate_stability_summary.csv`) and figures will be added here once they reflect the final analysis.

To regenerate the underlying numbers in the meantime, run `notebooks/statistics_of_dna_replication.ipynb` from start to finish.
