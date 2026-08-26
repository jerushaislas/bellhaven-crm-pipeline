# Bellhaven CRM Data Pipeline
Automated CRM write-back pipeline, data matching logic, and interactive Gradio decision portal.
# Bellhaven CRM Data Pipeline & Review Portal

Automated CRM data pipeline, web-scraping/matching logic, and interactive review portal built with Python, Pandas, and Streamlit/Gradio for Bellhaven Senior Living.

## 🚀 Project Overview
* **Data Processing & Matching**: Reconciles web-scraped facility location data against CRM records, managing legacy placeholder IDs (`ACC-` prefixes) and categorizing them into operational workflows (CHOW SOPs, parent direct updates, orphan deactivations, and new account creations).
* **Data Governance & Safe Re-Runs**: Implements a local audit logging mechanism (`decision_audit_log.csv`) that filters out already-processed items, ensuring safe daily re-runs without duplicate CRM submissions.
* **Automation Ready**: Includes workflow structure configuration designed for daily GitHub Actions execution.

---

## 🛠️ How to Run the Project Locally

If you would like to run the code or review the interactive review portal locally, follow these steps:

### 1. Clone the Repository
```bash
git clone [https://github.com/jerushaislas/bellhaven-crm-pipeline.git](https://github.com/jerushaislas/bellhaven-crm-pipeline.git)
cd bellhaven-crm-pipeline
pip install pandas requests streamlit gradio
streamlit run app.py
