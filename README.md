# Online Retail: Data Cleaning, EDA and Interactive Dashboard

CCT College Dublin | BSc Computing and IT | Data Visualisation and Communication | CA2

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
```
Open `online_retail_analysis.ipynb` and choose **Run > Run All Cells**. Loading the Excel file takes up to a minute.
The dashboard (section 5) needs a live kernel; it will not respond on a static GitHub preview.

## Method in brief
1. **Audit** the raw data (missing values, duplicates, cancellations, invalid quantities/prices, outliers).
2. **Clean** with a logged, step-by-step waterfall (96.3% of rows kept), including removal of orders reversed within 60 minutes.
3. **Explore** with line, bar, histogram, scatter, heatmap, Pareto and box charts, each interpreted in Markdown.
4. **Dashboard** with ipywidgets + matplotlib: date range, country, minimum invoice value and top-N products.

## Reference
Chen, D., Sain, S.L. and Guo, K. (2012) 'Data mining for the online retail industry...', *Journal of Database Marketing & Customer Strategy Management*, 19(3), pp. 197-208.
