# Crypto Market Analytics (Dec 2024 – Jan 2025)

End-to-end data analytics project with Excel data, Jupyter notebook, and a ready-made Excel dashboard with screenshots.

## Structure
- `data/` – raw trades & processed daily KPIs
- `dashboards/crypto_dashboard.xlsx` – Excel dashboard
- `dashboards/screenshots/` – PNG previews for GitHub
- `notebooks/analysis.ipynb` – EDA + charts
- `src/build_reports.py` – generates `reports/monthly_kpis.csv`

## Quickstart
```bash
pip install -r requirements.txt
python src/build_reports.py
```

## 📊 Dashboard Previews
(See images in `dashboards/screenshots/`)

### Overview
![Overview](dashboards/screenshots/dashboard_overview.png)

### Pool Performance
![Pool Performance](dashboards/screenshots/pool_performance.png)

### User Growth
![User Growth](dashboards/screenshots/user_growth.png)
