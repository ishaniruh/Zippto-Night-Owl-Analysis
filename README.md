
# 🌙 Zippto Night Owl – Business Analytics Case Study

## 📌 Project Overview

Zippto is a 10-minute grocery delivery platform that launched midnight-to-4 AM delivery across four cities. This project analyzes whether night-time delivery creates sustainable business value or increases operational losses.

The analysis evaluates night-time customer behaviour, delivery performance, contribution margins, and the impact of a free-delivery experiment.

## 🎯 Business Objectives

- Evaluate the profitability of night-time delivery.
- Analyze customer ordering behaviour during night hours.
- Compare day and night business performance.
- Measure the impact of free delivery on customer engagement and profitability.
- Provide data-driven recommendations to business stakeholders.

## 🛠️ Tools & Technologies

- **Python:** Data cleaning, analysis, statistical testing
- **Pandas & NumPy:** Data manipulation and calculations
- **Jupyter Notebook:** Exploratory data analysis
- **Power BI:** Interactive dashboard and visualization
- **Git & GitHub:** Version control and project documentation

## 📊 Key Findings

- Analyzed **316,981 delivered orders** after data cleaning.
- Night orders contributed **16.89%** of delivered orders since launch.
- Night contribution margin was **-₹24.36 per order**, compared with **+₹94.88 per order** during the day.
- Night repeat rate was **85.72%**.
- Free delivery increased night orders per assigned user by **14.85%**.
- However, contribution margin per assigned user worsened from **-₹7.26 to -₹26.69** in the free-delivery group.
- Hyderabad recorded the most negative night contribution margin per order at **-₹54.67**.

## 📈 Power BI Dashboard

The dashboard contains three pages:

1. **Executive Overview:** Overall business performance and key KPIs.
2. **Night Profitability:** City-wise and hour-wise contribution margin analysis.
3. **Experiment Intelligence:** Free-delivery experiment results and customer behaviour.

**Live Dashboard:** https://app.powerbi.com/view?r=eyJrIjoiMmY1NGQ2YWEtNTU2Ni00NTBhLTg5YTgtZmVlZmNjNmEzZmQ4IiwidCI6ImUxNGU3M2ViLTUyNTEtNDM4OC04ZDY3LThmOWYyZTJkNWE0NiIsImMiOjEwfQ%3D%3D

## 📁 Project Structure

```text
Zippto-Night-Owl-Analysis/
│
├── notebooks/
│   └── 01_Data_Quality_and_Cleaning.ipynb
│
├── dashboard_data/
│
├── CFO_Decision_Memo.docx
├── AI_Judgment.docx
├── Zippto_Night_Owl_Dashboard.pdf
├── README.md
└── .gitignore
```

## 🔍 Analysis Performed

- Data quality checks and duplicate removal.
- City name standardization.
- UTC to IST timestamp validation.
- Refund and test-order identification.
- Contribution margin and unit economics analysis.
- City-wise and hour-wise profitability analysis.
- Experiment randomization checks.
- Conversion, order frequency, AOV and margin analysis.
- Statistical significance testing and confidence intervals.
- Weekly experiment trend analysis.

## 💡 Business Recommendation

The analysis suggests that Zippto should avoid scaling blanket free night delivery in its current form.

Although free delivery increased ordering frequency, it significantly worsened contribution margin per assigned user. A targeted strategy, improved night-time operational efficiency, and city-specific experiments should be considered before expansion.

## 📄 Project Deliverables

- **Analysis Notebook:** Available in the `notebooks/` folder.
- **Power BI Dashboard PDF:** `Zippto_Night_Owl_Dashboard.pdf`
- **CFO Decision Memo:** `CFO_Decision_Memo.docx`
- **AI Judgment:** `AI_Judgment.docx`

**Case Study Report:** [Add your report link here]

## ⚠️ Data Privacy

The original assessment dataset is not redistributed in this repository. Only permitted project documentation and analysis outputs should be shared.

## 👩‍💻 Author

**Ishani Ruhela**

Data Analytics | Python | SQL | Power BI | Business Intelligence

- GitHub: [ishaniruh](https://github.com/ishaniruh)
- LinkedIn: [ishani-ruh26](https://www.linkedin.com/in/ishani-ruh26/)
