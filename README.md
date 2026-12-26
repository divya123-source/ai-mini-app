# Pass-or-fail predictor

A small app that estimates the chance a student passes an exam (final score 40 or more) from five study habits. A teacher or student-support worker could use it as a learning example or conversation starter, never to decide a real student's future. The practice data is made up and describes no real people.

## About the model

- **Model:** logistic regression, trained on 400 made-up students.
- **Inputs:** study hours per week, attendance, sleep hours, practice tests taken, and previous score.
- **Output:** estimated chance of passing, plus "likely to pass" or "at risk of failing" (the app uses 50% as its dividing line).
- **Test results:** on 80 students kept out of training, accuracy was **0.900** (72 of 80 correct), precision for fail was **0.857**, and recall for fail was **0.667** (12 of the 18 students who failed were found).
- **Baseline:** always predicting the most common result (pass) would be **0.775** accurate on those same test students.

These are results from one test split of made-up data, not a guarantee about real students. Full details and cautions are in the [one-page model report](model-report.pdf).

## Start the app on your own computer

You need Python 3.10 or newer.

From this folder, run:

```bash
python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# Windows cmd.exe:     .venv\Scripts\activate.bat
# macOS or Linux:      source .venv/bin/activate
pip install -r requirements.txt
python train_model.py
streamlit run app.py
```

The training command saves `model.joblib` and `model_info.json`. Streamlit prints a local URL and opens the app in your browser. Stop it with Ctrl+C in the terminal.

An optional Gradio version is also included. Install Gradio with `pip install gradio`, then run `python app_gradio.py`.

## Files

| File | What it is |
|---|---|
| `app.py` | Streamlit app and its purpose/limits note |
| `app_gradio.py` | Optional Gradio version |
| `train_model.py` | Trains, tests, and saves the model |
| `requirements.txt` | Packages needed for the Streamlit app |
| `ml_student_scores_v1.csv` | Made-up practice data |
| `model-report.pdf` | One-page report on data, results, weaknesses, fairness, and safe use |

## Limits

This is a classroom demonstration, not a tool for real student assessment. The data is made up, the test set has only 80 rows, and the model missed 6 of the 18 failing students in that test. Study habits do not capture health, family responsibilities, access to resources, or exam-day events. Do not use the prediction to grade, discipline, exclude, or deny support to anyone.

## Demo

The app runs locally; it has not been published or hosted.
