<div align="center">

<img src="https://github.com/sohailahmed-bsrh.png" width="112" alt="Sohail Ahmed GitHub avatar" />

# Student Performance Prediction and Serving Patterns

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:172554,100:2563eb&height=150&section=header&text=Student%20Performance%20ML&fontSize=36&fontColor=ffffff&animation=fadeIn" alt="Animated student performance project banner" />

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Linear%20Regression-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Notebook](https://img.shields.io/badge/Workflow-Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](notebooks/student_performance_serving.ipynb)

[Source repository](https://github.com/sohailahmed-bsrh/fullstack-ai-serving-framework) · [Portfolio](https://sohail.devsil.com) · [GitHub profile](https://github.com/sohailahmed-bsrh)

</div>

## Overview

This repository contains a notebook walkthrough for student-performance analysis and prediction. It explores the dataset, trains a Linear Regression baseline, and demonstrates how notebook cells can generate example interfaces with Streamlit, Flask, and FastAPI.

The serving code is authored inside the notebook with cell magics. This repository does not include a separately maintained production API, Docker setup, telemetry stack, or benchmark results.

## Notebook workflow

- Load `sample_data/student_performance.csv` and inspect its columns and distributions.
- Prepare features and train/test data for a Linear Regression model.
- Save a model artifact from the notebook.
- Generate example Streamlit, Flask, and FastAPI application files from notebook cells.

The notebook expects the CSV at `sample_data/student_performance.csv`. That input is not included in the repository; supply a dataset with the columns expected by the notebook before running the data and modeling cells.

## Project layout

```text
.
├── notebooks/
│   └── student_performance_serving.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Run the notebook

Use Python 3.10 or newer:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab notebooks/student_performance_serving.ipynb
```

On macOS or Linux, activate the environment with `source .venv/bin/activate`. Some notebook cells use shell magics and background-process commands; review those cells for your operating system before running them.

## Interpretation

Predictions and scores describe the supplied dataset and notebook split. They are learning examples, not verified student evaluations or production decision tools.

## Author

<div align="center">
  <strong>Sohail Ahmed · AI Engineer and Data Scientist</strong><br />
  <a href="https://sohail.devsil.com">Portfolio</a> ·
  <a href="https://github.com/sohailahmed-bsrh">GitHub</a> ·
  <a href="https://www.linkedin.com/in/sohail-ahmed-devsil/">LinkedIn</a>
</div>