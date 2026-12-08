# 📊 Gmane Email Data Analysis & Visualization

A data engineering, analysis, and visualization project built with **Python**, **SQLite**, and **D3.js**. This project extracts email archive data from a developer mailing list (Sakai Project via Gmane), cleans and structures it into a relational database, and visualizes key insights interactively in the browser.

## 🚀 Features & Data Pipeline

The project implements an end-to-end ETL (Extract, Transform, Load) and visualization workflow:

1. **Data Collection (Spidering):** Fetches raw email data from a Gmane archive and stores it in a local SQLite database (`content.sqlite`).
2. **Data Cleaning & Modeling:** Normalizes email addresses, subject lines, and timestamps into a clean, relational schema (`index.sqlite`, `mapping.sqlite`).
3. **Statistical Analysis:** Analyzes word frequencies and email participation across different organizations and time periods.
4. **Interactive Visualization:** Exports processed data into JavaScript files (`gword.js`, `gline.js`) to render an interactive word cloud and time-series line chart using **D3.js**.

## 📁 Project Structure

```text
gmane/
├── gmane.py              # Spider script to fetch raw email archive data
├── gmodel.py             # Data cleaning and relational normalization in SQLite
├── gbasic.py             # Basic statistical summaries printed to the console
├── gword.py              # Generates word frequency data (gword.js) for the word cloud
├── gline.py / gyear.py   # Generates time-series data (gline.js) for the line chart
├── gword.htm             # Frontend view for the D3 Word Cloud
├── gline.htm             # Frontend view for organization participation over time
├── d3.v2.js              # D3.js visualization library
├── d3.layout.cloud.js    # D3 layout extension for word clouds
└── *.sqlite              # Local SQLite databases (raw content & cleaned index)
```

## 🛠️ Technologies Used

* **Backend & Data Processing:** Python 3, SQLite3
* **Frontend & Visualization:** HTML5, JavaScript, D3.js

## 💻 Setup & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd gmane-data-analysis
   ```

2. **Process the data & generate visualization datasets:**
   ```bash
   python3 gmodel.py
   python3 gword.py
   python3 gline.py
   ```

3. **View the visualizations:**
   Open `gword.htm` or `gline.htm` directly in any web browser to explore the generated charts.

## 📈 Visualization Highlights

* **Word Cloud (`gword.htm`):** Highlights the most frequently used terms across developer mailing list subjects.
* **Line Chart (`gline.htm`):** Tracks and compares email participation by organization over time (2005–2006).

---
*Note: Developed as part of the "Python for Everybody" Capstone Project to demonstrate practical database design, data cleaning, and web-based data visualization.*
