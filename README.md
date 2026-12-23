# What predicts a student's final exam score?

I built a KNIME workflow that predicts final exam scores from study habits, then used **automatic feature selection** to find out which habits actually matter.

**Short answer:** attendance, quizzes completed, study hours and social media time explain most of the difference between students. My model predicts scores to within about **12 points** on average, against **20 points** for simply guessing the class average, a **41% smaller error** (R² = 0.64). Sleep and past GPA added nothing.

**Tools:** KNIME Analytics Platform (Linear Regression, Feature Selection Loop, Rule Engine, One to Many), with a cross-check in Python (pandas, NumPy, Matplotlib)
**Context:** HKUST coursework
**Files:** [KNIME workflow](workflow/student-score-prediction.knwf) · [Data description](data/README.md)

![The KNIME workflow](images/workflow.png)

## The data

- **Training set:** 500 students × 10 columns, including the final exam score (0–100).
- **Prediction set:** 100 new students with the same columns but no score. The workflow predicts their scores.
- **Features:** weekly study hours, attendance rate, sleep hours, past GPA, quizzes completed, social media hours, major (anonymised as M1–M4) and year of study (Year 1–4).

The dataset was provided for the course and is **not shared in this repository**. [data/README.md](data/README.md) describes every column, so the workflow can be re-run on data in the same format.

## How the workflow works

1. **Prepare the data**
   - **One to Many** turns `major` into four 0/1 columns (M1–M4).
   - **Rule Engine** turns `year_of_study` ("Year1"–"Year4") into the numbers 1–4. Years have a natural order, so a number keeps that order.
2. **Choose the features automatically.** A **forward feature selection loop** starts with no features and adds the most useful one each round. In every round it:
   - splits the 500 rows into 80% training and 20% testing (with a fixed random seed, so every round is compared on the same split)
   - trains a **linear regression**
   - scores it with **RMSE** (root mean squared error, the typical prediction error in exam points)

   The loop keeps the combination with the **lowest RMSE**.
3. **Train the final model** on all 500 students, using only the winning features.
4. **Predict** the 100 new students (prepared with exactly the same steps), round the predictions to 2 decimals and write them to a CSV.

## What I found

### 1. A few habits do almost all the work

![Prediction error as features are added](images/feature-selection.png)

The first feature, attendance, cuts the error from 20.1 to 17.4 points. By the fifth, the error is about 11.9 points, and adding the remaining six features improves it by less than 0.2 points.

My KNIME loop chose six features: **attendance, quizzes completed, social media hours, study hours, major M4 and year of study**. A model with all 11 features is no more accurate (RMSE 11.84 vs 11.90), so the smaller model is just as accurate and easier to explain.

### 2. What moves the score

![Effect of each feature on the predicted score](images/what-moves-the-score.png)

From the final model's coefficients, with the other factors held equal:

| Change | Effect on predicted score |
|---|---|
| +5 study hours a week | **+9.2** points |
| +10 percentage points of attendance | **+8.2** points |
| Major M4 (compared with the other majors) | **+7.8** points |
| +5 quizzes completed | **+7.4** points |
| +1 hour of social media | **−3.2** points |
| One year further in the degree | −1.2 points |

### 3. How accurate is it?

![Predicted against actual scores](images/predicted-vs-actual.png)

| Model | Typical error (RMSE) | R² |
|---|---|---|
| Guess the class average for everyone | 20.1 points | 0 |
| **My model (6 features)** | **11.9 points** | **0.64** |

These figures come from 5-fold cross-validation repeated 20 times. That's a more reliable check than the single 80/20 split used inside the loop. The 100 predicted scores range from 13 to 96, all inside the valid 0–100 range.

## Checking the data and the results

- **No missing values and no duplicates** in either file. All scores lie between 0 and 100, and attendance never exceeds 100%.
- **25 past-GPA values are above 4.0** (19 in training, 6 in prediction; the highest is 4.38). That's impossible on a 4.0 scale. They don't affect the model, because past GPA wasn't selected.
- **Past GPA has almost no link to the exam score** (r = −0.01). Real students' grades usually do follow past GPA, so this, together with the anonymised majors, suggests the dataset is **synthetic**: generated for teaching, not collected from real students.
- **I rebuilt the final model in Python** with the same steps, and its 100 predictions match KNIME's to the second decimal place.

## What this can't tell you

- **Correlation isn't causation.** Students who attend more may also be more motivated. The model can't say that forcing attendance would raise scores.
- **The data is probably synthetic**, so these effects describe this dataset, not HKUST students.
- **Linear regression assumes straight-line effects.** For example, it assumes the 20th study hour helps as much as the 2nd.
- **Year of study is coded as 1–4**, which assumes equal steps between years. Its effect is small (−1.2) and may be noise: average raw scores actually rise slightly from Year 1 to Year 4.
- **Feature selection used one 80/20 split.** A different split could pick a slightly different set; the cross-validation check above suggests the result is stable.

## How to open the workflow

1. Install [KNIME Analytics Platform](https://www.knime.com/downloads) (free, version 5.x).
2. **File → Import KNIME Workflow…** and choose `workflow/student-score-prediction.knwf`.
3. Point the two **CSV Reader** nodes at your own training and prediction files (same columns as in [data/README.md](data/README.md)), and the **CSV Writer** at an output path.
4. Execute all nodes (Shift + F7).

## About me

I'm Lissa William Assenga, a Data Analytics and Artificial Intelligence student at HKUST. More of my work is on [my website](https://leelium111.github.io).
