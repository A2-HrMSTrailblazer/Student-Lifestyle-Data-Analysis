# Student Lifestyle Analysis

Can a student's daily routine predict their GPA and stress level? This project tests that on 2,000 student records, then checks whether the model scores can be trusted.

![Model results on the validation set](figures/ml_validation_performance.png)

## Results

| Task | Model | Score |
|---|---|---|
| Predict GPA | Linear regression | R² 0.58, RMSE 0.19 on held-out test data |
| Predict GPA | Random forest | R² 0.50 on validation data |
| Predict stress level | Logistic regression | 83% accuracy on validation data |
| Predict stress level | Random forest | 100% accuracy on validation data (see below) |

Study time is the strongest single predictor of GPA (r = 0.73).

## Why the 100% score is a warning

A perfect score usually points to a problem with the data. Here, the stress label follows a fixed rule, which a small decision tree recovers exactly:

| Stress level | Rule |
|---|---|
| High | More than 8 hours of study, or less than 6 hours of sleep |
| Moderate | 6 to 8 hours of study, with at least 6 hours of sleep |
| Low | Less than 6 hours of study, with at least 6 hours of sleep |

The random forest learned how the label was made, not how stress works in real students. The stress results should not be used to draw conclusions about people.

## Method

1. Explore the data and check that the five activities add up to 24 hours a day.
2. Compare groups with ANOVA, Tukey HSD, Welch's t-test and chi-square.
3. Train and compare models for GPA and stress level.
4. Use constrained optimization (SLSQP) to find the schedule with the highest predicted GPA, with at least 7 hours of sleep.

## Run it

```bash
git clone https://github.com/A2-HrMSTrailblazer/Student-Lifestyle-Data-Analysis.git
cd Student-Lifestyle-Data-Analysis
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/Time_Budget_Analysis_of_Students.ipynb
```

The notebook loads `student_lifestyle_dataset.csv` from its own folder. Copy the file there from `data/`, or change the path to `../data/student_lifestyle_dataset.csv`.

## Limits

- The data is observational, so the links between habits and GPA are not proof of cause.
- The activities always add up to 24 hours, so their individual effects are hard to separate.

## License

[MIT](LICENSE)
