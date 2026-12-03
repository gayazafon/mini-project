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

## 1.באיזה כלים השתמשתי

- **Claude** - שיחה ארוכה לאורך כל העבודה על סעיפים A ו-C, ובחלק מסעיף B.
- **Gemini** - בעיקר בסעיף B (גרפים וניתוח השוואה בין הנוירונים). 
- **השלמה אוטומטית של AI ב-VS Code** (איני יודעת את השם המדויק של התוסף) - הציעה את הגרסה הראשונה של `burst_neuron` תוך כדי הקלדה (ראו סעיף 2). לא השתמשתי בצ'אט של ה-AI ב-VS Code.
- לא השתמשתי בכלי AI נוספים מלבד אלה.

בשתי השיחות ביקשתי במפורש: **"אל תפתור בשבילי, תעזור לי להבין"**. לכן רוב השימוש היה הסברים, הכוונה ומשוב על קוד שכתבתי בעצמי. היו גם השלמות של קודים שאני התחלתי ולא הייתי בטוחה איך להמשיך, או רעיון כללי נכון אבל ביצוע פחות טוב.

## 2.איזה משימות נתתי לAI לעשות 

### Claude
- הסבר של דרישות הסעיפים A ו-C (מה מבקשים ממני, מה ההבדל בין בדיקה ש"הקוד רץ" לבדיקה שהקוד מממש את המודל).
- הכוונה בבניית שלוש הפונקציות: חשיבה במונחים של ISI, בנייה מצטברת של זמני ספייקים, בחירת התפלגות מעריכית ל-irregular, ומבנה דו-שכבתי (לולאה חיצונית ופנימית) ל-bursting.
- משוב על הקוד ועל הטקסט שכתבתי (באגים בלולאות, הזחות, שמות משתנים, ניסוח ההסברים, מה חסר מול דרישות הסעיף).
- עזרה בתכנון בדיקות לסעיף C (זמנית, סטטיסטית, מקרה קצה) והסבר של מושגים כמו temporal behavior, דטרמיניסטי מול סטוכסטי, seed ו-`ceil`.
- קוד עזר גנרי לבדיקה ולהצגה (ראו סעיף 3).

### Gemini
- הסבר של סעיף B והשלבים שלו (גרף raster, התפלגות ISI, מדדים סטטיסטיים).
- קוד לשרטוט היסטוגרמות והצעה ל-subplots.
- תיקוני כתיב ועיצוב (עטיפת Markdown ב-`<div dir="rtl">`, כוכביות להטיה).
- משוב על ההסברים שכתבתי.

### מה כתבתי בעצמי
- `regular_neuron` ו-`irregular_neuron`, כולל ההחלטות: קצב 10Hz, וספייק ראשון אחיד ב-`[0, ISI]` ב-irregular.
- הגרסה הסופית של `burst_neuron`: המבנה של burst, הפסקה, burst, `INTER_BURST_GAP = 0.5`, `MIN_BURST`/`MAX_BURST`, מרווח פנימי של `ISI/10`, ובדיקת הגבול בתוך הלולאה הפנימית (בהכוונה של Claude).
- כל ההסברים והנימוקים במסמך.
- בדיקות סעיף C והחישובים הסטטיסטיים (ממוצע, סטיית תקן, חציון, CV).
- **הגרסה הראשונה של `burst_neuron` לא נכתבה על ידי.** היא נוצרה על ידי ההשלמה האוטומטית של ה-AI ב-VS Code. היא כללה הגרלה של 50% בין burst לספייק בודד, והערות באנגלית. היא לא ייצגה את ההגדרה שלי ל-bursting ("ירי צפוף ומהיר עם הפסקות"), ולכן מחקתי אותה ובניתי מחדש מבנה של burst, הפסקה קבועה, burst.

## 3. דוגמאות לקוד של AIאו הערות 

0. **הגרסה הראשונה של `burst_neuron` (השלמה אוטומטית של AI ב-VS Code)** - קוד עם הגרלה של 50% בין burst לספייק בודד. לא השתמשתי בו בסוף (ראו סעיף 5, פריט 7).
1. **`check_neuron` (Claude)** - פונקציה שמריצה כל נוירון 100 פעמים ובודקת שהרשימה ממוינת בהחלט ושכל הערכים בטווח `[0, TIME_THRESHOLD]`. השתמשתי בה כפי שהיא.
2. **קוד ה-raster plot עם `plt.eventplot` (Claude)** - שימשתי בו כבסיס. בגרסה שלי כל נוירון מורץ כמה פעמים (`n_trials`).
3. **ההצעה להשתמש ב-`np.random.exponential` ב-irregular (Claude, כרמז)** - הרמז היה "Poisson process, exponential distribution". המימוש והבחירה בספייק הראשון (`uniform(0, ISI)`) הם שלי.
4. **המבנה של burst (Claude, ברמת הרעיון)** - שתי לולאות מקוננות: לולאה חיצונית לכל burst ולולאה פנימית לספייקים בתוכו, עם הפסקה ארוכה בין bursts. את השורה `current_time += INTER_BURST_GAP` ואת בדיקת הגבול בתוך הלולאה הפנימית כתבתי אחרי הכוונה.
5. **רעיון הבדיקה של seed (Claude)** - לקבוע seed לפני כל הרצה ולהשוות (`a == b`). ניסיתי אותו, אבל לא השארתי אותו בהגשה (ראו סעיף 4).
6. **שימוש ב-`np.ceil(duration / ISI)` לחישוב מספר הספייקים הצפוי במקרה הקצה (Claude)**.
7. **קוד ההיסטוגרמות (Gemini)** - `subplots(1, 3)`, `np.linspace` ל-bins משותפים, `np.concatenate` על `np.diff` של כל הרצה. את הקוד התאמתי בעצמי (ראו סעיף 5).
8. **טבלת מדדים סטטיסטיים (Gemini, כתבנית)** - Gemini הציע תבנית עם מילון פונקציות ו-DataFrame. לא השתמשתי בה כמו שהיא (ראו סעיף 5).

## 4. איך בדקתי את התוצאות

- **הרצתי את הקוד אחרי כל שינוי** ובדקתי את הפלט מול מה שציפיתי, ולא הסתפקתי בכך שהקוד רץ בלי שגיאות.
- **`check_neuron`**: כל שלושת הנוירונים עברו 100 הרצות (ממוין בהחלט, ובטווח 0 עד 5).
- **גרף raster**: בדקתי בעין שה-regular נראה כמו סרגל, ה-irregular מפוזר, וה-bursting מראה קבוצות צפופות עם הפסקות.
- **חיוביות המרווחים**: איחדתי את כל מרווחי ה-irregular מכל ההרצות (245 מרווחים בהרצה שבדקתי), וקיבלתי `True`, עם מרווח מינימלי של כ-0.00002.
- **בדיקה סטטיסטית (שינוי קצב ירי)**: הרצתי קצבים 5, 10, 20, 30Hz. ב-irregular הממוצע יצא קרוב ל-`1/rate` (למשל 0.0334 ב-30Hz, 0.2023 ב-5Hz), ו-CV יצא בין 0.99 ל-1.015 בכל הקצבים, כצפוי מהתפלגות מעריכית. ב-regular יצא CV של 0.
- **מקרה קצה (משך הקלטה)**: הרצתי משכים 50, 0.5, 0.05. השוויתי את מספר הספייקים בפועל (`len(spikes)`) לצפוי (`ceil(duration / ISI)`). בכל המשכים מספר הספייקים בפועל תאם לצפוי (500 ב-50 שניות, 5 ב-0.5 שניות, ו-1 ב-0.05 שניות, כלומר רק הספייק ב-0, למרות שמשך ההקלטה קצר מ-ISI אחד). בנוסף, בדיקות הסדר והטווח עברו בכל המשכים.
- **שחזור (seed)**: ניסיתי בדיקת שחזור (seed לפני כל הרצה והשוואת תוצאות), אבל הסרתי אותה מהמחברת כי היא לא בדקה בדיוק את מה שרציתי להוכיח. ה-seed עצמו (`np.random.seed(42)`) נשאר בראש הקובץ כדי שהתוצאות יהיו ניתנות לשחזור.
- **בדיקה ידנית של הלוגיקה**: עברתי שורה אחרי שורה על הלולאות כדי להבין למה הרשימה עולה בהכרח (כל מרווח חיובי) ולמה אף ספייק לא חורג מ-5 (תנאי ה-`while` ובדיקת הגבול בתוך ה-burst).
- ודאתי שאני מסוגלת להסביר כל שורה בקוד שהגשתי.

## 5. טעויות/טענות וכו שבדקתי

1. **Gemini - קוד ההיסטוגרמות יצר שתי עמודות ב-regular.** עם `np.linspace(0, 0.6, 25)` גבול של bin נפל בדיוק על 0.1, אז המרווחים (שכולם בערך 0.1, עם שגיאות עיגול זעירות) התפצלו לשתי עמודות. שמתי לב לכך (ב-regular אמורה להיות עמודה אחת), והערתי ל-Gemini. התיקון: לשנות את מספר ה-bins ל-20 ולעגל את הערכים. ווידאתי בגרף שנשארה עמודה אחת.
2. **Gemini - תבנית הקוד לא התאימה לפונקציות שלי.** התבנית קראה לפונקציות עם ארגומנטים כמו `regular_neuron(firing_rate=10, time_threshold=duration)`, בעוד שהפונקציות שלי לא מקבלות ארגומנטים. לא השתמשתי בתבנית, והשתמשתי בפונקציות שלי ובסעיף B בניתוח שכתבתי בעצמי.
3. **Gemini - שינה את הניסוח של ההסברים שלי.** ביקשתי שלא ישנה את המילים, רק יתקן שגיאות כתיב ויעצב. אחרי הערה הוא החזיר טקסט בניסוח המקורי.
4. **Claude - בדיקת החיוביות.** Claude הציע לבדוק חיוביות לכל שלושת הנוירונים. טענתי שמספיק לבדוק את ה-irregular, כי רק בו הזמנים מוגרלים, ולכן רק שם יש סיכון למרווח שלילי. Claude הסכים, ואני תיעדתי את הנימוק במסמך.
5. **Claude - חישוב ה-CV.** בגרסה הראשונה חישבתי סטיית תקן של ממוצעי ההרצות, וזה מדד שונה מ-CV של המרווחים עצמם. אחרי המשוב ווידאתי בהרצה: CV של ה-irregular יצא בין 0.99 ל-1.015 (קרוב ל-1 כמצופה מהתפלגות מעריכית, ולא בערך 0.58 כמו אצל `uniform`), וב-regular יצא 0.
6. **Claude - מספר הספייקים הצפוי במקרה הקצה.** הנוסחה הראשונה שלי (`10 * duration`) נתנה 0.5 ספייקים ל-`duration = 0.05`, ערך שאי אפשר לקבל. הבנתי שצריך עיגול כלפי מעלה (`ceil`), כי הספייק הראשון ב-0, והשוויתי לפלט האמיתי של הפונקציה.
7. **ה-burst (משוב מ-Claude, והחלטה שלי).** המבנה הראשוני כלל ספייקים בודדים בין bursts (הגרלה של 50%). מחקתי אותו כי הוא לא בדק את מה שרציתי, ולכן הגרף לא הראה גושים עם הפסקות כפי שהגדרתי ("ירי צפוף ומהיר עם הפסקות"). שיניתי למבנה של burst, הפסקה קבועה, burst. בנוסף, ערבבתי שתי דרכים לכתיבת ההפסקה ויצאה הפסקה של 2.5 שניות במקום 0.5. תיקנתי לשורה אחת: `current_time += INTER_BURST_GAP`.
8. **Claude - ה-seed.** שאלתי אם ה-seed הופך את הניתוח לאותו דבר בכל הרצה. המסקנה הייתה שה-seed נותן שחזור ולא נכונות, והמודל נשאר סטוכסטי. ניסיתי בדיקת שחזור, ומחקתי אותה כי היא לא בדקה בדיוק מה שרציתי.
9. **`np.random.seed()` ריק.** Claude העיר שלא קבעתי מספר בסוגריים (כך הוא לא מקבע כלום). תיקנתי ל-`np.random.seed(42)`.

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