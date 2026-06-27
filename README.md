# Medical Insurance Cost Prediction

A [Streamlit](https://streamlit.io) web app that predicts a person's annual medical
insurance charges from a few simple inputs, using a Linear Regression model trained
on the classic `insurance.csv` dataset.

## Live demo

Deployed on **Streamlit Community Cloud**: **[medical-insurance-cost-prediction](https://medical-insurance-cost-predictiongit-elkavfb6dkkffjgojjyaor.streamlit.app/)**

## Features

The model (`model.pkl`) is a `scikit-learn` `LinearRegression` trained on 9 features:

| Feature | Description |
| --- | --- |
| `age` | Age of the person |
| `bmi` | Body Mass Index |
| `children` | Number of dependent children |
| `sex_male` | 1 if male, else 0 |
| `smoker_yes` | 1 if smoker, else 0 |
| `region_northwest` / `region_southeast` / `region_southwest` | One-hot encoded region (northeast is the baseline) |
| `bmi_smoker` | Interaction term: `bmi * smoker_yes` |

The target is the **log** of insurance charges, so predictions are exponentiated
(`np.exp`) back to dollars in the app.

## Run locally

```bash
# 1. Create and activate a virtual environment (optional but recommended)
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the app
streamlit run app.py
```

The app opens at http://localhost:8501.

## Deploy to Streamlit Community Cloud

1. Push this repository to GitHub.
2. Go to https://share.streamlit.io and sign in with GitHub.
3. Click **Create app** → **Deploy a public app from GitHub**.
4. Select this repository, branch, and `app.py` as the main file.
5. Click **Deploy**. Streamlit installs `requirements.txt` and serves the app.

## Project structure

```
.
├── app.py                              # Streamlit web app
├── model.pkl                           # Trained LinearRegression model
├── insurance.csv                       # Training dataset
├── Medical_Insurance_Prediction.ipynb  # Model training / EDA notebook
├── requirements.txt                    # Pinned dependencies
└── .streamlit/config.toml              # Streamlit theme & server config
```

## Tech stack

Python · scikit-learn · pandas · NumPy · Streamlit
