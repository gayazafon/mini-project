# AI Usage Documentation

This document records how AI tools were used throughout **Mini-Project #1**, how all AI-assisted outputs were verified, and specific cases where AI suggestions or earlier assumptions were challenged, corrected, or independently checked.

---

## 1. AI Tools Used
- **Google Antigravity (Gemini):** Used interactively step-by-step for Python tutoring (line-by-line explanations of `numpy`, `pandas`, `matplotlib`, Git/GitHub workflow), reviewing and debugging notebooks, implementing Q1 Part D and Q2 Parts D–E, and preparing project documentation.
- **Gemini & Claude (used by team partners):** Used during earlier drafting of Q1 (Parts A–C) and Q2 (Parts A–C) to clarify assignment requirements, check data cleaning logic, and refine explanations.

---

## 2. Tasks Delegated to AI
- **Concept & code explanations:** Explaining core programming and data-science concepts for a beginner (libraries, `Path.mkdir`, list comprehensions, boxplots, ISI, CV, IQR outlier detection, high-leverage points, and `git commit` vs. `git push`).
- **Code review & bug fixing:** Auditing team notebooks for Q1 (Parts A–C) and Q2 (Parts A–C) before finalizing the shared repository.
- **Implementation & visualization:** Writing and refining code for Q1 Part D (4-realization raster comparison and 50-realization stability boxplots) and Q2 Parts D–E (IQR/Z-score outlier audit, sensitivity analysis before/after outlier removal, regression comparison plot, and structured analytical report).
- **Documentation & packaging:** Formatting `README.md`, `requirements.txt`, and `AI_USAGE.md`, and ensuring all figures save into `figures/` and render inline in the notebooks.

---

## 3. Examples of Important AI-Generated Code & Suggestions
- **Q1 Part D stability analysis (`Q1_neural_spikes.ipynb`):** Running 50 independent 5-second realizations per neuron model to quantify trial-to-trial variability (`Firing Rate`, `CV`, `Median ISI`, `Short ISI < 30 ms`) and visualizing them side by side in `figures/q1d_stability_boxplots.png`.
- **Q2 Part D sensitivity analysis (`Q2_laptop_analysis.ipynb`):** Writing a reusable `compute_metrics(sub_df, label)` function to compare Mean, Median, SD, Pearson `r`, Spearman `rho`, and linear regression slope (`np.polyfit`) across the full dataset, excluding only the 64 GB RAM leverage point, and excluding all 28 IQR price outliers (`figures/q2_outliers_impact.png`).
- **Consistent `OpSys_clean` mapping with validation (`Q2_laptop_analysis.ipynb`):** Preserving `OpSys_original`, mapping `Mac OS X` → `macOS` in `OpSys_clean`, and validating the mapping with `pd.crosstab` and missing-value checks while preserving our team's caveat about MacBook Pro vs. Air model mix.

---

## 4. How We Verified All Results
- **Clean end-to-end execution:** Executed both `Q1_neural_spikes.ipynb` (15 code cells) and `Q2_laptop_analysis.ipynb` (23 code cells) from top to bottom in a fresh Python virtual environment (`myenv`), confirming zero runtime errors.
- **Visual inspection of every figure:** Opened and inspected all 8 generated PNG charts in `figures/` (and verified they are embedded inline inside the `.ipynb` notebooks) to check axis labels, legends, readability, and alignment with numerical outputs.
- **Programmatic validation checks:**
  - In Q1: verified strictly increasing spike times in `[0, T]`, strictly positive ISIs across all three models, edge-case durations (`-1`, `0`, `0.05`, `0.5`, `50` s), scaling across firing rates (`5–30 Hz`), and exact seed reproducibility (`np.allclose(...) == True`).
  - In Q2: verified `0` missing values after cleaning, `0` remaining multi-spelling groups in `Product` and `CPU_Type`, exact mapping counts via `pd.crosstab` for `OpSys_clean`, and complete 1-to-1 verification of `Memory` → `Storage type` with `0` empty strings.
- **Line-by-line review:** Reviewed code blocks line by line to ensure we understand and can explain every modeling assumption, statistical metric, and plot.

---

## 5. Examples of Assumptions, Mistakes, or Suggestions We Challenged / Corrected
1. **Missing inline charts caught during review (`Q1_neural_spikes.ipynb`):** When reviewing the notebook after AI-assisted execution, I noticed that the charts did not appear inline beneath the code cells (even though PNG files were saved in `figures/`). I flagged this requirement from the assignment instructions, and we fixed the execution workflow so every `plt.show()` figure is properly embedded inline inside the `.ipynb` files (and visible on GitHub).
2. **Floating-point drift bug in `regular_neuron()` (`Q1_neural_spikes.ipynb`):** Repeatedly adding `current_time += 0.1` accumulated floating-point error (`4.999999999999998 < 5`), causing 51 spikes (`10.20 Hz`) in 5 seconds instead of 50 spikes (`10.00 Hz`). We caught this from the printed mean firing rate and replaced incremental addition with `step * ISI < TIME_THRESHOLD - 1e-12`, restoring exact `10.00 Hz` and exact `0.1 s` intervals.
3. **Redundant outlier sensitivity subset caught & redesigned (`Q2_laptop_analysis.ipynb`):** In our first draft of Q2 Part D, we compared "excluding Price IQR outliers" against "excluding Price IQR outliers + 64 GB RAM"—and verification revealed both subsets had identical `n = 1,247` and overlapping regression lines because the 64 GB laptop (€3,975) already exceeded the €2,827.75 price fence. We redesigned the comparison to isolate the single 64 GB RAM leverage point (`n = 1,274`), uncovering a notable leverage effect (slope shifting from `€101.76/GB` to `€106.97/GB` from removing just 1 laptop!).
4. **Notebook consistency fixes caught during audit:** Fixed mismatched CSV filename (`laptop_price_dataset.csv` → `laptop-price-dataset.csv`), fixed `np.random.randint(MIN_BURST, MAX_BURST + 1)` so burst length can actually reach `5`, reused the same simulated trials between Q1's raster plot and ISI statistics instead of re-drawing new random trials, and removed stale pre-edit outputs in Q2.
