# EV Battery Health Prediction System

A software-only educational project that demonstrates a machine-learning workflow for estimating battery State of Health (SOH).

## Important limitation

The included app generates **synthetic illustrative data**. It is useful for learning Python, model training, evaluation, and Streamlit, but it is **not a validated EV battery diagnostic system**. Do not use its predictions for battery safety, warranty, or maintenance decisions.

## Features

- Interactive battery input form
- Random Forest regression model
- Train/test split
- MAE, RMSE, and R² evaluation
- Feature-importance visualisation
- Capacity-derived SOH calculation for comparison
- Synthetic demo-data preview and CSV download

## Project structure

```text
EV_Battery_Health_Prediction/
├── app.py
├── requirements.txt
└── README.md
```

## Setup (Windows)

1. Install Python 3.10 or later.
2. Extract this project folder.
3. Open Command Prompt or PowerShell in the project folder.
4. Create and activate a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\activate
   ```

5. Install dependencies:

   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

6. Start the app:

   ```powershell
   streamlit run app.py
   ```

Streamlit will print a local URL, usually `http://localhost:8501`.

## SOH concept

A common capacity-based definition is:

```text
SOH (%) = (measured current capacity / original nominal capacity) × 100
```

The application separately displays:
- **Model-estimated SOH:** Random Forest output using cycle count, temperature, voltage, and nominal capacity.
- **Capacity-derived SOH:** direct calculation from the two capacity values entered by the user.

These can differ because they are produced by different methods.

## Next steps to make it portfolio-ready

1. Select a real, documented battery ageing dataset (for example, NASA's battery ageing research data or another dataset with clear test protocols and licensing).
2. Read the dataset documentation and identify the target SOH definition.
3. Build a reproducible preprocessing pipeline and handle missing values/outliers.
4. Prevent data leakage: split by battery/cell or by time where appropriate, not just random rows.
5. Compare a baseline model with Random Forest and other suitable regressors.
6. Report MAE/RMSE/R² on held-out batteries and clearly state limitations.
7. Add plots such as SOH versus cycle count and actual-versus-predicted SOH.

## Suggested interview explanation

"I built a software-only prototype that demonstrates battery SOH regression. The first version uses synthetic data, so I present its metrics only as a workflow demonstration. My next step is to validate the pipeline on a documented real battery ageing dataset, using battery-level holdout validation to reduce leakage."

## Troubleshooting

- If `streamlit` is not recognised, activate the virtual environment and run `python -m streamlit run app.py`.
- If installation fails, check `python --version` and use Python 3.10+.
- If port 8501 is busy, run `streamlit run app.py --server.port 8502`.
