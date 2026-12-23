# Data description

The data files are **not included** in this repository; they were provided for the course. The workflow expects two CSV files in this format.

## Training file (500 rows)

| Column | Type | Range in my data | Meaning |
|---|---|---|---|
| `id` | integer | 0–499 | Student ID (not used as a feature) |
| `hours_studied_per_week` | decimal | 0–22.4 | Hours of study per week |
| `attendance_rate` | decimal | 43.5–100 | Percentage of classes attended |
| `sleep_hours` | decimal | 2.5–10 | Hours of sleep |
| `past_gpa` | decimal | 1.17–4.38 | Previous GPA (19 values above 4.0) |
| `quizzes_completed` | integer | 0–20 | Number of quizzes completed |
| `social_media_hours` | decimal | 0–10 | Hours spent on social media |
| `major` | text | M1, M2, M3, M4 | Anonymised major |
| `year_of_study` | text | Year1–Year4 | Year in the degree |
| `final_exam_score` | decimal | 0–100 | **Target:** final exam score |

## Prediction file (100 rows)

The same columns, **without** `final_exam_score`. IDs run from 0 to 99.

## Output

`id` and `final prediction` (the predicted score, rounded to 2 decimal places), one row per student in the prediction file.
