#  E-Commerce Customer Analysis & Predictive Modeling

Welcome to the **E-Commerce Customer Analysis & Predictive Modeling** project! 🚀  
This project explores customer behavior using **Exploratory Data Analysis (EDA)** and **Predictive Modeling** to understand what drives customer spending.

---

# 📊 Exploratory Data Analysis (EDA)

## 1️⃣ Time on Website vs. Yearly Amount Spent
- Time spent on the website shows **weak correlation** with yearly spending.  
- This suggests improving the website alone may not significantly increase revenue.  
- The mobile app experience appears to have greater impact.

📌 *Insight:* Website optimization may have limited ROI compared to the app.

---

## 2️⃣ Time on App vs. Yearly Amount Spent
- A **positive correlation** exists between time spent on the app and yearly spending.  
- Customers who engage more on the app tend to spend more.

📌 *Insight:* Investing in the mobile app experience could drive higher revenue.

---

## 3️⃣ Time on App vs. Length of Membership
- A **hexbin plot** shows the density distribution.  
- High app usage does not necessarily mean longer membership.

📌 *Insight:* App engagement ≠ Customer loyalty.

---

## 4️⃣ Pairplot – Feature Correlations
- Pairplots visualize relationships between numerical variables.  
- Helps identify which features strongly correlate with spending.

📌 *Insight:* Some behavioral features are stronger predictors than others.

---

## 5️⃣ Length of Membership vs. Yearly Amount Spent
- One of the **strongest correlations** in the dataset.  
- Long-term members spend significantly more.

📌 *Insight:* Loyalty programs can drive revenue growth.

---

## 6️⃣ Model Performance – Predicted vs. Actual
- Scatterplot comparing predicted vs. actual values.  
- Strong diagonal alignment indicates good model accuracy.

📌 *Insight:* Linear regression model performs well.

---

## 7️⃣ Histogram of Residuals
- Residual distribution is approximately normal.  
- Indicates the model fits the data effectively.

📌 *Insight:* Minimal systematic prediction error.

---

# 🔢 Interpreting the Coefficients

Holding other variables constant:

| Feature | Impact on Yearly Spending |
|--------|----------------------------|
| Avg. Session Length | ⬆️ $25.72 per unit increase |
| Time on App | ⬆️ $38.59 per unit increase |
| Time on Website | ⬆️ $0.45 per unit increase |
| Length of Membership | ⬆️ $61.67 per unit increase |

📌 **Key Predictor:** Length of Membership

---

# 📌 Business Insights & Recommendations

## 💡 App vs. Website — Where to Invest?

Two strategic approaches:

**Option 1 — Improve Website**
- Bring website performance closer to the app  
- Enhance UX/UI and personalization  

**Option 2 — Double Down on App**
- App already drives more revenue  
- Invest in features, retention, and engagement  

📊 Final decision should consider:
- Customer feedback  
- Engagement metrics  
- Retention trends  

Further analysis of **Membership Length vs. Platform Usage** is recommended.

---

# 🤖 Key Takeaways

✅ Length of Membership is the strongest spending predictor  
✅ Time on App impacts revenue more than Website usage  
✅ Predictive model shows strong performance  
✅ Loyalty programs can significantly boost revenue  
✅ Enhancing app engagement offers high growth potential  

---

# 🛠️ Tools & Technologies Used

- Python 🐍  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

# 📎 Project Outcomes

- Identified key drivers of customer spending  
- Built a predictive regression model  
- Generated actionable business insights  
- Provided data-driven product strategy recommendations  

---

⭐ *If you found this project useful, feel free to star the repo!*
