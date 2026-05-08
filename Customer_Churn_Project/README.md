#  Customer Churn Analysis & Prediction

This project focuses on analyzing customer churn behavior and identifying high-risk customers using data analysis, visualization, and simple predictive logic.

The goal is to understand why customers leave and provide actionable insights to improve customer retention.

---

##  Project Overview

Customer churn is a major challenge for subscription-based businesses as it directly impacts revenue and growth.

In this project:

* Customer behavior is analyzed using data analysis techniques
* Key churn drivers are identified
* Interactive dashboards are built using Power BI
* A risk scoring model is developed to detect high-risk customers

---

##  Key Insights

* Month-to-month contracts have the highest churn risk
* Churn is highest during early customer tenure and stabilizes over time
* Customers with higher monthly charges are more likely to churn
* Contract type is the strongest driver of churn

---

##  Dashboard Preview

###  Overview Dashboard

![Dashboard Page 1](images/dashboard_page1.png)

###  Customer Segmentation

![Dashboard Page 2](images/dashboard_page2.png)

###  Risk Scoring Dashboard

![Dashboard Page 3](images/dashboard_page3.png)

---

##  Tools & Technologies

* Python (Pandas, NumPy, Matplotlib, Seaborn)
* Power BI
* Jupyter Notebook

---

##  Project Structure

```id="struct01"
customer-churn-analysis/
│
├── data/
│   ├── raw/
│   ├── processed/
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── powerbi/
│   └── churn_dashboard.pbix
│
├── presentation/
│   └── churn_presentation.pptx
│
├── images/
│   ├── dashboard_page1.png
│   ├── dashboard_page2.png
│   ├── dashboard_page3.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

##  How to Run

1. Clone the repository:

```
git clone https://github.com/your-username/customer-churn-analysis.git
```

2. Open the notebook:

```
jupyter notebook notebooks/churn_analysis.ipynb
```

3. Open Power BI dashboard:

* Open `.pbix` file in Power BI Desktop

---

##  Business Impact

* Enables early identification of high-risk customers
* Helps reduce churn through targeted retention strategies
* Supports data-driven decision-making

---

##  Future Improvements

* Implement machine learning models for churn prediction
* Deploy dashboard using Power BI Service
* Automate data pipeline

---

##  Conclusion

This project demonstrates how data analysis and visualization can uncover customer behavior patterns and support business strategies to reduce churn.

---

 If you found this useful, feel free to star the repository!
