# Online Retail: Data Cleaning, EDA and Interactive Dashboard

CCT College Dublin | BSc Computing and IT | Data Visualisation and Communication | CA2

## Student & Module Details
- **Student Name:** Saraa Alila Mahmud
- **Student Number:** 2023265
- **Programme:** BSc Computing and IT, Stage 4
- **Module:** Data Visualisation and Communication — CA2
- **Lecturer:** Taufique Ahmed
- **Video Walkthrough:** https://drive.google.com/file/d/1qhb6nhzXTBrWSk00H8CiZzDxvUfk_vzs/view?usp=sharing

A Jupyter notebook that cleans a UK gift-wholesaler's transaction data (Dec 2010 - Dec 2011), explores it with
static charts, and presents an interactive dashboard for managers.

## What is in this repository
| File | Purpose |
|---|---|
| `online_retail_analysis.ipynb` | The full analysis: data quality, cleaning, EDA, dashboard, conclusions |
| `requirements.txt` | Python packages needed |
| `.gitignore` | Stops the dataset being committed |

## Data
The **Online Retail** dataset (Chen, Sain and Guo, 2012) is **not included** (assignment rule). Download it from the module
Moodle page and save it as `Online_Retail.xlsx` in the same folder as the notebook.

## How to run
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab