# Triathlon Analysis

Statistical analysis of Ironman and 70.3 race results, from exploratory athlete profiles to robust residual models for reviewing unusual records.

**Start with [Chasing Ghosts in Ironman Data](https://medium.com/@jan.busse/chasing-ghosts-in-ironman-data-d878347f4321) and the [flagship notebook](notebooks/05_chasing_ghosts_flagship.ipynb).** The analysis separates event/course context, record-integrity issues and unusual but plausible performance profiles.

## Methods and interpretation

- **Robust Huber regression** models each leg's within-event relative performance from the other legs and division indicators, separately by distance and gender.
- **Median/MAD residual analysis** centers residuals on the training median and scales them by 1.4826 × MAD, with a standard-deviation fallback when MAD is unusable.
- **Event-grouped validation** uses `GroupKFold` with `event_id` and reports held-out MAE and R² separately from training fit.
- **Sensitivity analyses** examine threshold choices and PRO/non-PRO or division-group specifications.
- **Exploratory clustering** uses k-means with elbow and silhouette diagnostics to describe performance profiles; it does not establish stable athlete types or individual development.

Flags are prompts for review, not proof of data errors or misconduct. Event grouping does not separate athletes who compete in several events. Residual thresholds fitted on training data are not independent validation of every flagged row; `model_confidence` is a heuristic, not a calibrated probability. Course variation, incomplete timing data, selection and repeated athletes limit interpretation. Overall time includes split times, so split/overall associations do not estimate the effect of reallocating training.

## Notebooks and published articles

Read the flagship first for the most complete workflow. For the earlier exploratory sequence, follow 01 → 02 → 03; each notebook has its own setup cells.

| Notebook | Focus | Published article |
|---|---|---|
| [05 — Chasing Ghosts](notebooks/05_chasing_ghosts_flagship.ipynb) | Event context, integrity checks, Huber models, grouped validation and sensitivity | [Chasing Ghosts in Ironman Data](https://medium.com/@jan.busse/chasing-ghosts-in-ironman-data-d878347f4321) |
| [01 — Archetypes](notebooks/01_archetypes.ipynb) | Exploratory k-means profiles and group comparisons | [What kind of triathlete are you?](https://medium.com/@jan.busse/what-kind-of-triathlete-are-you-data-driven-athlete-profiles-7a4714769107) |
| [02 — Leg importance](notebooks/02_leg_importance.ipynb) | Correlations and standardized regression coefficients; reported R² is in-sample | [Quantifying leg importance in Ironman races](https://medium.com/@jan.busse/swim-bike-or-run-which-matters-most-for-ironman-success-6d8acbebd1d5) |
| [03 — Leg anomalies](notebooks/03_leg_anomalies.ipynb) | Earlier exploratory checks; use 05 for the developed review workflow | — |

## Data access and reproduction

Race results were used with permission from [Coach Cox](https://www.coachcox.co.uk/). The source CSV collection is **not included** in this repository; access and permission for a new use must be obtained separately. This repository does not grant rights to redistribute those data.

The notebooks expect one CSV per event under `Path.home() / "coachcox_results_csv"`. Filenames encode race, four-digit year, event identifier and distance, for example `ironman70.3aix-en-provence2011__1181.csv`. The loader derives `race`, `year`, `event_id` and `distance` from these names. Expected fields include `Finish` (`FIN` for finishers), `gender`, `Division`, `Overall Time`, `Swim Time`, `Bike Time`, `Run Time`, `Transition 1 Time`, `Transition 2 Time`, and the leg-specific gender ranks used in the rank checks. Consult each notebook's loading and feature cells for its exact schema and filtering rules.

Execution requires Python/Jupyter with NumPy, pandas, Matplotlib and scikit-learn, plus the repository's [tri_utils.py](tri_utils.py) where imported. No pinned execution environment or input-data snapshot is published. With authorized compatible data, review the setup/output paths and run the chosen notebook in cell order; historical outputs are not a guarantee of identical results with different data or library versions.

**Documentation update — 2026-12-04:** notebooks and models were not changed or rerun for this update. The public code and retained outputs can be inspected without access to the original CSVs; a complete independent reproduction requires those inputs.
