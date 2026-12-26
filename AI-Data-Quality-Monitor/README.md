# Note: See the Application

# AI Data Quality Monitoring System

A local Windows desktop learning project. Python 3.13, Tkinter, PostgreSQL, Pandas and scikit-learn Isolation Forest. No cloud AI or API key needed.

## Run in PyCharm
1. Extract the ZIP and open the extracted `ai_data_quality_monitor` folder in PyCharm.
2. Choose Python 3.13 as interpreter (Settings > Project > Python Interpreter > Add Interpreter, create a virtual environment if needed).
3. Open PyCharm Terminal and run `python -m pip install -r requirements.txt`.
4. Make sure your PostgreSQL Windows service is running. Default settings in `config.py`: localhost, 5432, postgres, data_quality_db. Edit the username/port if your installation differs. You will enter your PostgreSQL password at startup. The database and five tables are created automatically if the user has CREATE DATABASE permission.
5. Right-click `main.py` and choose Run. Demo application login: admin / Admin123! (not your database password). This is local demonstration authentication, not production-grade access control. Set DQ_APP_PASSWORD environment variable to change the demo password.
6. In Datasets, import sample_customers.csv. In Validation rules, choose dataset, add a min rule for age with threshold 0. In Quality analysis, choose the dataset and run analysis. Check Quality issues and export a PDF from Reports.

## Expected sample results
31 records, 1 missing cell, 1 duplicate row, 1 rule violation after adding age min 0, 90.32% quality score. AI should flag the unusually large purchase amount (99999) at data row 26, possibly other values too. Row numbers exclude header. AI is a statistical review tool, not a guarantee of incorrect data. Numeric columns including IDs may be flagged; review flags in context. Models require 20 numeric values, at least 3 distinct values and 90% numeric among nonblank cells. Score excludes AI flags to avoid treating them as confirmed errors. Score = 100 x clean rows / total rows. Completeness measures nonblank cells. All blank cells are considered missing; duplicate rows are counted after the first. CSV values are retained as strings to preserve leading zeros.

## Troubleshooting
- Password authentication failed: check config.py username (usually postgres, not postgresql) and use your actual PostgreSQL password.
- Connection refused: start PostgreSQL service in Windows Services.
- Permission denied: use an account allowed to create the database or create data_quality_db in pgAdmin first and grant access.
- Missing package: use the PyCharm project interpreter and install requirements.
- Use small UTF-8 CSVs for this classroom demo; analysis runs in the UI thread and large files may freeze the interface temporarily.

## Verification
Run `python -m unittest discover -s tests -v` in the project folder. Four analysis-engine tests passed in the build environment; all Python files compiled. Live PostgreSQL and Windows GUI integration were not verified in the build environment. The app is a local prototype, not production software. PDF export is implemented but not end-to-end tested. Reports retain issue snapshots; deleting a dataset removes its associated reports.
