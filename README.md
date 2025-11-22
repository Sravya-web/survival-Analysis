Chlorhexidine Trial Data Analysis
This repository contains data and analysis scripts related to a clinical trial evaluating the effect of Chlorhexidine oral care on ICU patients. The dataset includes comprehensive patient-level information such as trial arm allocation, demographic details, clinical outcomes, TLC progression, ulcer status across multiple days, and severity scores.
📂 Dataset Description
File: Data form Chlorhexidine Trial.xlsx
Rows: Patient records
Columns: 80+ clinical variables including:
🔹 Demographics & Trial Details
Trial Arm (Group 1 / Group 2)
Age
Gender
🔹 Clinical Outcomes
Outcome of the current episode
Outcome of current episode 2 (Discharged / Death / LAMA / etc.)
🔹 Severity & Lab Values
APACHE II Score
Total Leukocyte Count (TLC) from Day 1 to Day 9
🔹 Ulcer Status (Day 1 to Day 10)
Negative / Positive / NA (missing if patient discharged early)
The dataset enables analysis of:
Patient survival outcomes
Group-wise comparison
Trend analysis of inflammatory markers such as TLC
Longitudinal ulcer status monitoring
📊 Analysis Included
This repository provides Python code (Pandas + Matplotlib) to:
Load and clean the dataset
Generate visualizations such as:
TLC trends over days
Outcome distribution
APACHE II score comparison between groups
Demographic summaries
Ulcer progression across days
▶️ Example Plotting Code
import pandas as pd
import matplotlib.pyplot as plt

# Load data
df = pd.read_excel("Data form Chlorhexidine Trial.xlsx")

# Extract TLC day columns
tcl_cols = [col for col in df.columns if "TLC Day" in col]

# Plot average TLC trend
df[tcl_cols].mean().plot()
plt.title("Average TLC Trend Over Days")
plt.xlabel("Day")
plt.ylabel("TLC Count")
plt.show()
🚀 How to Use
Clone the repository:
git clone https://github.com/yourusername/chlorhexidine-trial-analysis.git
Install dependencies:
pip install pandas matplotlib openpyxl
Run the analysis script:
python analysis.py
Modify or extend plots as needed for your research or publication.
🧪 Purpose of the Study
This dataset is intended to support statistical analysis of Chlorhexidine’s impact on preventing:
Ventilator-Associated Pneumonia (VAP)
Oral ulcer formation
Mortality and discharge outcomes
Inflammation trends in ICU patients
📁 Repository Structure
📦 chlorhexidine-trial-analysis
 ┣ 📄 Data form Chlorhexidine Trial.xlsx
 ┣ 📄 analysis.py
 ┣ 📄 README.md
🤝 Contributions
Feel free to contribute by:
Adding more plots
Performing statistical tests
Improving documentation
Creating dashboards (Streamlit, Power BI)
