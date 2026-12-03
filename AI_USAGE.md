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

---

# Partner AI Usage Documentation (Q1 Parts A–C — Gaya Zafon)

# AI Usage Documentation

## 1. Which Tools I Used

- **Claude** - A long conversation throughout all the work on Parts A and C, and on part of Part B.
- **Gemini** - Mainly in Part B (graphs and comparison analysis between the neurons).
- **AI autocomplete in VS Code** (I do not know the exact name of the extension) - Suggested the first version of `burst_neuron` while typing (see Section 2). I did not use the AI chat in VS Code.
- I did not use any additional AI tools besides these.

In both conversations I explicitly asked: **"Don't solve it for me, help me understand"**. Therefore, most of the usage was explanations, guidance, and feedback on code that I wrote myself. There were also completions of code that I started and wasn't sure how to continue, or a general right idea with a less good implementation.

## 2. Which Tasks I Gave the AI to Do

### Claude
- Explanation of the requirements of Parts A and C (what is being asked of me, what the difference is between checking that "the code runs" and checking that the code implements the model).
- Guidance in building the three functions: thinking in terms of ISI, cumulative construction of spike times, choosing an exponential distribution for irregular, and a two-layer structure (outer and inner loop) for bursting.
- Feedback on the code and on the text I wrote (bugs in loops, indentations, variable names, phrasing of the explanations, what is missing compared to the section's requirements).
- Help in planning tests for Part C (temporal, statistical, edge case) and explanation of concepts such as temporal behavior, deterministic versus stochastic, seed, and `ceil`.
- Generic helper code for testing and display (see Section 3).

### Gemini
- Explanation of Part B and its steps (raster plot, ISI distribution, statistical metrics).
- Code for plotting histograms and a suggestion for subplots.
- Spelling and formatting corrections (wrapping Markdown in `<div dir="rtl">`, asterisks for italics).
- Feedback on the explanations I wrote.

### What I Wrote Myself
- `regular_neuron` and `irregular_neuron`, including the decisions: a rate of 10Hz, and a uniform first spike in `[0, ISI]` in irregular.
- The final version of `burst_neuron`: the structure of burst, pause, burst, `INTER_BURST_GAP = 0.5`, `MIN_BURST`/`MAX_BURST`, an internal interval of `ISI/10`, and the boundary check inside the inner loop (with guidance from Claude).
- All the explanations and justifications in the document.
- The Part C tests and the statistical calculations (mean, standard deviation, median, CV).
- **The first version of `burst_neuron` was not written by me.** It was generated by the AI autocomplete in VS Code. It included a 50% random draw between a burst and a single spike, and comments in English. It did not represent my definition of bursting ("dense and fast firing with pauses"), so I deleted it and rebuilt a structure of burst, fixed pause, burst.

## 3. Examples of AI Code or Comments

0. **The first version of `burst_neuron` (AI autocomplete in VS Code)** - Code with a 50% random draw between a burst and a single spike. I did not use it in the end (see Section 5, item 7).
1. **`check_neuron` (Claude)** - A function that runs each neuron 100 times and checks that the list is strictly sorted and that all values are in the range `[0, TIME_THRESHOLD]`. I used it as is.
2. **The raster plot code with `plt.eventplot` (Claude)** - I used it as a base. In my version, each neuron is run several times (`n_trials`).
3. **The suggestion to use `np.random.exponential` in irregular (Claude, as a hint)** - The hint was "Poisson process, exponential distribution". The implementation and the choice of the first spike (`uniform(0, ISI)`) are mine.
4. **The structure of burst (Claude, at the idea level)** - Two nested loops: an outer loop for each burst and an inner loop for the spikes inside it, with a long pause between bursts. I wrote the line `current_time += INTER_BURST_GAP` and the boundary check inside the inner loop after guidance.
5. **The idea of the seed test (Claude)** - Setting a seed before each run and comparing (`a == b`). I tried it, but did not leave it in the submission (see Section 4).
6. **Using `np.ceil(duration / ISI)` to calculate the expected number of spikes in the edge case (Claude)**.
7. **The histograms code (Gemini)** - `subplots(1, 3)`, `np.linspace` for shared bins, `np.concatenate` on `np.diff` of each run. I adapted the code myself (see Section 5).
8. **Statistical metrics table (Gemini, as a template)** - Gemini suggested a template with a dictionary of functions and a DataFrame. I did not use it as is (see Section 5).

## 4. How I Checked the Results

- **I ran the code after every change** and checked the output against what I expected, and did not settle for the code simply running without errors.
- **`check_neuron`**: All three neurons passed 100 runs (strictly sorted, and in the range 0 to 5).
- **Raster plot**: I visually checked that regular looks like a ruler, irregular is scattered, and bursting shows dense groups with pauses.
- **Positivity of the intervals**: I combined all the irregular intervals from all runs (245 intervals in the run I checked), and got `True`, with a minimum interval of about 0.00002.
- **Statistical test (changing firing rate)**: I ran rates of 5, 10, 20, 30Hz. In irregular, the mean came out close to `1/rate` (for example 0.0334 at 30Hz, 0.2023 at 5Hz), and CV came out between 0.99 and 1.015 across all rates, as expected from an exponential distribution. In regular, CV came out as 0.
- **Edge case (recording duration)**: I ran durations of 50, 0.5, 0.05. I compared the actual number of spikes (`len(spikes)`) to the expected (`ceil(duration / ISI)`). In all durations, the actual number of spikes matched the expected (500 in 50 seconds, 5 in 0.5 seconds, and 1 in 0.05 seconds, meaning only the spike at 0, even though the recording duration is shorter than a single ISI). In addition, the order and range checks passed in all durations.
- **Reproducibility (seed)**: I tried a reproducibility test (seed before each run and comparing results), but removed it from the notebook because it did not check exactly what I wanted to prove. The seed itself (`np.random.seed(42)`) remained at the top of the file so that the results would be reproducible.
- **Manual check of the logic**: I went line by line over the loops to understand why the list necessarily increases (every interval is positive) and why no spike exceeds 5 (the `while` condition and the boundary check inside the burst).
- I made sure I was able to explain every line in the code I submitted.

## 5. Mistakes/Claims etc. That I Checked

1. **Gemini - The histograms code created two bars in regular.** With `np.linspace(0, 0.6, 25)` a bin boundary fell right on 0.1, so the intervals (which are all roughly 0.1, with tiny rounding errors) split into two bars. I noticed this (in regular there should be one bar), and pointed it out to Gemini. The fix: changing the number of bins to 20 and rounding the values. I verified in the graph that a single bar remained.
2. **Gemini - The code template did not match my functions.** The template called the functions with arguments like `regular_neuron(firing_rate=10, time_threshold=duration)`, whereas my functions do not take arguments. I did not use the template, and used my own functions and, in Part B, the analysis I wrote myself.
3. **Gemini - Changed the phrasing of my explanations.** I asked it not to change the words, only to fix spelling mistakes and format. After a comment, it returned text in the original phrasing.
4. **Claude - The positivity check.** Claude suggested checking positivity for all three neurons. I argued that it is enough to check irregular, because only in it are the times randomly drawn, and therefore only there is there a risk of a negative interval. Claude agreed, and I documented the reasoning in the document.
5. **Claude - Calculating the CV.** In the first version I calculated the standard deviation of the run means, and that is a different metric from the CV of the intervals themselves. After the feedback I verified in a run: CV of irregular came out between 0.99 and 1.015 (close to 1 as expected from an exponential distribution, and not around 0.58 as with `uniform`), and in regular it came out as 0.
6. **Claude - Expected number of spikes in the edge case.** My first formula (`10 * duration`) gave 0.5 spikes for `duration = 0.05`, a value that is impossible to get. I understood that rounding up (`ceil`) is needed, because the first spike is at 0, and compared it to the actual output of the function.
7. **The burst (feedback from Claude, and my decision).** The initial structure included single spikes between bursts (a 50% random draw). I deleted it because it did not test what I wanted, and therefore the graph did not show clusters with pauses as I defined ("dense and fast firing with pauses"). I changed it to a structure of burst, fixed pause, burst. In addition, I mixed two ways of writing the pause and got a pause of 2.5 seconds instead of 0.5. I fixed it to a single line: `current_time += INTER_BURST_GAP`.
8. **Claude - The seed.** I asked if the seed makes the analysis the same in every run. The conclusion was that the seed provides reproducibility and not correctness, and the model remains stochastic. I tried a reproducibility test, and deleted it because it did not check exactly what I wanted.
9. **Empty `np.random.seed()`.** Claude commented that I did not set a number in the parentheses (so it does not fix anything). I fixed it to `np.random.seed(42)`.

# yaara
# AI Usage Documentation (`AI_USAGE.md`)

## 1. AI Tools Used
* **Claude** (via chat)
* **Gemini** (Google)

## 2. Tasks Delegated to AI
* **Claude:**
  * Exploring ways to inspect and analyze `Storage type` vs. counting laptops with at least one SSD (e.g., string matching with `.str.contains()`, boolean indicators, and drive counts via `Num_drives`).
  * Checking categorical columns (`Company`, `TypeName`, `CPU_Company`, `GPU_Company`, `OpSys`, and `Product`), checking leading/trailing or double spaces, and detecting case variants in `Product`.
  * Drafting explanations and documentation notes for `OpSys` (`macOS` vs. `Mac OS X`), `Product` normalization, and potential outliers (`Price (Euro)`, `RAM`, `Weight`).
* **Gemini:**
  * Auditing `Q2_laptop_analysis.ipynb` against the instructions and grading criteria in `MiniProject1_2026.pdf` (including checking coverage of sections A–E, missing interpretation in C.3, unexecuted cells, and repository structure).
  * Clarifying a question regarding backup columns in section B.1.2 (`OpSys`).
  * Providing step-by-step explanations and code using `pandas` and `numpy` to fix case-variant duplicates in `Product`, plus drafting a unified `AI_USAGE.md` summary covering both chats.

## 3. Examples of Important AI-Generated Code and Suggestions
* **Detecting case variants in `Product`:** Grouping normalized names (`df["Product"].str.lower().str.strip()`) and inspecting groups with more than one spelling variant (`42` groups found).
* **Normalizing `Product` variants while preserving originals:** Saving `Product_original`, selecting the most frequent spelling per group (`value_counts().index[0]`), mapping it back to `Product`, and running validation checks (`isnull().sum()`, `nunique()`, changed-row counts, and remaining case-variant counts).
* **Notebook completeness & reproducibility review:** Checking that sections C.3, D, and E are complete, figures are saved to `figures/`, and the notebook runs cleanly end-to-end (`Restart & Run All`) with only needed libraries (`pandas`, `numpy`, `matplotlib`).

## 4. How AI Outputs Were Verified
* **Direct code and output inspection:** Ran checks on actual dataset columns (`value_counts()`, `nunique()`, `crosstab()`, missing-value counts, and changed-row comparisons) rather than relying on rough estimates or assumptions.
* **Cross-checking against assignment requirements:** Compared notebook sections and explanations directly against `MiniProject1_2026.pdf` to ensure analytical decisions, limitations, and validation steps are clearly documented.

## 5. Assumptions, Mistakes, or Suggestions Challenged, Modified, or Verified
* **`macOS` vs. `Mac OS X` price comparison and model mix:** An initial impression suggested little difference between `macOS` and `Mac OS X` based on overlapping price ranges. Checking actual group counts (`13` vs. `8`), means (~`1750` vs. ~`1263` EUR), medians (~`1519` vs. ~`1164` EUR), and model breakdowns (`MacBook Pro` vs. `MacBook Air` / `MacBook 12"`) showed a real price gap alongside a model-mix difference in small samples—leading to keeping both categories separate and documenting the model-mix limitation explicitly.
* **Scope of `Product` cleaning:** Rather than aggressively merging unrelated models or treating every difference as a spelling error, normalization focused on case variants while documenting that many entries in `Product` represent distinct models or truncated specification strings.
* **Backup column clarification in `OpSys` (Section B.1.2):** Challenged an earlier review comment that suggested a separate `OpSys_original` backup column had been mentioned without code; re-examining section B.1.2 confirmed that the note referred to keeping the original category values inside `OpSys` rather than creating a separate backup column.