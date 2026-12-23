# Heart Disease Classification Using Machine Learning (PBL Project)

A complete Project-Based Learning (PBL) machine learning classification report and Python implementation developed for **Data Science and Artificial Intelligence Programming (Course Code: 508360)** at **Jadara University** (Faculty of Information Technology, Department of Robotics and Artificial Intelligence, Academic Year/Semester: 2026/2027 – 1st Term, Lecturer: **dr.yazan al-ajlouny**). The project evaluates clinical patient records from `heart.csv` to classify heart disease status (`0 = No disease`, `1 = Disease`) across a **60-mark** rubric (Tasks 1–7).

## Dataset Overview (`heart.csv`)
Clinical attributes include demographic, symptom, vital/lab, ECG/stress-test, and imaging features:
- `age`, `sex`, `cp` (chest pain type), `trestbps` (resting blood pressure), `chol` (serum cholesterol)
- `fbs` (fasting blood sugar), `restecg` (resting ECG results), `thalach` (maximum heart rate achieved)
- `exang` (exercise-induced angina), `oldpeak` (ST depression), `slope` (slope of ST segment)
- `ca` (number of major vessels), `thal` (thalassemia)
- **Target:** `target` (`0 = No disease`, `1 = Disease`)

## Pipeline & Tasks Breakdown
1. **Task 1 — Load the Dataset (5 Marks | ILO: a2):** Loads `heart.csv` with Pandas and prints dataset shape, first 5 rows (`head()`), and structure/types (`info()`).
2. **Task 2 — Data Exploration & Cleaning (8 Marks | ILO: b1):** Checks for missing values, detects and removes duplicate rows, and documents why data cleaning prevents bias and distortion.
3. **Task 3 — Data Visualization (7 Marks | ILO: c1):** Plots the target distribution (`No disease` vs. `Disease`) using a labeled chart with a descriptive title.
4. **Task 4 — Feature Extraction (8 Marks | ILO: a2):** Separates feature matrix `X` from target `y`, encodes target labels into numerical format, and explains why encoding is required.
5. **Task 5 — Train-Test Split (6 Marks | ILO: a2):** Splits the dataset into 80% training and 20% testing with a fixed `random_state` (paired with feature scaling fitted on training data to avoid leakage).
6. **Task 6 — Classification Models (12 Marks | ILO: a2):** Implements, trains, predicts, and reports test accuracy for **K-Nearest Neighbors (KNN)** and **Logistic Regression**.
7. **Task 7 — Performance Comparison & Visualizations (14 Marks | ILOs: b2, c1):**
   - Stores Accuracy, Precision, Recall, and F1-Score for both models in a single Pandas `DataFrame`.
   - Plots an accuracy comparison bar chart with value labels on each bar.
   - Plots a grouped bar chart comparing all four metrics side by side.
   - Displays both confusion matrices side by side in one figure and identifies which model produces fewer False Negatives (sick patients predicted as healthy).
   - Plots training vs. test accuracy for both models in one bar chart.
   - Plots KNN test accuracy across `k = 1` to `20` and marks the best `k`.
   - Summarizes which model performed better and why (emphasizing clinical recall and False Negative reduction).

## Tech Stack & Deliverables
- **Languages & Libraries:** Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn
- **Deliverables:** Notebook/script implementation, evaluation charts, and English PBL presentation deck (`12`-slide and `16`-slide versions).

## Usage
1. Place `heart.csv` in the project working directory.
2. Run the notebook/script cells sequentially from Task 1 through Task 7.
3. Verify the generated metrics table, confusion matrices, and `k = 1..20` sweep before finalizing the report.

> **Note:** AI assistance was used for the machine learning portion of this project.
