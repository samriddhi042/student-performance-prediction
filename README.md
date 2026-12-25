## End to End MAchine Learning Project

# Student Performance Prediction

An end-to-end machine learning web application that predicts a student's **math score** based on demographic and academic factors (gender, ethnicity, parental education, lunch type, test preparation course, reading score, and writing score).

## Features
- Modular ML pipeline covering **data ingestion**, **data transformation**, **model training**, and **prediction**
- Automated preprocessing using `scikit-learn` pipelines (`OneHotEncoder`, `StandardScaler`, `ColumnTransformer`)
- Evaluates multiple regression models and selects the best-performing one
- Flask web app for real-time predictions via a clean form interface

## Tech Stack
- **Language:** Python
- **ML & Data:** scikit-learn, pandas, numpy, CatBoost, XGBoost
- **Web Framework:** Flask
- **Serialization:** dill / pickle

## Project Structure
```text
├── artifacts/               # Saved raw/processed data, preprocessor, and model files
├── src/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   ├── pipeline/
│   │   └── predict_pipeline.py
│   ├── exception.py
│   ├── logger.py
│   └── utils.py
├── templates/               # HTML templates (home.html, index.html)
├── app.py                   # Flask entry point
├── requirements.txt
└── setup.py


How to Run Locally

1. Clone the repository
PowerShell
git clone [https://github.com/](https://github.com/)samriddhi042/student-performance-prediction.git
cd <your-repo-name>

2. Create and activate a virtual environment
PowerShell
python -m venv venv
.\venv\Scripts\Activate.ps1

3. Install dependencies
PowerShell
pip install -r requirements.txt

4. Run the training pipeline (optional, if regenerating model artifacts)
PowerShell
python src/components/data_ingestion.py

5. Start the web app
PowerShell
python app.py
Open http://127.0.0.1:5000/predictdata in your browser to make predictions.

License
This project is built for learning and portfolio demonstration.


Save the file (`Ctrl + S`), and you're ready to run the `git init` → `git add .` → `git commit` → `git p