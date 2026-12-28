# AI Suspicious URL Analyzer

A Python machine-learning project that estimates whether a URL is **benign** or **suspicious**.
It extracts URL structure features and trains a Random Forest classifier with scikit-learn.
A Streamlit interface and command-line interface are included.

> **Important:** This is an educational screening tool, not a security guarantee. A URL can be
> malicious even when classified as benign. Do not open suspicious links to test them. The
> included dataset is synthetic/demo data; replace it with a vetted, representative dataset
> before using this for real-world decisions.

## Features
- URL feature extraction (length, hostname, IP address, HTTPS, suspicious tokens, etc.)
- Trainable Random Forest model
- Streamlit web interface
- CLI URL checking
- Model evaluation report
- No network requests are made when analyzing a URL

## 1. Setup

Python 3.10 or newer is recommended.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

## 2. Train the model

```bash
python train_model.py
```

This creates `models/url_model.joblib` and prints evaluation metrics.
The model is trained from `data/sample_urls.csv`.

## 3. Run the web app

```bash
streamlit run app.py
```

Paste a URL (including `https://` or `http://`) and select **Analyze URL**.

## 4. Run from the command line

```bash
python predict.py "https://example.com"
```

## 5. Dataset format

`data/sample_urls.csv` has two columns:
- `url`: URL string
- `label`: `0` = benign, `1` = suspicious

Use only datasets you are legally permitted to use. Deduplicate, verify labels, and avoid
training/testing leakage when preparing a production dataset.

## Project structure

```text
ai_suspicious_url_analyzer/
├── app.py
├── train_model.py
├── predict.py
├── requirements.txt
├── data/sample_urls.csv
├── models/                 # generated after training
└── src/
    ├── __init__.py
    └── url_features.py
```

## Notes for GitHub
- Commit source code and dataset.
- You may omit generated model files if your repository policy prefers reproducible training.
- Never commit API keys, passwords, private data, or proprietary datasets.
- Add your own name, course details, screenshots, and project explanation before submission.
